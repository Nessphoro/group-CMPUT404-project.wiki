# Urls:
* 'Author/<uuid:pk>' - The page is in the Author category, with a given ID code

# Views:
* authorDetailedView - A view customized to convey the Authors profile information, friends, and posts.

# Templates:
* DetailView - A generic display view provided by Django

## Actions Supported:
Here the user can see the Authors profile information, the Authors posts (that the user is authorized to view), and both the accounts following the Author and the accounts the Author follows. The user is able to go to the Author pages of any Author listed on the page, or to the Post pages of an Post displayed on the Authors page (that the user is authorized to view). The primary action of this page is to follow the Author.

### Links:
[Home](https://github.com/garyscary/group-CMPUT404-project/wiki/Site-Map---Home-Page)

[Post](https://github.com/garyscary/group-CMPUT404-project/wiki/Site-Map---Post-Page)

[User](https://github.com/garyscary/group-CMPUT404-project/wiki/Site-Map---User-Page)

### Full Description
This is your fairly typical user profile page that you'd see on basically an site that allows for social interaction. The page has the persons username, their bio, a list of their posts you can see, and other amenities all revolving around the author and their interactions on the site. From here you can send the profiles owner a friend request, which automatically subscribes you to their public posts as part of your feed. People will primarily come to this page in order to send friend requests, or to see what the author has been posting away from the clutter of the primary feed.