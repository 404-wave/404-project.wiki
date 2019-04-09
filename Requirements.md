* Implement the webservice as described in the user stories
   * See https://github.com/404-wave/404-project/wiki/User-Stories
* Provide a webservice interface that is restful
 Provide a web UI interface that is usable
* Prove your project by connecting with at least 2 other groups.
   * Connected with http://dispersal-app.herokuapp.com/
   * Connected with https://myblog-cool.herokuapp.com/
   * Connected with ##### (another version of our site)
* Make a video demo of your blog (desktop-recorder is ok)
   * https://youtu.be/7JXo1xYwdx4
* Follow the guidelines in the example-article.json for the URLs and services
   * see https://github.com/404-wave/404-project/blob/master/README.md for our api
*  example-article.json is adhered to.
   * see https://github.com/404-wave/404-project/blob/master/README.md for our api
*  Enforce some authentication
   * We use HTTP Basic Auth

[ ] friend querying via POSTs to http://service/friends/userid
[ ] friend2friend querying via GETs to http://service/author/<userid>/friends/<userid>
[ ] implement author profiles via http://service/author/userid
[ ] implement a restful API for http://service/posts/postid
a PUT should insert/update a post
a POST should insert the post
a GET with a postfixed “postid” should return the post
a GET without a postfixed “postid” should return a list of all “PUBLIC” visibility posts on your node
implement an alias http://service/posts/postid for Winter 2015 term projects.
[ ] FOAF verification involves the 3 hosts of the 3 friends A->B->C assuming A B C reside on different hosts.
[ ] Allow users to accept or reject friend requests
[ ] friend requests can be made by POSTing a friend request to http://service/friendrequest
[ ] http://service/author/posts (posts that are visible to the currently authenticated user)
[ ] http://service/author/{AUTHOR_ID}/posts (all posts made by {AUTHOR_ID} visible to the currently authenticated user)
[ ] Images get the same protection that posts get as they are POSTS
