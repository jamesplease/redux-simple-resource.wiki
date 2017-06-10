### Where are the action creators?

They're coming soon. We thought that the primary value add of redux-simple-resource is managing resource metadata for you, which is why we shipped the reducer features first.

### Does this work with a backend that adheres to a strict format, such as JSON API?

Yes, it does. You may want to write a plugin to handle some advanced features provided by specifications such as JSON API, such as rich relationship support.

### Does this work with backends that have no consistency between their endpoints?

Yup. In fact, this is the use case that this library was built for. It is used in web apps that talk to 20+ services that were developed by different engineers, and are not RESTful.

The only requirement is that the data returned can be reasonably mapped to the concept of a resource.