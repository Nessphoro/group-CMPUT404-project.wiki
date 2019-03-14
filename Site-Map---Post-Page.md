# Urls: 
* 'Post/<uuid:pk>/' , 
* 'Post/edit/<uuid:pk>' , 
* 'Post/delete/<uuid:pk>' , 
* 'Post/create/'

# Views: 
* PostDetailView, 
* PostUpdateView, 
* PostDeleteView, 
* PostCreateView

# Templates: 
* DetailView, 
* CreateView, 
* DeleteView, 
* CreateView

## Actions Supported: 
Here the user can see the Post, it's Author, and any Comments attached to the post. The user is able to go to the Post Authors profile page, any of the Comment Authors profile pages, the home page, and their own profile page if they are logged in. The primary actions of this page are to added Comments to a Post, rate the Post, and see what people are saying about it. 