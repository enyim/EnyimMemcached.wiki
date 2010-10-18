The configuration of the Membase client is similar to the basic MemcacedClient's. You have two options

* using the app.config,
* providing an object which implements `IMembaseClientConfiguration`

### App.config

This is a full configuration file:

	<configuration>
	  <configSections>
	    <section name="membase" type="Membase.Configuration.MembaseClientSection, Membase" />
	  </configSections>
	
	  <membase>
	    <servers bucket="bucket name" bucketPassword="bucket password" userName="string" password="string">
	      <add uri="pool url" />
	      <add uri="pool url" />
	    </servers>
	    <socketPool minPoolSize="integer" maxPoolSize="integer" connectionTimeout="timespan" deadTimeout="timespan"/>
	    <locator type="fully qualified type name" factory="fully qualified type name" />
	    <transcoder type="fully qualified type name" factory="fully qualified type name" />
	    <keyTransformer type="fully qualified type name" factory="fully qualified type name" />
	  </membase>
	</configuration>

All elements are optional except where specified.

#### membase

This section is used as default, if no other config is provided to the client.

#### membase/servers (required)

This element is used to specify the pool urls which will provide the configuration data. Define as many servers as possible to have fallback urls in case some of them stops working.

Urls are usually in the form `http://HOST:8091/pools/default` but you should copy the host and port from the url of the Membase web console. Makes sure you keep the `/pools/default` at the end of the url!

* `bucketName`: Specify which bucket this configuration should use. If not specified the client will use the `default` bucket.
* `bucketPassword`: Membase supports custom passwords per buckets, which should be specified here. If not specified, the bucket's name will be used. To connecto to an unauthenticate dbucket use empty string. `bucketPassword=""`
* `userName`/`password`: If the Membase cluster is secured you need to specify the cluster's user name and password here. Note: it is not recommended to store plain text passwords in configuration files, you should "always encrypt them":http://msdn.microsoft.com/en-us/library/ms998283(v=MSDN.10).aspx.

Note: the current behavior of the `bucketPassword` is implemented to keep compatibility with the Memcached server and the Membase betas. This might change in later releases (when only Membase needs to be supported). 

#### membase/socketPool

Same as the MemcachedClient's socketPool configuration: defines how the client should handle the connections to the servers.

* `minPoolSize` _(optional, `10`)_: The minimum number of connections opened to each Membase server.
* `maxPoolSize` _(optional, `200`)_: The maximum number of connections that can be opened to each Membase server.
* `connectionTimeout` _(optional, `00:00:10`)_: The amount of time the client is waiting to a) eastablish a connection to the memcached server, b) get a free connection from the pool. If it times out the operation will fail. (And return `false` or `null`, depending on the operation.)
* `deadTimeout` _(optional, `00:00:10`)_: When all pool urls are unavailable the client will check the first one again after `deadTimeout` time elapses. Additionally, the client has a basic dead node detection mechanism which will also use this timeout to reconnect servers which went offline.

You mostly need to pay attention to the `servers` element and specify the bucket name and the urls. The other values have sane defaults.

#### membase/locator

Used to map objects to servers in the pool. Either `type` or `factory` must be provided (`factory` takes precedence if both are specified).

* `type` must be the fully qualified name of a Type implementing `IMemcachedNodeLocator`
* `factory` must be the fully qualified name of a Type implementing `IProviderFactory<IMemcachedNodeLocator>`

For more information, see [[IProviderFactory]].

#### membase/keyTransformer

 Used to normalize/validate the item keys before sending them to the server. Either `type` or `factory` must be provided (`factory` takes precedence if both are specified).

* `type` must be the fully qualified name of a Type implementing `IMemcachedKeyTransformer`
* `factory` must be the fully qualified name of a Type implementing `IProviderFactory<IMemcachedKeyTransformer>`

For more information, see [[IProviderFactory]].

#### membase/transcoder

Used to serialize stored/retrieved objects. Either `type` or `factory` must be provided (`factory` takes precedence if both are specified).

* `type` must be the fully qualified name of a Type implementing `ITranscoder`
* `factory` must be the fully qualified name of a Type implementing `IProviderFactory<ITranscoder>`

For more information, see [[IProviderFactory]].

### IMembaseClientConfiguration

You should implement this interface if you want to provide your own configuration mechanisms (for example, reading the config from the database), or you just need more flexibility.

There is a default implementation included: `Membase.Store.Configuration.MembaseClientConfiguration`. Its properties correspond with the attributes above.
