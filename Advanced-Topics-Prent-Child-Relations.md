`AnyService` provides basic mechanism for parent-child relationship.
This pattern is useful when a domain model contains collection of another domain model (usually refered in `POCO` as navigation property).
For example:
```
public class ProductAttribute 
{
   public string Id { get; set; }
   public string Name { get; set; }
   public object Value { get; set; }
}

public class ProductApiModel: IParentApiModel<ProductAttribute>
{
   public string Id { get; set; }
   //... all product properties
   public IEnumerable<ProductAttribute> Attributes { get; set;}
}
```
In the sample above `Product` is domain object that contains navigation property of `Attributes` (of type `ProductAttribute`). This makes `Product` the **parent** and the `ProductAttribute` the **child(s)**.

`AnyService` provides mechanism to manage this dependency pattern - to create, read update and delete parent-child relations.

As domain models are managed independently, binding the parent to its child is done by an instance of instance object that implements either `IParentApiModel` or `IChildApiModel` or both. This depends on the requirements of your API (`IParentApiModel` serve from parent's presepective while `IChildApiModel` from child's). The actual relationship mapping managed using `__map` endpoint.

#### TBD - create `IParentApiModel` relationship
#### TBD - create `IChildApiModel` relationship
#### TBD - use `__map` endpoint for mapping managenent