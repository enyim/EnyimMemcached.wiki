## Which client to choose?

### Generic Memcached

If you are using the generic memcached (or derivative) server, your best option is the `Enyim.Caching.MemcachedClient` class. Download the latest Enyim.Memcached.version.zip and reference the `Enyim.Caching.dll` assembly.

See also:

- [[MecachedClient Usage]]
- [[MemcachedClient Configuration]]

### Membase  client

If you're using either [Membase](http://www.membase.com/products-and-services/membase-server) or Membase's Memcached Server 1.0.3 then the basic client will still work, but the `Membase.MembaseClient` will provide additional features (for example: automatic configuration). 

Download the latest Membase.version.zip and reference the `Enyim.Caching.dll` & `Membase.dll` assemblies.

See also:

- [[MembaseClient Usage]]
- [[MembaseClient configuration]]

--------

Until we have a toc or something, here is the [[Configure Logging]] page.