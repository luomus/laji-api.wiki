Service method names should follow these semantic rules:

* method name starting with `get` can result in an error if the query is invalid
* method name starting with `find` mustn't result in an error for any point in the argument space. If nothing is found, it should return `undefined`.

Reasoning:
* TypeScript doesn't have a way to tell that the method might throw an error. This method naming scheme helps code readibility so that it's easier to deduct whether the method user should handle error cases.
* NestJS uses errors for sending HTTP errors. These are actually part of designed runtime logic, and must be take into account when thinking about runtime scenarios. For example, throwing `404 Not Found` for a request with an id that doesn't match any item is a part of the designed runtime logic: it's not an invalid request, it just wasn't found. So, we must handle it appropriately. On the other hand, errors that are actually runtime errors (e.g. some remote operation failing) is an unexpected situation which we don't need to care about in the code - it will just result in an actual error, which NestJS will take care of eventually.
* This method naming scheme helps code readability so that it's easier to deduct whether the method user should handle error cases. This way API errors are handled more gracefully, and they should be easier to debug rather than debugging generic internal server errors `500`.

This glossary is important only on service level; controllers aren't internally used so the method names don't matter so much there.

It's good to use JSDoc `@throws` keyword for methods that throw errors.