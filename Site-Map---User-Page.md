# Urls:
* 'User/<str:pk>/' - The page is in the User category, with a given ID code

# Views:
* User1 - A view used for initial testing, since customized to allow the user to change their profile information, create new posts, and accept or reject friend requests.

# Templates:
* DetailView - A generic display view provided by Django

## Actions Supported:
This is the users profile page, where they can set their information, accept or deny friend requests, and make new posts. The user is able to go to the Author pages of any Author listed on the page, or to the Post pages of an Post of theirs. The primary actions of this page are to create new posts, and to manage the users profile information. 