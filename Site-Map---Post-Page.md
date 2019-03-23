# Urls: 
* 'Post/<uuid:pk>/' - The page is in the Post category, with the given Post ID code.
* 'Post/edit/<uuid:pk>' - If the page exists and has a given Post ID code it can be edited in the edit subcategory.
* 'Post/delete/<uuid:pk>' - If the page exists and has a given Post ID code it can be deleted in the delete subcategory.
* 'Post/create/' - The page where the user creates a new Post.

# Views: 
* PostDetailView - The view used for the Post page, used to convey the Author, Post, and Comments attached to the post. 
* PostUpdateView - The view used for editing Posts, which provides the Post information and allows for new inputs.
* PostDeleteView - The view used for deleting Posts, which displays the Post and asks the Author whether they want to delete it. 
* PostCreateView - The view used for creating Posts, which asks the Author for input. 

# Templates: 
* DetailView - A generic display view provided by Django
* CreateView - A generic display view provided by Django
* DeleteView - A generic display view provided by Django
* CreateView - A generic display view provided by Django

## Actions Supported: 
Here the user can see the Post, it's Author, and any Comments attached to the post. The user is able to go to the Post Authors profile page, any of the Comment Authors profile pages, the home page, and their own profile page if they are logged in. The primary actions of this page are to added Comments to a Post, rate the Post, and see what people are saying about it. 

### Links:
[Home](https://github.com/garyscary/group-CMPUT404-project/wiki/Site-Map---Home-Page)

[Author](https://github.com/garyscary/group-CMPUT404-project/wiki/Site-Map---Author-Page)

[User](https://github.com/garyscary/group-CMPUT404-project/wiki/Site-Map---User-Page)

### Full Description
This page is the backbone of the site, allowing the user to see the entirety of any given post, and participate in the comments attached to it. However, the user will only know this page exists if they have permission to view the given post, otherwise it will not appear in their feed or on the authors page, and any attempt to connect to it directly will result in a 403 error. 
