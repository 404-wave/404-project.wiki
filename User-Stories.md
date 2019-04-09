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

####  As an author, posts I create be private to another author
ASSUMPTIONS - We only let the user select from people on their server and friends from other servers
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Start typing into "What's on your mind" section
1. Select "Private"
1. Select any number of users from the checkbox list of names
1. Share post
1. This post will only show to you and those users you have selected<br>


####  As an author, posts I create be private to friends of friends
ASSUMPTIONS  - we assume server side responsibility for this. As in - we only send out FOAF posts to another requestor and do not expect them to filter out the actual FOAF posts
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Start typing into "What's on your mind" section
1. Select "FOAF" for privacy
1. Share post
1. This post will only show to you, friends and FOAF<br>

<br><br>

####  As an author, posts I create can be public
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Start typing into "What's on your mind" section
1. Select "public" for privacy
1. Share post
1. This post will only show to you and other servers<br>


####  As an author, posts I make can be in markdown
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Start typing into "What's on your mind" section
1. Select "markdown" in dropdown for content-type
1. Ensure you are using markdown
1. Share post
1. Notice the markdown is now reflected in the post that shares on the stream<br>

####  As an author, I want a consistent identity per server
_Example_
   * Authors have an associated UUID which will allow a consistent identity for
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
####  As an author, I want to pull in my github activity to my “stream”
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Select the "Github" tab next to "Stream"
1. Notice the github activity coming from sewingpillows https://github.com/sewingpillows
<br><br>
####  As an author, I want to post posts to my “stream”
1. See the first user story
<br><br>
####  As an author, I want to post posts to my “stream”
1. See the first user story
<br><br>
####  As an author, I want to delete my own posts
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Search for any post in the stream you created
1. Hover over the pencil image on the lower right side and select "Delete"
<br><br>
####  As an author, I want to befriend remote authors
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Search for a post from waveAwesome from https://myblog-cool.herokuapp.com/
1. Click the username and get redirected to the profile page for that user
1. Select "Follow" and a friend request will be sent to that server
<br><br>
####  As an author, I want to feel safe about sharing images and posts with my friends – images should not publicly accessible without authentication.
1. Click the logout button
2. Attempting to navigate to the URL of a post will prompt the user to log in first.
<br><br>
####  As an author, I want un-befriend local and remote authors
ASSUMPTION  - we assume other servers are unfriending locally. To keep track of this, when ever a user goes to homepage, we query their friends servers to see if there is any change in friend status.
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. From the top navigation banner, select "Friends"
1. On the "Friends" page, click the "Friends" icon. 
1. Click any friend icon
1. Once on their profile page, unfollow them
<br><br>
####  As an author, I want to be able to use my web-browser to manage my profile
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. From the top navigation banner, click the "person" icon
1. Select "My Profile" from the dropdown 
1. On the profile page, select the "Edit" button
1. Update and save any information
<br><br>
####  As an author, I want to be able to use my web-browser to manage/author my posts
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. Select any post you have created from your stream
1. Hover over the pencil image on the lower right side and select "Edit"
1. On the edit profile page, you can edit any details you see
1. Share
1. The post detail will show, or go back to "Home" by selecting Home in the top navigation bar
<br><br>
####  As a server admin, I want to be able add, modify, and remove authors.
1. Ensure you are signed in as waveAdmin and go to https://cmput404-wave.herokuapp.com/admin/users/user/
1. You can add/modify/remove any author through the django ui (But please don't as some users are from other servers)
<br><br>
####  As a server admin, I want to be able allow users to sign up but require my OK to finally be on my server
1. Make an account via https://cmput404-wave.herokuapp.com/register/
1. On another browser, ensure you are signed in as waveAdmin and go to https://cmput404-wave.herokuapp.com/admin/users/user/
1. Go to the user you just created, and notice the option called "Active". Any newly registered user will not be active unless we as admin select this option
<br><br>
####  As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends.
1. We can query the follow table for any friends of an author. If need the post for that authors friends, we can simply query the api for author posts by those listed friends. 
<br><br>
####  As a server admin, I want a restful interface for most operations
1. Please see the README for a complete guide to the API endpoints
<br><br>
####  As an author, other authors cannot modify my data
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. On the stream, notice you can only see the 'pencil' icon for your posts. 
1. Go to the user you just created, and notice the option called "Active". Any newly registered user will not be active unless we as admin select this option

####  As an author, other authors cannot modify my data
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
1. On the stream, notice you can only see the 'pencil' icon for your posts. 
1. Go to the user you just created, and notice the option called "Active". Any newly registered user will not be active unless we as admin select this option

####  As an author, I want to comment on posts that I can access
ASSUMPTIONS - As we understood that posts should only really be shared among authenticated nodes, we require basic auth for posting comments. This means we can only post comments to authenticated servers. 
1. Ensure you are signed in and go to https://cmput404-wave.herokuapp.com/home/
2. Select "View More" on any post you see
3. On the post details page you should be able to add comments to that post
<br><br>
####  As an author, my server will know about my friends 
1. Ensure you are signed in as admin and go to https://cmput404-wave.herokuapp.com/admin/friends/follow/
1. We click "Follows". Any friendship will have a reciprocal row in this table

<br><br>
####  As an author, When I befriend someone it follows them, only when the other authors befriends me do I count as a real friend. 
1. As admin follow a local user
1. As that local user, create a post for friends
1. Admin will not be able to see the the post
1. As the befriended local user, confirm the friend request
1 As admin the friend post will now show

<br><br>
<br><br>
####  As an author, I want to know if I have friend requests.
1. Go to the friends page using the "Friend" in the navigation. 1 notification will show from kerry1

####  As an author I should be able to browse the public posts of everyone
1. Click the "stream" tab to view all publicly available posts
<br><br>
<br><br>
####  As an author I should be able to browse the posts of others depending on my status
1. The stream will display posts relative to your status (eg: you will not see a post from an author on a foreign server if the foreign author set the post to be server only).
<br><br>
<br><br>
#### As a server admin, I want to be able to add nodes to share with
Please see the guide linked [here](https://github.com/404-wave/404-project/wiki/Guide-for-adding-nodes) for how to add nodes
<br><br>
<br><br>
#### As a server admin, I can limit nodes connecting to me via authentication.
Authentication is required to connect to nodes. For more details, please see the guide linked [here](https://github.com/404-wave/404-project/wiki/Guide-for-adding-nodes)
<br><br>
<br><br>
#### As a server admin, node to node connections can be authenticated with HTTP Basic Auth
HTTP Basic Auth is used to connect to nodes. For a guide on how to connect to a node, see [here](https://github.com/404-wave/404-project/wiki/Guide-for-adding-nodes)
<br><br>
<br><br>
#### As an author, I want to be able to make posts that are unlisted, that are publicly shareable by URI alone (or for embedding images)
1. Clicking the image in an image post will redirect you to the data uri of the image which is publicly shareable and can be embedded.
<br><br>
<br><br>
