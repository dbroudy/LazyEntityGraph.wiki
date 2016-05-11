The [AutoFixture](/AutoFixture/AutoFixture) customization is called (unsurprisingly) `LazyEntityGraphCustomization` [(source)](/alexfoxgill/LazyEntityGraph/blob/master/src/LazyEntityGraph.AutoFixture/LazyEntityGraphCustomization.cs). It takes a single constructor parameter of type [[ModelMetadata]].

To customize a fixture:

```CSharp
new Fixture().Customize(new LazyEntityGraphCustomization(modelMetadata));
```