### Stash
When you have changes create task in Jira and create new branch from it.  
Then make stash. It will grab all changes and put them to some detached location.  
```
git stash
```  
To check:  
```
git stash list
```  
Download changes (including new branch) with git pull and checkout to newly created branch:
```
git pull  
git checkout branchname  
```
Now you can return your changes:  
```
git stash pop 0
```   
Then make git push and create Pull Request in your Bitbucket menu.  


