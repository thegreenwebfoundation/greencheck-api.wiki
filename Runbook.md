### Troubleshooting guide

Is the green web foundation greencheck API down?

OK, calm down, start breathing and run through these checks.

### What are the metrics saying?

First of all, check the metrics.

The dashboard below will give an idea of the common metrics to track, from queue size, to disk space free, and so on. this will give an idea of the general health of the system, to help make sense of any error notifications, or exceptions you need to read.

https://graphite.thegreenwebfoundation.org/dashboard/Rabbit

### Are there existing error notifications?

- [Check Sentry][sentry]. Email chris if you need an account. This will likely give a clue to where the problem lies

[sentry]: https://sentry.io/

We use Sentry, to provide some more useful context when there are errors, and highlight where to look in code if the problem is related to some specific application code we have written.

### What about the logs?

If you need to look in more detail, you might need the logs:

#### For nginx:

```
tail /var/log/nginx/DOMAIN.TLD-access.log
```

#### For sites served by PHP

The Greencheck API uses Symfony, and the main website running WordPress, both rely on php-fpm for handling server requests.

```
tail -f /var/log/php7.x-fpm.log
```

Where x is the subversion of php.

### Other sites and process processes managed by supervisor.

The php workers, and python web servers powering searx and newadmin are managed by supervisor.

You can use supervisor to see the relevant logs quickly, and manage sites, by getting familiar with `supervisorctl`, and learning to use the `help` command:

```
supervisor> help

default commands (type help <topic>):
=====================================
add    exit      open  reload  restart   start   tail
avail  fg        pid   remove  shutdown  status  update
clear  maintail  quit  reread  signal    stop    version
```

First get an idea of the processes running, and their status:

```
supervisorctl status
```

Will give a list of the processes.

Next, you can tail, stop or start, or restart processes:

```
supervisor> status enqueue_greencheck_log
supervisor> stop enqueue_greencheck_log:process_number
```

To change the number of processes or change config settings, edit the conf files in `/etc/supervisor/conf.d/`:

```
vim /etc/supervisor/conf.d/APPNAME.conf
```

Using this, you can allocate different amounts of resources, or make required changes for logging, or update the invocations to run a process, and so on.

## Seeing the logs

You can also see where logs are, by looking in the config files to see where the workers log to:

STDOUT for workers is:

```
/var/log/worker_enqueue.log
```

Seeing errors

STDERR from managed process is sent to a log file like os, based on the name of the process. Here's an example

```
/var/log/supervisor/0-stderr---supervisor-4eWBfY.log
```

- 



### The issue looks like Redis

We've seen issues with Redis loading all the domains on start as part of our caching strategy.

We've solved this by scaling back the logger workers, until we had only one, before starting again.


### Letting redis load the domains:

First, we check how many are writing:

```
supervisor> status enqueue_greencheck_log:
```

Next we stop the workers

```
supervisor> stop enqueue_greencheck_log:
```

Then restart

```
supervisor> start enqueue_greencheck_log:
```


### The issue looks like RabbitMQ

You can see the read-only status of Rabbit MQ at the link below, assuming you have the correct privileges.

https://status.thegreenwebfoundation.org/rabbit/

Similarly, we have a dashboard for stats relating to Rabbit queue size, the rate at which messages are being received and worked on, and so on:

https://graphite.thegreenwebfoundation.org/dashboard/Rabbit#Rabbit

If there is a problem, then `rabbitctl` and `service rabbitmq-server` are your friend.

If rabbit isn't responding, then you can stop try restarting it with `service rabbitmq-server stop`, followed by `service rabbitmq-server start`.

_*Note*: starting up rabbitMQ isn't that fast on our box. Last time Chris had to do this, it took a little over 2 mins to start again_

Restarting rabbit obviously loses messages that are incoming but because we have a durable queue, we don't lose existing messages already in the queue. The downside is, having a durable queues means we fill up disk space pretty quickly so…

### If a queue isn't responding

On more than one occasion we've ended up with a queue that can't be deleted.

If you can afford to lose the messages, one option is to delete the queue itself, with `rabbitcl`. If that doesn't work, then you can issue a command directly, like so:

```
rabbitmqctl eval '{ok, Q} = rabbit_amqqueue:lookup(rabbit_misc:r(<<"/">>, queue, <<"enqueue.app.default">>)), rabbit_amqqueue:delete_crashed(Q).'
```

### the nuclear option

If a vhost is not responding, and you can accept that messages on a queue will go, then it is possible to delete the vhost, which contains the queues, permissions and the rest. this should be considered a last resort option. For example, if the `/` vhost is unreachable, you can recreate it like so:

```
rabbitmqctl delete_vhost /


rabbitmqctl add_vhost /
```

you will then need to re-add the users and permissions on the new vhost

```
rabbitmqctl set_permissions -p greenweb --vhost /   greenweb [ADD_YOUR_PERMISSION_SETS_HERE]
```
So if you wannted to grant one user, `so_much_access`, access to all the queues, it might look like this:

```
rabbitmqctl set_permissions -p greenweb --vhost /   so_much_access ".*" ".*" ".*"
```

### the H-bomb super duper nuclear option

We've had one case where Rabbit wouldn't restart _at all_. We had ended up with a 41gb backlog of messages to process, and it ran out of memory when rebuilding the index.

In cases like this, because we can afford to lose a day of RabbitMQ's data normally, we have the option of clearing rabbit entirely and starting over.

https://www.oreilly.com/library/view/rabbitmq-cookbook/9781849516501/ch12s06.html


More in rabbit's docs:

https://www.rabbitmq.com/lazy-queues.html
https://www.rabbitmq.com/memory-use.html
https://www.rabbitmq.com/vhosts.html
https://www.rabbitmq.com/access-control.html

### The issue looks like MySQL

TODO: Add more here

### The issue looks like $INSERT_HERE




### The issue looks like SSL

The issue might be related to an expired SSL server. We use a wildcard certificate, to the normal single domain renewal rules will not work.


https://certbot.eff.org/lets-encrypt/ubuntuxenial-nginx
https://certbot.eff.org/docs/using.html

Run this command with sudo powers:

```
certbot -d *.thegreenwebfoundation.org --manual --preferred-challenges dns certonly
```

This will give you a txt record to post into the DNS, looking a bit like this:

```
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
NOTE: The IP of this machine will be publicly logged as having requested this
certificate. If you're running certbot in manual mode on a machine that is not
your server, please ensure you're okay with that.

Are you OK with your IP being logged?
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(Y)es/(N)o: y

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Please deploy a DNS TXT record under the name
_acme-challenge.thegreenwebfoundation.org with the following value:

JrAB_XuMLHozC_7sVXwd3WYGkkz9t3nNuCYcWkwe6hs

Before continuing, verify the record is deployed.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```

You'll need to update the DNS at EuroDNS with this TXT record, then wait ten minutes before you can proceed.

You can check the DNS change has propogated using dig like so:

```
dig txt _acme-challenge.thegreenwebfoundation.org
```

Once you see the new value, proceed. The will update the certificate nginx is using.

Reload nginx to serve the updated certificate:

```
service nginx reload
```

## Making DNS changes

We have an account with EuroDNS, and one with Cloudflare.

### Getting into EuroDNS

Use the shared login:

https://my.eurodns.com/login/sharedAccess/

### Getting into cloudflare

(to be added here)


Can we see the cached file in Redis?

```
127.0.0.1:6379> get domains:rainbow-web.com
"{\"green\":true,\"url\":\"rainbow-web.com\",\"data\":true,\"hostedby\":\"Rainbow Web\",\"hostedbyid\":907,\"hostedbywebsite\":\"www.rainbow-web.com\",\"partner\":null}"
127.0.0.1:6379> get domains:www.rainbow-web.com
"{\"green\":true,\"url\":\"www.rainbow-web.com\",\"data\":true,\"hostedby\":\"Rainbow Web\",\"hostedbyid\":907,\"hostedbywebsite\":\"www.rainbow-web.com\",\"partner\":null}"
```


### Try punching a hole through the cache

The trick is to use `?nocache=true`:

Gets cached:
https://api.thegreenwebfoundation.org/greencheck/www.rainbow-web.com

Punches through:
https://api.thegreenwebfoundation.org/greencheck/www.rainbow-web.com?nocache=true

Once you've determined the issue is caching, cd to `/tmp/nginx_cache/` then call:

```
rg -uuu DOMAIN.NAME --count | cut  --delimiter=':' --field=1 | xargs rm
```

ripgrip `ru`, in super unrestricted mode, for the term `rainbow`, but only show the number of matches.

then pipe the output into cut, and use `:` as the delimiter for splitting it, and return only the first column after splitting using that delimiter.

Finally pipe the resuts into `rm`, so we delete that particular path.


more
https://serverfault.com/questions/493411/how-to-delete-single-nginx-cache-file