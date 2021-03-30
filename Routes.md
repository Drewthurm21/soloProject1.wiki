# Navigating the site

### show the main splash page to an unverified user.
  * /
 
### show the main page with custom feed for a registered user.
  * /home 

### show titles from a selected category.
  * /categories/:id

### Show stories from your favorited authors
  * /favorites

### Show stories written by you
  * /api/mystories

***

# User api routes

### Register for a new account
  * /api/user

### Delete your account
  * /api/

### Log into your account
  * /api/session (POST)

### Log out of your account
  * /api/session (DELETE)

### Follow an author you like
  * /api/follow (POST)

### Get available stories to read.
  * /api/stories
