# [Semantic versionning](http://semver.org/). 
* 2.0.1 --> bug fix 
* 2.1.0 --> new features
# Rules:
1. all users should completely stop pushing directly to master 
2. use a branch for each new independent feature or bug fix 
3. before merging the branch to master, merge it to a version branch (e.g. branch name update_2.0.1), and then merge a version branch to master when ready and tag it accordingly. This could help ensure that master stays stable for the users.