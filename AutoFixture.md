The AutoFixture customization is called (unsurprisingly) LazyEntityGraphCustomization. It takes a single constructor parameter of type ModelMetadata. This is a parameter object which tells the customization which entities are part of the model, and the relationship constraints which should be adhered to.

We have three ways to create a `ModelMetadata` object:

1. Create one manually
2. Generate one from an EDMX file
3. Generate one from a Code-First DbContext

If you don't care about relationship constraints then it can be easier to create one manually and just list your entity types in the constructor. 