There are several other projects for managing resources in redux. The primary difference between redux-simple-resource and the other projects that I know of is that redux-simple-resource tracks metadata for individual resources as well as the resource list.

#### [redux-rest-resource](https://github.com/mgcrea/redux-rest-resource)

This library is perhaps the most similar to redux-simple-resource. The main difference is that its metadata tracking is more coarse. redux-simple-resource provides per-resource metadata tracking, while redux-rest-resource merges all metadata for all resources onto a single property.

For instance, if a user saves two resources simultaneously, you can track those saves independently using `redux-simple-resource`, but using `redux-rest-resource` you can just tell that at least one resource is being updated.

#### [redux-json-api](https://github.com/dixieio/redux-json-api)

`redux-json-api` requires that your backend adhere to JSON API. It provides reducers, action types, and action creators for you.

It provides less detail about individual resource's metadata than `redux-simple-resource`: it stores a single number that counts the number of concurrent requests of the same type that are in flight, whereas `redux-simple-resource` tracks all requests separately.

#### [redux-resource](https://github.com/jfairbank/redux-resource)

This library builds action creators for you. It doesn't provide reducers, so it has no notion of metadata tracking.