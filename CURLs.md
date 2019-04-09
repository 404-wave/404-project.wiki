# Author Profiles

GET an author profile:
```
curl https://waveAdmin:admin123@cmput404-wave.herokuapp.com/author/ca1f1376-64a8-47a0-87be-07a7058ba895/
```

# Posts

GET all public posts hosted on our server:
```
curl -H "X-UUID: 902f61fd-9513-49cf-9722-17d40230976d" https://waveAdmin:admin123@cmput404-wave.herokuapp.com/posts/
```

GET all posts visible to requesting user and the request comes from _our own server_ (this is the one that will return foreign posts -- can be used for populating the streams on our site):
```
curl -H "X-UUID: 902f61fd-9513-49cf-9722-17d40230976d" https://waveAdmin:admin123@cmput404-wave.herokuapp.com/author/posts/
```

GET all posts visible to the requesting user that are hosted on our server, and the request comes from a _connected Node_ :
```
curl -H "X-UUID: 902f61fd-9513-49cf-9722-17d40230976d" https://waveAdmin:admin123@cmput404-wave.herokuapp.com/author/posts/
```

GET all posts from a single author that are hosted on our server and are visible to the requesting user:
```
curl -H "X-UUID: 902f61fd-9513-49cf-9722-17d40230976d" https://waveAdmin:admin123@cmput404-wave.herokuapp.com/author/da986903-8f86-4fc3-ba02-69ef5e6e6e9f/posts/
```

GET a single post hosted on our server, only if it is visible to the requesting user:
```
curl -H "X-UUID: 902f61fd-9513-49cf-9722-17d40230976d" https://waveAdmin:admin123@cmput404-wave.herokuapp.com/posts/96089084-0cf7-408f-a405-2145e2089555/
```

# Comments

GET the comments from a post, only if the post is visible to the requesting user:
```
curl -H "X-UUID: 902f61fd-9513-49cf-9722-17d40230976d" https://waveAdmin:admin123@cmput404-wave.herokuapp.com/posts/ac009a47-a00d-439f-b0f5-e63f68a1d677/comments/
```

# Friends

GET the friends of an author hosted on our server:
```
curl https://waveAdmin:admin123@cmput404-wave.herokuapp.com/author/ca1f1376-64a8-47a0-87be-07a7058ba895/friends/
```