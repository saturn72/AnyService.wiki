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

## CRUD operations on `AggregateRoot` Entity

### Create
TBD
### Read
TBD
### Update
TBD
### Delete
TBD
### Add Aggregated (Child) entities to `AggregateRoot` entity
TBD