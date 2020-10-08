Please read: [aggregate-root](https://stackoverflow.com/questions/1958621/whats-an-aggregate-root)

`AnyService` has dedicated aggregate root implementation that provides basic and generic functionality.

### Mark Entities As Aggregated
While `AggregateRoot` entities has no special tags, aggregated (child) entities are represented as collection property in the `AggregatedRoot` entity and each attributed using `AggregatedAttribute`. Once attributed `AnyService` provides the mentioned functionality on top of it.

```
public class Category : IDomainEntity
{
   public string Id { get; set; }
   public string Name { get; set; }
   public decimal Price { get; set; }
}

public class Category : IDomainEntity
{
   public string Id { get; set; }
   public string Name { get; set; }

   [Aggregated("product")] //please refer to code for final implementation
   public IEnumerable<Product> Products { get; set; }
}
```

When entity's property is attributed with `AggregateAttribute`, behaind the scene, `AnyService` binds the generic aggregation patterns to it (via the matching `EntityConfigRecord`s).
 
## CRUD operations on `AggregateRoot` Entity

### Create
Parent (`AggregatedRoot`) creation is created **without** its child elements (the aggregated).
This due to the logic required to be executed during entity creation (`ICrudValidator`, `IModelPreparar` etc.). 

### Read
To minimize the overhead of constructing aggregate root entity, by default child properties are not returned. Still you may fetch these by adding them to the method call you perform (to the endpoint and/or to used `AnyService` component).
To return all aggregated by default, set the value of `AnyServiceConfig.AggregationSetting.AlwaysGetAggregated` to `true`.

### Update
Like creation, Update flow impact the parent entity while excludes any navigation properties with `AggregatedAttribute`.

### Add and remove Aggregated (Child) entities to `AggregateRoot` entity
Mapping child to parent is done using `__map` endpoint. See codebase for final version/names.

### Delete
Parent entity deletion is performed by calling the main endpoint using `DELETE` `HttpMethod` or `ICrudService.Delete` method. by default child entities are not deleted. This may be modified by setting `AnyServiceConfig.AggregationSetting.DeleteAggregatedOnRootDeletion` to `true`.

### Orphan Entities Deletion
You may run recuring task to delete all orphan entities that have no map to parent entity.
Set the values of `AnyServiceConfig.AggregationSetting.DeleteOrphansInBackground` to `true`. See codebase for `AggregationSetting` other properties.