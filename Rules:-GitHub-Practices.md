![](https://pbs.twimg.com/profile_images/378800000561692042/a26a14bdfa11b045632e66b05369bc48.png)
# [Semantic versionning](http://semver.org/). 
* 2.0.1 --> bug fix 
* 2.1.0 --> new features
# General:

1. **Never ever** push directly to the master branch. 
> This is a serious action that should be taken after developers reached a consensus.
2. **Always** use a branch for each new addition or bug fix 
> This is a practice that makes it easier to track changes and creates a well-organized branch tree for all developers.
3. **Before merging a branch to the master**, merge it to a version branch (e.g. branch name update_2.0.1), and then merge a version branch to master when it is ready and tag it accordingly. 
> This could help ensure that master stays stable for the users.

# Specific:
## **i) Management of large(r) files**
You may want to work with large files (e.g. demo data) during the development of new features. 
> **_Please be careful not to push those files into the repository, as we prefer GitHub repo to host source codes primarily_.** <br><br>To this end, we have hosted demo files on OSF (Open Science Framework) and defined methods in such a way that data will be downloaded and curated in a temporary folder. Indeed, this is time consuming to redo for testing each change you've made on the scripts.  

### Solution for developers: 
Please store your temporary demo files under **/tmp folder**. Git will pass the changes off for this directory when you push (please see .gitignore for further details). 

> This will prevent the neuropoly account from a snowball effect, which may cause bandwidth overflow after several pushes.  
