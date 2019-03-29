# Author
## read
**GET** /api/author/{id}
<br>Returns a single author.

### Path parameters
The following parameters should be included in the URL path.
* id - unique identifier for author.

## friends > list
**GET** /api/author/{id}/friends
<br>Returns all friends of a particular author with id.

### Path parameters
The following parameters should be included in the URL path.
* id - unique identifier for author.

## friends > create
**POST** /api/author/{id}/friends
<br>Determines friends of author with id from a list of authors.

### Path parameters
The following parameters should be included in the URL path.
* id - unique identifier for author.

## friends > read
**GET** /api/author/{pk1}/friends/{pk2}
<br>Returns if author with id pk1 is friends with author with id pk2.
* pk1 - unique identifier for author sending friend request.
* pk2 - unique identifier for author receiving friend request.

### Path parameters
The following parameters should be included in the URL path.

## posts > list
**GET** /api/author/posts
<br>Returns the logged in author's feed of posts.
<br>Please include the header for X-User in the form http:/service/author/id

## posts > list_0
**GET** /api/author/{id}/posts/
<br>Returns all posts by a particular author denoted by author id.

### Path parameters
The following parameters should be included in the URL path.
* id - unique identifier for author.

# Friend Requests
## list
**GET** /api/friendrequest
<br>Send a friend request to user.

## create
**POST** /api/friendrequest
<br>Send a friend request to user.

### Request Body
Example:
```
{
	"query":"friendrequest",
	"author": {
		"id":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
		"host":"http://127.0.0.1:5454/",
		"displayName":"Greg Johnson"
                "url":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
	},
	"friend": {
		"id":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e637281",
		"host":"http://127.0.0.1:5454/",
		"displayName":"Lara Croft",
                "url":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",

	}
}
```

# Posts
## list
**GET** /api/posts
<br>Returns a list of all public posts on the server, alternatively if the request came from a node this endpoint will return all posts on the server.

## read
**GET** /api/posts/{id}
<br>Returns a single post in list form (as requested), per a post id specified in the url.
<br>Please include the header for X-User in the form http:/service/author/id

### Path parameters
The following parameters should be included in the URL path.
* id - unique identifier for post.

## comments > list
**GET** /api/posts/{id}/comments
<br>Returns a list of the comments attached to the post as per the id specified in the url.

### Path parameters
The following parameters should be included in the URL path.
* id - unique identifier for post.

## comments > create
**POST** /api/posts/{id}/comments
<br>Adds a comment to a post if permissions allows it.

### Path parameters
The following parameters should be included in the URL path.
* id - unique identifier for post.

Example
```
{
	"query": "addComment",
	"post":"http://whereitcamefrom.com/posts/zzzzz",
	"comment":{
	    "author":{
	           # ID of the Author
                   "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
		   "host":"http://127.0.0.1:5454/",
		   "displayName":"Greg Johnson",
		   # url to the authors information
                   "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
		   # HATEOS url for Github API
		   "github": "http://github.com/gjohnson"
	   },
	   "comment":"Sick Olde English",
	   "contentType":"text/markdown",
	   # ISO 8601 TIMESTAMP
	   "published":"2015-03-09T13:07:04+00:00",
	   # ID of the Comment (UUID)
	   "id":"de305d54-75b4-431b-adb2-eb6b9e546013"
	}
}
```