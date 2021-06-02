### Setting up filters

**IMPORTANT: this feature is obsoleted and will be replaced in next release by global filters supported by all collectors.**

**TLDR:** Setting up the filters to disable collecting specific kind of metrics.

Sometimes you need to limit collecting metrics by specific labels. Simple example is limiting collecting of block devices metrics by device names - the monitored system might have a lot of virtual block devices and almost all metrics about them might be not needed at all.
In such cases, collecting could be adjusted using filters. Filter is a label and regexp-based pattern used to filtering label values.

*Note: Currently, filters are supported by limited number of collectors/label set: `diskstats/device`, `netdev/device`, `filesystem/fstype`. This feature will be extended later to support by all collectors.* 

1. To enable filters add the necessary collector/label pair into `filters` section. Use `include` or `exclude` for specifying the pattern.
```
filters:
  diskstats/device:
    exclude: "^(loop|ram)\d+$"
```
In this example, all metrics collected by `diskstats` collector with devices names matched by specified regexp, will not be exposed.

2. After editing configuration, restart the service.
```
systemctl restart pgscv
```