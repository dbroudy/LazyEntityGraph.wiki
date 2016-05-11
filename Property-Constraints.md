Property Constraints implement the `IPropertyConstraint` [(source)](/alexfoxgill/LazyEntityGraph/blob/master/src/LazyEntityGraph.Core/Constraints/IPropertyConstraint.cs) interface. A Property Constraint applies to a single property on an entity type, identified by the PropInfo property.

It is expected that for any class implementing `IPropertyConstraint`, the generic version `IPropertyConstraint<THost, TProperty>` should also be implemented, with the generic `THost` being the entity which hosts the property, and `TProperty` being the type of the property. This interface has one method, `void Rebind(THost host, TProperty previousValue, TProperty value)`. This method is called whenever the property is set on the host entity. This allows the constraint to enforce itself.

Constraints obey the Single Responsibility Principle, and as such are one-way. For example, in order to apply a Many-to-Many relationship in both directions, two `ManyToManyConstraint` instances must be supplied to LazyEntityGraph: one in each direction.

### Constraint types

- `OneToOnePropertyConstraint` [(source)](/alexfoxgill/LazyEntityGraph/blob/master/src/LazyEntityGraph.Core/Constraints/OneToOnePropertyConstraint.cs): Sets the inverse one-to-one relationship (e.g. when setting `foo.Bar = bar`, ensures that `bar.Foo` is set to `foo`)
- `OneToManyPropertyConstraint` [(source)](/alexfoxgill/LazyEntityGraph/blob/master/src/LazyEntityGraph.Core/Constraints/OneToManyPropertyConstraint.cs): Sets the inverse many-to-one relationship when the collection is set or modified (e.g. when setting `foo.Bars.Add(bar)`, ensures that `bar.Foo` is set to `foo`)