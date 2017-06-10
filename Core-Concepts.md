There are a few core concepts that are helpful to learn when working with redux-simple-resource.

### Resources

A resource is an abstract object that you interact with in your application. For instance, if your web application manages a library, then you might have two resources: "books" and "members." Resources typically have attributes (such as a `name` or `releaseYear`).

For many web applications, resources are stored in an external system, and interactions with the resources occur over a network. These interactions are called "Requests."

### Requests

Requests are asynchronous actions to change a resource. Typically, they are HTTP requests.

There are four operations you can perform against a resource using a requests: you can create them, read them, update them, or delete them. These four operations are collectively known as [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete).

Because Requests often occur over a network, there is a notion of a "Request Status." This is the state that the request is in. There are four states:

- `NULL`: the request hasn't begun yet
- `PENDING`: the request has started, but has not yet finished
- `FAILED`: the operation did not complete
- `SUCCEEDED`: the operation was successful
