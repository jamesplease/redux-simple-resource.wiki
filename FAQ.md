#### When should I use redux-simple-resource?

If you've tried using vanilla Redux for managing resources, but find that you're writing too much boilerplate, then it might be worth giving a library like redux-simple-resource a try. There are [alternative projects](https://github.com/jmeas/redux-simple-resource/wiki/Similar-Projects) that are worth considering, too.

#### Where are the action creators?

They're coming soon. We thought that the primary value add of redux-simple-resource is managing resource metadata for you, which is why we shipped the reducer features first.

#### Does this only work with React?

Nope. The only requirement is that you are using Redux, or a library that has a similar API to Redux.

#### Does this work with a backend that adheres to a strict format, such as JSON API?

Yes, it does. You may want to write a plugin to handle some advanced features provided by specifications such as JSON API, such as rich relationship support.

#### Does this work with backends that are not RESTful?

Yup. In fact, this is the use case that this library was built for. The only requirement is that the data returned can be reasonably mapped to the concept of a resource.

#### What does the adjective "simple" refer to?

The use of the word "simple" in the name of this library is supposed to reference the fact that this library doesn't define a notion of resources having relationships, so they're standalone, or simple resources.

The word isn't intended to reference how easy or difficult it is to learn or use this library, although we do hope that it makes working with resources easier for you.

If other names were available, we would have used another name for this library.