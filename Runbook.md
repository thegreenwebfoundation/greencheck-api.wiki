### Troubleshooting guide

Is the green web foundation greencheck API down?

OK, calm down, start breathing and run through these checks.

### Are there existing error notifications?

- [Check Sentry]. Email chris if you need an account. This will give a clue too

### What are the metrics saying?

First of all, check the metrics.

The dashboard below will give an idea of the common metrics to track, from queue size, to disk space free, and so on.

https://graphite.thegreenwebfoundation.org/dashboard/Rabbit

### What about the logs?

If you need to look in more detail, you might need the logs:

For nginx:

```
tail /var/log/nginx/DOMAIN.TLD-access.log
```

For processes managed by supervisor.

The php workers are managed.

You can use supervisor to see the relevant logs quickly. First get an idea of the processes running, and their status

```
supervisorctl status
```

Will give a list of the processes. Next track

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

TODO: Add more here.

### The issue looks like MySQL

TODO: Add more here

### The issue looks like $INSERT_HERE




