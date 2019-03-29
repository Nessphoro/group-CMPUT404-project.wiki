### API Root & Overview

Basic auth is disabled for the moment, but is supported.
It is performed by the usual Authorization header `"Basic base64(user:pass)"`

"User" is the originating server, in fact it is the calling server name.
E.g. pass in `base64(https://social-test.hydrated.app:1)` to login as https://social-test.hydrated.app with password 1.

This corresponds to `Authorization: Basic aHR0cHM6Ly9zb2NpYWwtdGVzdC5oeWRyYXRlZC5hcHA6MQo=`
That is a valid token that can be used for testing.


Our RESTFul API is at https://social.hydrated.app/api/, built using the django-restframework.
Some docs are at https://social.hydrated.app/api/docs

Also available on the wiki at [Docs](https://github.com/Nessphoro/group-CMPUT404-project/wiki/Web-Service-API-&-Documentation)

The server is conformant to the spec (almost to an absurdist degree, because the spec is ridiculous in some aspects -- querying a single post will return a posts list with that post as a single element)