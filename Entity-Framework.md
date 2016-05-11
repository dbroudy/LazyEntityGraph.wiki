[[ModelMetadata]] can be generated automatically from an EDMX file or a Code-First DbContext, using the [LazyEntityGraph.EntityFramework](/alexfoxgill/LazyEntityGraph/tree/master/src/LazyEntityGraph.EntityFramework) library.

For each method, the `MetadataWorkspace` is retrieved using Entity Framework, and then processed to extract entity types and relationships. It is cached statically so that this process is only run once per test run.

### EDMX

To generate metadata from an EDMX, call `ModelMetadataGenerator.LoadFromEdmxContext<TContext>(string contextName)` [(source)](/alexfoxgill/LazyEntityGraph/blob/master/src/LazyEntityGraph.EntityFramework/ModelMetadataGenerator.cs#L14). The `contextName` argument is the name of your EDMX model.

### Code-First

To generate metadata from a Code-First DbContext, call `LoadFromCodeFirstContext<TContext>(Func<string, TContext> createFromConnectionString)` [(source)](/alexfoxgill/LazyEntityGraph/blob/master/src/LazyEntityGraph.EntityFramework/ModelMetadataGenerator.cs#L20)