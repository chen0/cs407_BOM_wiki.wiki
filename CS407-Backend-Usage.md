To make a GET/POST request, download [Postman](https://www.getpostman.com/) or use your favorite app. 

DEMO API at **http://soranoumi.org:7777/api/<parameter\>** (if the server is not up, send me a DM)  

color indicator: 
![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `UPDATED` ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) `Requires Token` ![#f1cf12](https://placehold.it/15/f1cf12/000000?text=+) `Only available on server` ![#55b437](https://placehold.it/15/55b437/000000?text=+) `Video Demo`

***

Table of contents
=================

<!--ts-->
   * **User Related**
      * [Account Registration](#account-registration)
      * [Account Login](#account-login)
      * [Getting User Profile](#getting-users-profile-as-a-guest)
      * [View Avatar](#--view-user-avatar)
      * [Edit User Profile](#---edit-user-profile)
   * **Post Related**
      * [Upload Post](#---upload-a-post)
      * [View Post](#view-a-post)
      * [View All Posts From A User](#view-all-post-from-a-user)
      * [View All Posts From One Category](#view-post-by-tags)
      * [Edit Post](#--edit-post)
      * [View Picture In Post](#-view-picture-in-post)
<!--te-->

# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) Account Registration:   
send a JSON object to /user through POST (http://soranoumi.org:7777/api/user)  

DEMO: 
```
{      
    "username": "test",  // REQUIRED. backend DO NOT check email format. 
    "password": "test",  // REQUIRED. 
    "nickname": "test"   // OPTIONAL. User can edit through edit profile API. 
}
```
if success, the following JSON will return: 
```
{
    "error": "Success", 
    "token": "a33289f"    //actual token is longer
}
```
if something wrong happens, then the following JSON will return, and the browser will pick up the error code automatically (see backend code) from the response. 
```
{
    "error": "This user already exist!"
}
```
### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:  
[Normal Registration Process](http://soranoumi.org/movie/cs407/Registration.mp4)  
[Registration with nickname](http://soranoumi.org/movie/cs407/Registration_nickname.mp4)  
[Error checking: User already exist](http://soranoumi.org/movie/cs407/Registration_exist.mp4)  

# Account Login:   
send a JSON object to /login through POST  
DEMO: 
```
{
    "username": "test",
    "password": "test"
}
```
Upon successful login, The following will return. 
```
{
    "error": "Success",
    "token": "eycXPBrQE" \\actual token will be much longer. 
}
```
The **token** will be stored automatically to browser's localStorage. you can verify the token from console with `localStorage.getItem('token')`  
This token enable the webapp to remember the login status, as well as letting the backend figure out which user is sending a request. It is **very important** to keep this token. The lost or modify of the token will resulting the backend returns an error.   

If the login is not successful, then the returning JSON will contain the corresponding message (e.g. user not exist / incorrect password) just like above, and the browser will again pick up the error code automatically (try itself to see how it works :)).   

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[Login with error checking](http://soranoumi.org/movie/cs407/Login.mp4)    

# Getting user's profile as a guest
send a GET request to the following: /user/:username  

Example:   
send a GET request to http://soranoumi.org:7777/api/user/a    
the following will be returned
```
    username: username      
    nickname: nickname      //if there is a nickname 
```

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[Getting User Data (both with or without nickname scenarios)](http://soranoumi.org/movie/cs407/Getting_User_Profile.mp4)    

# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)  View User avatar   
send a GET request to /user/:username/avatar, token is not required.   

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[View User Avatar](http://soranoumi.org/movie/cs407/User_Avatar.mp4)  

# ![#1589F0](https://placehold.it/15/1589F0/000000?text=+)   Edit User Profile 
send a form object to /user through PUT WITH token, the form can include the following fields
```
    avatar: file      //optional
    nickname: text    //optional
    password: text    //optional
```
**IMPORTANT!!** Don't forget to include the token in the header, refer the token usage above. Otherwise I don't know which user's profile you are changing.   

If any field is left blank, then it is not going to be changed.   
Or on front-end, if any value is blank, just remove the corresponding key.   

Avatar accept JPG/JPEG/PNG/GIF with no size limit (yet).   

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[Edit User Profile With All Field](http://soranoumi.org/movie/cs407/Edit_user_all_field.mp4)    
[Edit User Profile With Some Field](http://soranoumi.org/movie/cs407/edit_user_profile_some_field.mp4)    
[Edit User Profile With Invalid Token / Not Logged In](http://soranoumi.org/movie/cs407/edit_user_profile_invalid_token.mp4)    

# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) ![#1589F0](https://placehold.it/15/1589F0/000000?text=+)  Upload a post

send a form object to /post through POST, the form can include the following fields
```
    title: text                             //required
    tag: text                               //required, must be either 'secondhand', 'sublease' or 'shareride'
    price: text (number, float is OK)       //optional
    content: text                           //optional
    picture: file                           //optional
    picture: file                           //send another picture, up to 9 files. 
```  
Expect the server returns the following in JSON:  
```
{  
    "error": "Success",
    "pid": "5a7b00a"     //actual PID is longer
}  
```

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[Upload Post Containing All Field](http://soranoumi.org/movie/cs407/upload_post_full.mp4)    
[Upload Post Partial Field and Error Checking](http://soranoumi.org/movie/cs407/upload_post_error_case.mp4)        

# View a post  
send a GET request to /post/:pid, expect the server returns following in JSON: 
```
{
    "title": "post title here",
    "tag": "secondhand", 
    "price": 15.61,                        // if exist
    "content": "post content here",        // if exist
    "username": "some username",
    "nickname": "some nickname",           // if exist
    "time": "2018-02-08T01:13:13.348Z"     // In UTC
    "picture": ["a.png", "b.png"]          // if exist
}
```  

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[View A Post](http://soranoumi.org/movie/cs407/view_post.mp4)           


#  View all post from a user  
send a GET request to /user/:username/posts, expect the following: 
```
{
    "error": "Success",
    "posts": [  //if there's an error this field may not exist. This field may also be empty
        {
            "time": "2018-02-21T09:08:35.266Z",
            "picture": [],
            "_id": "5a8d3713cb53cc2229cab667",         //pid
            "title": "asdf",
            "tag": "secondhand"
        }, 
        {
            "time": "2018-02-21T09:23:18.024Z",
            "picture": [],
            "_id": "5a8d3a865a8a4f242f4885d9",
            "title": "asdf",
            "tag": "secondhand"
        },
        {
             // more potential posts
        }
    ]
}
```

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[View All Post From a User](http://soranoumi.org/movie/cs407/view_post_from_a_user.mp4)   
[View All Post From a User Error Checking](http://soranoumi.org/movie/cs407/view_post_from_a_user_error.mp4)         

#  View post by tags  
send a GET request to /post/:tag/:pagenumber  
tag **must be** one of the following: secondhand, sublease, shareride  
page number must be a integer  
expect the following: 
```
{
    "error": "Success",
    "posts": [  //if there's an error this field may not exist. This field may also be empty
        {
            "time": "2018-02-21T09:32:20.082Z",
            "picture": [],
            "_id": "5a8d3ca48ec93f257ec9790a",           //pid
            "uid": {
                "_id": "5a8d356a8ea81320ef108109",       //uid
                "username": "sora"
            },
            "title": "asdf",
            "tag": "secondhand"
        }, 
        {
            "time": "2018-02-21T09:32:19.162Z",
            "picture": [],
            "_id": "5a8d3ca38ec93f257ec97909",
            "uid": {
                "_id": "5a8d356a8ea81320ef108109",
                "username": "sora"
            },
            "title": "asdf",
            "tag": "secondhand"
        },
        {
             // more potential posts
        }
    ]
}
```
The server will return 30 items / page, descending by date. 

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[View All Post By Tags](http://soranoumi.org/movie/cs407/view_post_by_tags.mp4)   
[View All Post By Tags Error Checking](http://soranoumi.org/movie/cs407/view_post_by_tags_error.mp4)         


# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Edit Post  
Send a form using PUT request to /post/:pid, the form can include the following fields
```
    title: text                             //required
    tag: text                               //required, must be either 'secondhand', 'sublease' or 'shareride'
    price: text (number, float is OK)       //optional
    content: text                           //optional
```  
when success, expect the following in JSON: 
```
{
    "error": "Success"   
}
```

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[Edit Post's Scenario 1](http://soranoumi.org/movie/cs407/Edit_post.mp4)   
[Edit Post's Scenario 2](http://soranoumi.org/movie/cs407/Edit_post_partial.mp4)    
[Edit Post's Error Checking](http://soranoumi.org/movie/cs407/Edit_post_error.mp4)       

# ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) View picture in Post  
Send a GET request to /post/picture/:file  
Example: /post/picture/a.png

### ![#55b437](https://placehold.it/15/55b437/000000?text=+) VIDEO DEMO:   
[View Picture In Post](http://soranoumi.org/movie/cs407/View_picture_in_post.mp4)  