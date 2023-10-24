The repo follows Nest's documented way of usage quite closely, with some expections. Nest's way of doing things is opinionated, and thus laji-api has it's own opinion about certain things. This document covers design choices that differ from Nest, and logic built on top of Nest.

The following assumes that you are familiar with [Nest](https://docs.nestjs.com/).

# Logic handled by Controllers vs services

Usually it is said that controllers should have zero business logic to them, and they should pass all the parameters to the service layer which should handle everything. `laji-api` disagrees with this to some extent: `laji-api` handles in the controller level (with Nest pipes/interceptors) query params that are related to formatting the response that the services emit, but that the service layer doesn't have to know about. This unifies the logic of the query params handling, making the API more predictable to use and simplifies the service layer since it doesn't need to care about the query params, working only with simple arguments to perform business.

## Technically

`query-params.interceptor` handles:
* translating response to given `lang`
* paging the response according to `pageSize` and `page`
* (TODO in the future, pulling the user from the `personToken` could be done at this level too)
* serializing the response, so that only the paged part can be serialized, making serialization performant

The interceptor must be defined for each controller method separately. It automatically handles language and paging according to the query params DTO.

# Promises instead of RXJS

`laji-api` uses plain Promises with `async`/`await` instead of RXJS in the controllers and services. RXJS doesn't bring much to the table since the data flow isn't reactive, while code written with `async`/`await` tends to be more flat and less bloated in syntax. Since Nest is coupled with RXJS, we must use it in someplaces, like interceptors, filters and pipes. In these cases we usually convert the RXJS `Observable` into  a `Promise` as soon as possible, so we can handle it with our `Promise`-based own toolset.

## Promise toolset

RXJS pipes offer a nice syntax for splitting code into smaller operations with clean purpose. For writing similar syntax, there are `pipe()` and `promisePipe()` util methods which allow similar syntax as RXJS' pipes.

# Serialization

The app has two edges where it interacts with the outside world: the incoming HTTP requests, and data coming from remote sources (databases and REST APIs). On top of serializing that into JSON, we can serialize it into JS class instances. A good internal model of the outside world helps our internal logic to do stuff.

Serializing into classes helps with:

* Validating input data from incoming HTTP requests
* Adding default values to data either from the incoming HTTP requests or remote sources
* Excluding properties from HTTP responses

## Technically

For the incoming HTTP requests, Nest's `ValidationPipe` transforms the body automatically to the DTO determined in the controller.

For remote data, database responses must be manually serialized. For REST API responses, our REST client has the option to serialize the response. Note that for large array responses this can create performance problems. Serialization isn't a must do - if you don't need to have any default values for the response, there's no need serialize. If you don't need the data to be serialized in the service layer, but some properties need to be excluded for the http response in the controller level, it's better to leave the serialization for the `query-params.interceptor`, which can do the serialization for the paged result only, which should be quite performant.

Nest's implementation for serialization doesn't work very well when used with the [swagger CLI plugin](https://docs.nestjs.com/openapi/cli-plugin). For this reason, we have a custom solution for serialization (`serializeInto` from [`src/type-utils.ts`](https://github.com/luomus/laji-api/blob/master/src/type-utils.ts). It should be used when serializing manually. The automatically applied serialization uses it. There's also one custom decorator `Private()` for excluding properties from outgoing http responses, since Nest's `Exclude()` doesn't work with the swagger CLI plugin.

# Caching

NestJS could enable caching in the controller level, so that each GET query would be cached. We want to do caching at the other edge of the app: automatically caching responses from the remote sources. This enables the service layer to work internally fast, since the data is available in memory.

Caching is explicitly stated for each case. This allows for more fine-grained control of caching - in some cases just letting the rest client do the caching is sufficient, but on some cases caching is better to do on the service layer.

## Technically

Remote REST sources use the `rest-client.service`, which can be configured to cache the results wit the `cache` option. All `GET` responses are then cached, until a `PUT` `POST` or `DELETE` to the same resource is done.

## Diagram that portraits how everything above works together for a HTTP request

![laji-api-request-diagram](https://github.com/luomus/laji-api/assets/3835561/74bf7b65-e13f-4846-b552-daa24d17675f)


