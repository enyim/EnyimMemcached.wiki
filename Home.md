### Table of Contents

* Configuration
  * [[MemcachedClient Configuration]]
  * [[MembaseClient configuration]]
  * [[Configure Logging]]
  * [[Configure the Performance Monitor]]
* Usage
  * [[MecachedClient Usage]]
  * [[MembaseClient configuration]]

--------

### FAQ

**Q.** Which client to choose?  
**A.** Depends on the server.

If you are using the generic memcached (or derivative) server, your best option is the `Enyim.Caching.MemcachedClient` class. Download the latest Enyim.Memcached.version.zip and reference the `Enyim.Caching.dll` assembly.

If you're using [Membase](http://www.membase.com/products-and-services/membase-server) then the basic client will still work, but the `Membase.MembaseClient` will provide additional features (for example: automatic configuration). The MembaseClient is the preferred and supported way. Download the latest Membase.version.zip and reference the `Enyim.Caching.dll` & `Membase.dll` assemblies.
