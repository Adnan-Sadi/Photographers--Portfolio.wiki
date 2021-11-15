# Software Requirements Specification for Photographers' Portfolio Web Application

**Prepared By**  
Name: Afsana Chowdhury     ID:1731163642  
Name: Abu Adnan Sadi       ID:1912186042  
Name: Nusrat Jahan Khan    ID:1911878642  
Name: Mainuddin Hassan     ID:1812687042

# Revision History

# 1.Introduction
Photography is the art that preserves memories and conveys artistic expressions with the help of technology. Good photography is considered a skill, and there are many talented professional photographers around the world. Most photographers use social media, online portfolios, and other communities on the internet to showcase their work to get exposure. Many online photography communities, forums, and social media currently exist that are essential to a photographer’s marketing toolkit. Most of them have distinct features that make them unique, but using more than one platform to share photographs becomes a hassle for the photographer. If a web app could combine the best features of renowned existing platforms with an intuitive layout, it would be convenient for professional photographers and photography enthusiasts to communicate among themselves.

###  1.1 Purpose
The proposed project is a smart online photo-sharing platform that provides an easy way for photographers to share their images and stories related to their photography. This is a web-based project that overcomes the issue of photograph manipulation. Users can easily share their works with clients internationally. And the clients can rate the photographs by liking or commenting.
  
###  1.2 Intended Audience
* Web developers
* Project Managers
* Testers 
* Users

###  1.3 Intended Use
The system provides the service to view all contents like images, blogs, videos on the website. The user can browse the website and upload content by creating a profile.
###  1.4 Product Scope
As this is an online photo sharing and management application, using the website, a  user can discover their photography skills by sharing their photos, blogs, videos to the world from anywhere. The main purpose of this website is to connect photogenic people by showing their contents among photography enthusiasts. This service allows users to upload their favorite images, blogs by creating a profile. Users can also browse to get a look at content uploaded by other people. The main strategy of this website is to grow a showcasing platform for photographers globally. 


# 2.Overall Description

### 2.1 User Classes and Characteristics
This web-based application helps photographers or people who are interested in photography. Those interested in sharing their photography and photography-related blog with an enthusiastic audience and want a distraction-free platform, it is for them. This web application is user-friendly and intuitive, so anyone can use this application to hone their photography skills.

* user can be a Professional Photographer.
* user can be an amateur Photographer.
* user can be any photography enthusiast.
* user can be a photo-blogger.

### 2.2 User Needs
Photographers and photo-bloggers can use this application for sharing their photographs with interested audiences. If they want, they can follow other photographers to get updates on their newsfeed. The blogs could be used to talk about photography and any relevant topics. The comments and likes feature of this application will help the users connect with each other. 
 
### 2.3 Operating Environment
The operating environment for the Photographer’s Portfolio is as listed below:

**Operating system:** Any kind of OS which supports browsing.  
**Database:** MySQL.  
**Tools:** Python, PHP, Laravel Framework, Bootstrap.  

### 2.4 Constraints
* Since the website mainly deals with photos, we are required to have a large enough storage capacity to store all the data.
* A stable server connection is also required so that the web application can properly interact with the database.
* There is also a time constraint as we have to finish this project in less than two months.
 
### 2.5 Assumptions
* Users have a smartphone or pc with an internet browser to run the web application.
* Users have a basic understanding of the English language.
* Users have an internet connection.
* Users have previous experience with how to browse websites on the internet. 

# 3.Requirements

## 3.1 Functional Requirements

### 3.1.1 login/signup
As a user, I want to log in to the website, so that I have my own account.

**Confirmation:**  
* A user can sign up for the website with their own email and password.
* A user will have a remember me option so that he/she can log in to the website automatically in the future.
* If a user enters incorrect login information, he/she will see error messages and will have to try to log in again. 
* A user will have a forget password option so that he/she can reset the password if necessary.

### 3.1.2 User Profile
As a user, I want to show my profile on the platform so that other people can view my profile.

**Confirmation:**
* User can add a bio about themselves on the profile 
* User has his/her own followers on the profile 
* User has people they follow on the platform 
* User has photos they upload on the gallery

### 3.1.3 Newsfeed
As a user, I want a newsfeed to see the recent photos uploaded on the website by other users.

**Confirmation:**
* A user can view the recent photos uploaded by users they are following in their newsfeed.
* Users can view the recent photos uploaded in the hashtags they are following.
* A user can also view photos uploaded by other users or in other locations which they are not following.


### 3.1.4 Search by name
As a user, I can search different hashtags and names of this application's users.

**Confirmation:**
* A user can view all the images uploaded with particular hashtags by other users.
* A user can view the images uploaded by other users by searching names 


### 3.1.5 Comments/Likes
As a user, I want to be able to like and comment on photos so that I can easily express my opinions about a photo.

**Confirmation:**
* A user can like a photo.
* A user can comment on a photo.

### 3.1.6 Follow
As a user, I want to follow other users so that I can view future photos uploaded by those users.

**Confirmation:**
* A user can follow other users
* A user can also follow hashtags.
* A user can see who they are following on their profile page.
* A user can see their own followers on their profile page.

### 3.1.7 Photo Upload
As a user, I want to upload photos to change my profile picture and upload pictures to my gallery.

**Confirmation:**
* A user can upload their profile picture.
* A user can upload photos to their gallery.
* A user can add a caption while uploading their photos.

### 3.1.8 Auto watermark username on photos
As a user, I want to add watermark on the photos I upload on my gallery so that my uploaded 
future photos will be secure from unauthorized use or theft.

**Confirmation:**
* A user can add watermarks to their photos.
* A user can view watermarks on other users’ photos.
* A user can choose whether to add a watermark to their photos or not.

### 3.1.9 Blog
As a user, I want to create blogs on my profile to share my relevant thoughts and stories with others on the platform.

**Confirmation:**
* A user can create blog posts from their profile
* A user can add hashtags to the blog posts on their profile
* A user can see their blog posts on their own profile
* A user can view blog posts on their newsfeed

### 3.1.10 Gallery
As a user, I want to have a gallery on my profile so that other users and I can view all the photos I have uploaded on this platform.

**Confirmation:**
* A user can see their uploaded photos on the gallery
* A user can add different filter tags to their photos to make albums
* A user can check all comments and likes on photos by opening them from the gallery
* A user can see all the photos uploaded by other users on that users’ gallery

### 3.1.11 Hashtag
As a user, I want to have an option to add hashtags to my posts and also check other posts with hashtags that have been uploaded on the website.

**Confirmation:**
* A user can add hashtags to their posts
* A user can add different hashtags to their photos to make albums
* A user can search by hashtags to see relevant photos and blog posts
* A user follow hashtags to view relevant posts on their newsfeed

## 3.2 Non Functional Requirements

### 3.2.1 Performance Requirements

* The system must not accumulate high numbers of users without any fault.
* Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.

### 3.2.2 Security Requirements

* The system will use a secure database.
* Normal users can just read or write information, but they can not edit or modify existing information

### 3.2.3 Error Handling

* OS must handle expected or unexpected errors in ways that prevent loss in information and long downtime period.

### 3.2.4 Safety Requirements
* System use must not cause any harm to human users.
* System must not cause any financial harm to human users.





 

 


 

 