Welcome to the group-CMPUT404-project wiki!

### Ajax
Ajax is only used to fetch new comments on the Post page.

### Remote Posts
[Image from FrandZone](https://social.hydrated.app/Post/9abd0c1a-b420-4ad5-97d0-332d8e77e5e0/)

[Post from Connectify with Comments](https://social.hydrated.app/Post/4abc8c4c-3e09-475c-85b5-d89c9ce3f046/)

### FOAF
FOAF is implemented by recursively querying friends of friends in a DFS manner for each foreign user.
So if a user http://remote/author/1 is making requests to us, we will first get http://remote/author/1 friends list from http://remote and then for every user returned in that list we will contact the corresponding servers to pull in their friends. This ensures that we always have a stable and true version of who is friends with who.

Example post: `https://social.hydrated.app/Post/3ad37fb1-ca62-464a-9a97-1d7c9120f09e/`
```bash
curl -H "Authorization: Basic aHR0cHM6Ly9zb2NpYWwtdGVzdC5oeWRyYXRlZC5hcHA6MQo=" -H "X-User:https://social-test.hydrated.app/api/author/2afbf80a-10db-4e20-9caf-aea0e881f8b4" https://social.hydrated.app/api/posts/3ad37fb1-ca62-464a-9a97-1d7c9120f09e | jq "."
```

### Site Documentation  
[Please See](https://github.com/garyscary/group-CMPUT404-project/wiki/Site-Map)
### RESTFul API  
[Please See](https://github.com/garyscary/group-CMPUT404-project/wiki/RESTFul-API)

### Here's a link to our video:
[DEMO](https://vimeo.com/328222720)