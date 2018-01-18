# [Semantic versionning](http://semver.org/). 
* 2.0.1 --> bug fix 
* 2.1.0 --> new features
# General:
1. all users should completely stop pushing directly to master 
2. use a branch for each new independent feature or bug fix 
3. before merging the branch to master, merge it to a version branch (e.g. branch name update_2.0.1), and then merge a version branch to master when ready and tag it accordingly. This could help ensure that master stays stable for the users.

**# Specific:**
## **i) Management of large(r) files**
You may want to work with large (e.g. demo data) during development of new features. _Please be careful not to push those files into the repository, as we prefer GitHub repo to host source codes primarily_. To this end, we have hosted demo files on OSF (Open Science Framework) and defined methods in such a way that data will be downloaded and curated in a temporary folder. Indeed, this is time consuming to redo for testing each change you've made.  

### _Solution for developers: _
Please store your temporary demo files under /tmp folder. Git will pass the changes off for this directory when you push (please see .gitignore for further details). 

This will prevent the neuropoly account from a snowball effect, which may cause bandwidth overflow after several pushes.  
