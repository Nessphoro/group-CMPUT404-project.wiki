Initially, we will focus on the following user stories:

- As an author, posts I create be private to me
- As an author, posts I create be private to another author
- As an author, posts I create be private to my friends
- As an author, posts I create be private to friends of friends
- As an author, posts I create be private to only friends on my host
- As an author, posts I create can be public
- As an author, posts I make can be in simple plain text
- As an author, I want to comment on posts that I can access
- As an author, When I befriend someone it follows them, only when
     the other authors befriends me do I count as a real friend.

Requirements to focus on:
- Provide a webservice interface that is restful
- Consider HTTP Basic Auth
- Implement a restful API for http://service/posts/postid
     - a PUT should insert/update a post
     - a POST should insert the post 
     - a GET with a postfixed "postid" should return the post
     - a GET without a postfixed "postid" should return a list of all "PUBLIC" visibility posts on your node
     - implement an alias http://service/posts/postid for Winter 2015 term projects.

Discussion:
Author class should have both posts and friends.

MIT/Apache2 license is fine.

Will be working with Django. Discussion to be had about MongoDB/ SQLlite.

Do some research on pug, djinga instead of using Django templates potentially. Links below:
Pug: https://github.com/pugjs/pug
Djinga: https://pypi.org/project/djinga/

Upcoming tasks:
Meet on Wednesday to confirm and divide tasks.
Make post to ask about the following user story: As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends.