#### As an author I want to make posts
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Start typing into "What's on your mind" section
1. Ensure content-type is "text" in dropdown
1. Select share to save your post

#### As an author, posts I create can link to images
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Start typing into "What's on your mind" section
1. Select markdown
1. Create an inline post using this text and share
```bash
inline-post example:
![alt text](https://raw.githubusercontent.com/404-wave/404-project/master/static/images/slothempty.png "Slothy")
```
_Example_
   * https://cmput404-wave.herokuapp.com/posts/detail/2790fc49-5b30-46ca-9c3b-14ccec31f9cd/
<br><br>
#### As a server admin, images can be hosted on my server.
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Select upload an image tab
1. Upload image and save
1. A post will show which holds your image and will be shared to other servers <br>
_Example_
   * https://cmput404-wave.herokuapp.com/posts/detail/19d0c2c9-efdd-48f1-80d5-f92290703ffb/
<br><br>

####  As an author, posts I create be private to me
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Start typing into "What's on your mind" section
1. Select "Private" or "Only Me"
1. Share post
1. This post will only show to you<br>
_Example_
   * Sign in as waveAdmin and go to https://cmput404-wave.herokuapp.com/posts/detail/7fd258e1-9414-4667-a84b-0683a5637052/
   * Sign in as bob and notice the same post does not show on your stream
<br><br>

####  As an author, posts I create be private to another author
ASSUMPTIONS - We only let the user select from people on their server and friends from other servers
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Start typing into "What's on your mind" section
1. Select "Private"
1. Select any number of users from the checkbox list of names
1. Share post
1. This post will only show to you and those users you have selected<br>
_Example_
   * Sign in as waveAdmin and search for post called "Private to waveAmin"
   * Sign in as bob and search for post called "Private to waveAmin". You will not find it as it is only viewable to waveAdmin
<br><br>

####  As an author, posts I create be private to friends of friends
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Start typing into "What's on your mind" section
1. Select "FOAF" for privacy
1. Share post
1. This post will only show to you, friends and FOAF<br>
_Example_
   * Sign in as waveAdmin and search for post called "FOAF post" from a user called zach1. Notice the privacy is FOAF
   * Click on the the username of zach1(https://cmput404-wave.herokuapp.com/home/profile/cmput404-wave.herokuapp.com195389e2-fef7-404f-b40a-aa1179d16845) on the post and notice you do not follow them (so cannot be friends)
<br><br>

####  As an author, posts I create can be public
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Start typing into "What's on your mind" section
1. Select "public" for privacy
1. Share post
1. This post will only show to you and other servers<br>
_Example_
   * Sign in as any user on cmput404-wave.herokuapp.com and search for "Hello Ruby - This is a public post". This is a public post
<br><br>
####  As an author, posts I make can be in simple plain text
1. See story above or first story
<br><br>

####  As an author, posts I make can be in markdown
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Start typing into "What's on your mind" section
1. Select "markdown" in dropdown for content-type
1. Ensure you are using markdown
1. Share post
1. Notice the markdown is now reflected in the post that shares on the stream<br>
_Example_
   * Sign in as any user on cmput404-wave.herokuapp.com and go to https://cmput404-wave.herokuapp.com/posts/detail/24a8c185-6de8-4205-b66b-6fd6cb00fd19/
<br><br>

####  As an author, I want a consistent identity per server
_Example_
    * TODOD
<br><br>

####  As a server admin, I want to share or not share posts with users on other servers.
_Example_
    * Sign in as waveAdmin, and go to https://cmput404-wave.herokuapp.com/admin/users/nodesetting/1/change/
    * You can opt to enable to disable post-Sharing
<br><br>
####  As a server admin, I want to share or not share images with users on other servers.
_Example_
    * Sign in as waveAdmin, and go to https://cmput404-wave.herokuapp.com/admin/users/nodesetting/1/change/
    * You can opt to enable to disable image-sharing
<br><br>
####  As a server admin, I want to host multiple authors on my server
_Example_
    * Sign in as waveAdmin, and go to https://cmput404-wave.herokuapp.com/admin/users/user/
    * A list of all authors on our webservice will show
<br><br>