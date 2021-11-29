## Title: Login/Signup
### Actor: User

### Scenario:
1. User can see a login/signup form.
1. Users need to input email and their password.
1. The system will authenticate the user email and password.
1. Users can recover their password.
1. Users will be able to save their login information by using the remember
1. Unregistered users can register to the system.

### Exception:
1. The required page is not available.
1. User lost connection to the server.
1. Database connection error.
1. Too many users trying to login/signup may crash the server.

### Precondition:
1. URL of the login page.
1. User must have internet connectivity.
1. User should have a valid name and password.

### Postcondition:
1. Successful: Users can successfully login to the system.
1. Unsuccessful: The system will stay in same page and will view an error message.
1. Exception: Stay on the same page if possible.<br/><br/>

## Title: View Newsfeed

### Actor: User

### Scenario:
1. A user will have their own newsfeed where they will be able to view posts from other users.
1. A user will be able to view photos uploaded by other users from their newsfeed.
1. A user will be able to read blogs posted by other users from their newsfeed.
1. A user will be able to visit other user’s profile pages from their newsfeed.

### Exception:
1. The required page is not available.
1. User lost connection to the server.
1. Database connection error.


### Precondition:
1. URL of the newsfeed page from the web browser.
1. User can read and write English.
1. User has internet connection.
1. Users are required to be logged in to the website.
1. Users are required to follow other users in order to view posts from those users.


### Postcondition:
1. Successful: Users can view their newsfeed successfully.
1. Unsuccessful: Due to server problems or database connection issues, a user may not be able to view their newsfeed. The system will ask the user to refresh the page.
1. Exception: Stay on the same page if possible.<br/><br/>


## Title: View  user profile

### Actor: User

### Scenario:
1. User can view own profile photo, posts of photos and blogs as a gallery.
1. User can  view edit option to edit user name,profile photo, user location, user's short bio.
1. User can upload photos and blogs using upload option.
1. User can view  number of followers and number of following user follow.


### Exception:
1. The required page is not available.
1. Too many server requests is not controllable for the  server
1. Too much user at the same time can cause server traffic.

### Precondition:
1. User has to be registered on the system.
1. User  data has to be in internal database to be shown on profile.
1. User has device that support internet service.
1. Users are familiar with web browsing and can interact with  websites.


### Postcondition:
1. Successful: User can successfully edit profile, view profile page.
1. Unsuccessful: Due to server error profile page can't not be loaded.User can see error messages and system are asking for try again.
1. Exception: Stay on the same page if possible.<br/><br/>


## Title:Post Photos/Blogs

### Actor: User

### Scenario:
1. Users will be able to post photos in their gallery.
1. Users will be able to add captions with their photos.
1. Users will be able to add hashtags with their photos.
1. Users will be able to share their experience by posting a blog.
1. Users will be able to give a title to their blog.


### Exception:
1. The required page is not available.
1. User lost connection to the server.
1. Database connection error.

### Precondition:
1. URL of the photo upload or post blog page.
1. User can read and write English.
1. User has internet connection.
1. Users are required to be logged in to the website.

### Postcondition:
1. Successful: Users can upload photos or create new blogs successfully.
1. Unsuccessful: Due to server problems or database connection issues, a user may not be able to upload photos or create new blogs. The system will ask the user to refresh the page.
1. Exception: Stay on the same page if possible. <br/><br/>


## Title:Follow/Unfollow Users.

### Actor: User

### Scenario:
1. While visiting another user’s profile page, a user will have the option to follow that user.
1. A user will also be able to unfollow other users.
1. Users can view who they are following.
1. Users can view their own followers.


### Exception:
1. The required page is not available.
1. User lost connection to the server.
1. Database connection error.


### Precondition:
1. URL of the profile page of a particular user.
1. User can read and write English.
1. User has internet connection.
1. Users are required to be logged in to the website.


### Postcondition:
1. Successful: Users can follow/unfollow other users successfully.
1. Unsuccessful: Due to server problems or database connection issues, a user may not be able to follow/unfollow other users. The system will ask the user to refresh the page.
1. Exception: Stay on the same page if possible. <br/><br/>


## Title:Like/comment 

### Actor: User

### Scenario: 
1. User can like other user’s post.
1. User can comment on other’s post.
1. User can check who liked their post.
1. User can check comments on their post.


### Exception:
1. The required page is not available.
1. User lost connection to the server.
1. Database connection error.


### Precondition:
1. Users have to be logged in into the system.
1. Users must have internet connectivity.

### Postcondition:
1. Successful: Users can like and comment posts.
1. Unsuccessful: Due to server problems or database connection issues, a user may not be able to like or comment on posts. The system will ask the user to refresh the page.
1. Exception: Stay on the same page if possible.<br/><br/>

## Title: Search for another users 

### Actor: User

### Scenario:
1. User have to put name of other user he /she wants to view.
1. User can view list of similar names to view portfolios  they want to view.
1. User can view follow /unfollow option with each of the similar list of names to follow or unfollow another users they want.
1. User can visit the profile  of another user he/she want to visit.

### Exception:
1. Too many server requests is not controllable for the  server.
1. Too much user at the same time can cause server traffic.
1. User input error.

### Precondition:
1. Users have internet connection.
1. Users have  devices that  support internet service.
1. Users are familiar with web browsing and can interact with  websites.
1. User has to be registered on the system.

### Postcondition:
1. Successful :user can search with user names 
1. Unsuccessful :Due to server problems and database error  user can't find the similar  search result. User can see error message.
1. Exception :stay in the same page if possible.<br/><br/>



## Title: View Photo Gallery

### Actor: User

### Scenario:
1. User have to go to a profile to view that user’s gallery
2. User can view different albums based on different filter tags on the gallery
3. User can view their uploaded posts on their gallery
4. User can check all the likes and comments on a post from the gallery

### Exception:
1. Too many server requests is not controllable for the server
2. Too much user at the same time can cause server traffic.

### Precondition:
1. User can read and write English.
2. User has device that support internet service.
3. User has internet connection.
4. User is familiar with web browsing and can interact with websites.
5. User has to be logged in to the website.

### Postcondition:
1. Successful: user can see gallery on profile
2. Unsuccessful: Due to server problems and database error user can't view the gallery.
User can see error message.
3. Exception: stay in the same page if possible.<br/><br/>


## Title: View Hashtags

### Actor: User

### Scenario:
1. User can add hashtags on their posts
2. User can view hashtags on other user’s post.
3. User can view relevant posts by clicking on the hashtags

### Exception:
1. The required page is not available.
1. Too many server requests is not controllable for the server.
1. Too much user at the same time can cause server traffic.

### Precondition:
1. User can read and write English.
2. User has device that support internet service.
3. User has internet connection.
4. User has to be logged in to the system.
5. Hashtag data has to be in internal database to view relevant posts.

### Postcondition:
1. Successful: User can successfully view relevant posts by clicking on hashtags.
2. Unsuccessful: Due to server error hashtag relevant posts can not be loaded. User can
see error messages.
3. Exception: stay in the same page if possible.<br/><br/>

## Title:  Add Watermark on Photos.

### Actor: Server

### Scenario:

1. Server will add username as watermark on each uploaded photos.
1. User can view watermarks on other users’ photos.

### Exception:
1. Too many server requests is not controllable for the server
2. Too much user at the same time can cause server traffic.

### Precondition:
1. User has device that support internet service.
2. User has internet connection.
3. User has to be logged in to the system.

### Postcondition:
1. Successful: User can successfully view watermarks on their photos.
1. Unsuccessful: Due to server error watermark can not be loaded. User can see error messages.
1. Exception: stay in the same page if possible.




