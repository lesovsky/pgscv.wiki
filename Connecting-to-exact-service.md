### Connecting to exact service.

TLDR: disable auto-discovery, specify connection settings of specific service.

1. Add the following section into `pgscv.yaml`. Services section disables auto-discovery and tells pgSCV to collect metrics from services specified in this section. Take a look on `conninfo` string - this is [standard](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-CONNSTRING) libpq keyword/value formatted string.
```
services:
  "postgres:5432"
    service_type: "postgres"
    conninfo: "host=127.0.0.1 port=5432 dbname=postgres user=postgres"
```

Tag `postgres:5432` is considered as unique ID and will be attached as a `service_id` label to each metric. Hence it is possible to collect metrics from hosts where pgSCV cannot be installed, e.g. Windows hosts or Amazon RDS and so on.

2. Restart pgSCV.
```
systemctl restart pgscv
```

3. Check the journalctl logs
```
# ./pgscv --config-file pgscv.yaml 
{"level":"info","service":"pgscv","time":"2021-05-05T07:55:08Z","message":"read configuration from pgscv.yaml"}
{"level":"info","service":"pgscv","time":"2021-05-05T07:55:08Z","message":"*** IMPORTANT ***: pgSCV by default collects information about user queries. Tracking queries can be disabled with 'no_track_mode: true' in config file."}
{"level":"info","service":"pgscv","time":"2021-05-05T07:55:08Z","message":"no-track mode disabled"}
{"level":"info","service":"pgscv","time":"2021-05-05T07:55:08Z","message":"registered new service [system:0]"}
{"level":"info","service":"pgscv","time":"2021-05-05T07:55:08Z","message":"registered new service [postgres:5432]"}
{"level":"info","service":"pgscv","time":"2021-05-05T07:55:08Z","message":"accepting requests on http://127.0.0.1:9890/metrics"}
```

Check out message about registered service `[postgres:5432]`.