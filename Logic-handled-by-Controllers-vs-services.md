Usually it is said that controllers should have zero business logic to them, and they should pass all the parameters to the service layer which should handle everything. We disagree with this to some extent: we handle in the controller level (with Nest pipes/interceptors, especially`query-params.interceptor`) query params that are related to formatting the response that the services emit, but that the service layer doesn't have to know about. This unifies the logic of the query params handling, making the API more predictable to use and simplifies the service layer since it doesn't need to care about the query params, working only with simple arguments to perform business.

## Technically

`query-params.interceptor` handles:
* translating response to given `lang` and `langFallback`
* paging the response according to `pageSize` and `page`
* (TODO in the future, pulling the user from the `personToken` could be done at this level too)
* serializing the response, so that only the paged part can be serialized, making serialization performant

The interceptor must be defined for each controller method separately. It automatically handles language and paging according to the query params DTO.

![laji-api-request-diagram](https://github.com/luomus/laji-api/assets/3835561/74bf7b65-e13f-4846-b552-daa24d17675f)

