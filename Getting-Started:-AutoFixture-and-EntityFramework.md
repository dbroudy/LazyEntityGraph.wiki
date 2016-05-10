Currently, this project only offers integration with [AutoFixture](/AutoFixture/AutoFixture) and [EntityFramework](/aspnet/EntityFramework), so here's an example of how to get up and running with this setup.

### 1. Add project references
For integration with AutoFixture, grab the LazyEntityGraph.AutoFixture package. We'll also need the LazyEntityGraph.EntityFramework package if we want to automatically wire up relationships between entities. You can install both of these via NuGet.

### 2. Create AutoFixture customization
The AutoFixture customization is called (unsurprisingly) `LazyEntityGraphCustomization`. It takes a single constructor parameter of type `ModelMetadata`. This is a parameter object which tells the customization which entities are part of the model, and the relationship constraints which should be adhered to.

We'll generate the `ModelMetadata` using a Code First DbContext:

```CSharp
var customization = new LazyEntityGraphCustomization(ModelMetadataGenerator.LoadFromCodeFirstContext(str => new BlogContext(str), true))
```

### 3. Add the customization to your Fixture:

```CSharp
fixture.Customize(customization)
```