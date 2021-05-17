### Configuration settings reference.

pgSCV configuration settings are defined in YAML configuration file. It is recommended to store configuration in `/etc/pgscv.yaml`. Location of the configuration file could be specified
at startup using `--config-file` option. pgSCV can run without configuration file, in this case default values will be
used.

- **listen_address**: network address and port where the application should listen on. Default value: `127.0.0.1:9890`.


- **autoupdate**: controls tracking new versions and auto-update procedure. Default value: "off" (disabled). Valid values are:
    - *off* - auto-update is disabled
    - *devel* - auto-update allowed for release candidates (not recommended)
    - *stable* - auto-update allowed only for stable releases (recommended)


- **no_track_mode**: controls tracking of sensitive information, such as query texts. Default value: false (disabled).


- **send_metrics_url**: URL of the remote service where collected metrics should be sent. Default value: "" (disabled).


- **api_key**: API key for accessing to Weaponry service. Default value: "". *Needed only for Weaponry clients.*


- **services**: dictionary of services to which pgSCV should connect and monitor. Defining `services` automatically disables
  auto-discovery. Empty by default, looking for services using auto-discovery. See [example](#yaml-configuration-file-example) for details.
    - **service_type**: type of the service, must be one of `postgres`, `pgbouncer`.
    - **conninfo**: connection string or DSN for connecting to service.


- **defaults**: default requisites for connecting to auto-discovered services.
    - **postgres_dbname**: database name for connecting to services which are identified as Postgres. Default value: "postgres".
    - **postgres_username**: username for connecting to services which are identified as Postgres. Default value: "pgscv".
    - **postgres_password**: password for connecting to services which are identified as Postgres. Default value: "".
    - **pgbouncer_dbname**: database name for connecting to services which are identified as Pgbouncer. Default value: "pgbouncer".
    - **pgbouncer_username**: username for connecting to services which are identified as Pgbouncer. Default value: "pgscv".
    - **pgbouncer_password**: password for connecting to services which are identified as Pgbouncer. Default value: "".


- **databases**: regular expression which defines databases from which builtin metrics should be collected. This option is not propagated on user-defined metrics specified in `collector` settings.


- **filters**: per-collector filtering rules for including or excluding specific collector objects. Exclude rules has
  higher priority over include rules.
    - **collector_name/label_name**: exact name of [collector](https://github.com/weaponry/pgscv/wiki/Collectors).
        - **include**: regexp string for including objects.
        - **exclude**: regexp string for excluding objects. Has higher priority over `include`.

  Supported filters. Currently, only the following list of filters are available:
    - **diskstats/device**: exclude: `^(ram|loop|fd|sr|(h|s|v|xv)d[a-z]|nvme\d+n\d+p)\d+$`
    - **netdev/device**: exclude: `docker|virbr`
    - **filesystem/fstype**: include: `^(ext3|ext4|xfs|btrfs)$`


- **disable_collectors**: list of [collectors](https://github.com/weaponry/pgscv/wiki/Collectors) which should be disabled. Default value: [] (all collectors are enabled).


- **collectors**: per-collectors settings. Each entry is a name of collector. Main purpose of collectors is configuring user-defined metrics.
    - **subsystems**: per-subsystems settings. Each entry defines exact subsystem.
        - **databases**: defines regular expression for databases where user-defined metrics of this subsystem should be collected
        - **query**: defines query used for getting metrics data
        - **metrics**: list of user metrics should be collected from queried data
          - **name**: metric name
          - **usage**: type of metric: GAUGE or COUNTER
          - **value**: name of column with metric value
          - **labeled_values**: name of label and names of columns with metric values
          - **labels**: list of columns names with label values
          - **description**: metric description


#### YAML Configuration file example
Complete YAML configuration file example:
```
listen_address: 127.0.0.1:9890
autoupdate: off
no_track_mode: false
send_metrics_url: https://push.weaponry.io
api_key: 12345678-abcd-1234-abcd-123456789012
services:
  "postgres:5432":
    service_type: "postgres"
    conninfo: "postgres://postgres@127.0.0.1:5432/postgres"
  "pgbouncer:6432": 
    service_type: "pgbouncer"
    conninfo: "postgres://pgbouncer@127.0.0.1:6432/pgbouncer"
defaults:
    postgres_username: "monitoring"
    postgres_password: "supersecret"
    pgbouncer_username: "monitoring"
    pgbouncer_password: "supersecret"
databases: "^(a-z_)+_prod$"
filters:
  diskstats/device:
    exclude: "^(ram|loop|fd|sr|(h|s|v|xv)d[a-z]|nvme\d+n\d+p)\d+$"
  netdev/device:
    exclude: "docker|virbr"
  filesystem/fstype:
    include: "^(ext3|ext4|xfs|btrfs)$"
collectors:
  postgres/custom:
    subsystems:
      activity:
        query: "select datname as database,xact_commit,xact_rollback,blks_read as read,blks_write as write from pg_stat_database"
        metrics:
          - name: xact_commit_total
            usage: COUNTER
            labels:
              - database
            value: xact_commit
            description: "Total number of transactions had been committed by each database."
          - name: "blocks_total"
            usage: COUNTER
            labels:
              - database
            labeled_values:
              access: [ "read", "write" ]
            description: "Total number of blocks had been processed by each database."
      bgwriter:
        query: "select maxwritten_clean from pg_stat_bgwriter"
        metrics:
          - name: "maxwritten_clean_total"
            usage: COUNTER
            value: maxwritten_clean
            description: "Total number of times bgwriter have to be paused."
```
