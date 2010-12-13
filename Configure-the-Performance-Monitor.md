The client now supports collecting statistics about each operation on a per-client basis.

The included DefaultPerformanceMonitor uses the Windows performance counters to log these statistics. Each operation (Get, Set, Store, etc.) has Total, Total/sec, Hits, Hits/sec, Misses and Misses/sec counters.

### Enabling the default performance monitor

At first the performance counters must be installed. This can be achieved by using `installutil`:

	C:\"%SYSTEMROOT%\Microsoft.Net\Framework\v2.0.50727\InstallUtil.exe" Enyim.Caching.dll
	
Adminstrator access is required. (You may need to specify the full path of the dll.)

Edit your configuration file, and add the `performanceMonitor` element:

```xml
	  <enyim.com>
	    <memcached>
			...
	      <performanceMonitor factory="Enyim.Caching.Memcached.DefaultPerformanceMonitorFactory, Enyim.Caching" name="enter a name"/>
	    </memcached>
	  </enyim.com>
```

The name attribute will be used as the instance name for the counters. It is required and must be different for each configuration.

[[perfmon.png]]
