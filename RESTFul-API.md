### API Root & Overview

Our RESTFul API is at http://service/api/, built using the django-restframework.

Below defines how to access the features required from the requirements.org page and the example provided as per the CMPUT 404 example json document. 

### Authors

**http://service/api/author/**  
This url is root for authors objects and will display a list of all authors present on the site.

**http://127.0.0.1:8000/api/Author/{uuid}/**  
For a given author, defined by their uuid, this page currently defines the authors details in the format of the example json file if the author exists.

**http://127.0.0.1:8000/api/Author/{uuid}/posts/**  
For a given author, defined by their uuid, this page will contain a list of all posts made by this author currently visible to the logged in user.

### Posts
**http://service/api/posts/**  
Displays the publicly visible posts at the time. If used while when a user is logged in, this will return their personalized feed. 


**http://service/api/posts/{uuid}/**  
Displays a particular post or an error if the post is marked private (to the current user). 

**http://service/api/posts/{uuid}/comments/** 
Displays the comments related to a particular post, or an error if the post is marked private (to the current user).

