[[ModelMetadata]] can be generated automatically from an EDMX file or a Code-First DbContext, using the [LazyEntityGraph.EntityFramework](/alexfoxgill/LazyEntityGraph/tree/master/src/LazyEntityGraph.EntityFramework) library.

### EDMX

To generate metadata from an EDMX, call `ModelMetadataGenerator.LoadFromEdmxContext<MyContext>(ContextName)` [(source)](/alexfoxgill/LazyEntityGraph/blob/master/src/LazyEntityGraph.EntityFramework/ModelMetadataGenerator.cs#L14)

### Code-First

To generate metadata from a Code-First DbContext, call `ModelMetadataGenerator.LoadFromCodeFirstContext(x => new MyContext(x))` [(source)](/alexfoxgill/LazyEntityGraph/blob/master/src/LazyEntityGraph.EntityFramework/ModelMetadataGenerator.cs#L20)