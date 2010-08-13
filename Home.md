## Which client to choose?

### Generic Memcached

If you are using the generic memcached (or derivative) server, your best option is the `Enyim.Caching.MemcachedClient` class. Download the latest Enyim.Memcached.version.zip and reference the `log4net.dll` & `Enyim.Caching.dll` assemblies.

See also:

- [[MecachedClient Usage]]
- [[MemcachedClient Configuration]]

### NorthScale specific client

If you're using either the [NorthScale Memcahed Server(http://northscale.com) or the [NorthScale Membase Server](http://info.northscale.com/membase-beta-download.html) then the basic client will still work, but the `NorthScale.Store.NorthScaleClient` will provide additional features (for example: automatic configuration). 

Download the latest NorthScale.Store.version.zip and reference the `log4net.dll`, `Enyim.Caching.dll` & `NorthScale.Store.dll` assemblies.

See also:

- [[NorthScaleClient Usage]]
- [[NorthScaleClient configuration]]
