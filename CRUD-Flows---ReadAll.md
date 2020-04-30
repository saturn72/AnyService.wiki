## Read All
Read all api call must get pagination data in general and `Pagination<>.Query` in particular. Note that the `Pagination<>.Query` is used to query database there for if missing - `BadRequest` is returned.

Pseudo Code of `GetAll`:
- Verify incoming parameters and user permissions
- Call `IRepository<>.GetAll` with incoming `Pagination<>` parameter
- Update `Pagination<>` parameter with `IRepository<>` response
- On success - publish `Read` keyed event with `Pagination<>` as payload

### Reserved Query
#### Default system queries
__Lifecycle queries__
* `__created` - returns all entities created by current user (only if entity implements `ICreatableAudit`)
* `__updated` - returns all entities updated by current user (only if entity implements `IUpdatableAudit`)
* `__deleted` - returns all entities deleted by current user (only if entity implements `IDeletableAudit`)

__Entity queries__
* `__public` - returned all public entities (only if entity implements `IPublishable`)

#### Create your own queries
Reserved queries are implemented using `IReadOnlyDictionary<>` where `Key` is your `Pagination<>.Query` and `Value` is the `Func` executed on current entity's collection in database.

To add inject queries to `anyservice` runtime, Set the value of `AnyServiceConfig.GetAllQueries` for globally. You may override specific entity's queries by set the value of `EntityConfigRecord.GetAllQueries`

