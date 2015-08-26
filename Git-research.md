Very good: https://www.atlassian.com/git/tutorials    

**Add** (adds files to the commit)
git add *  
Caution when you delete a local file, don't use: git add *, you must specify the exact file  

**Attach a remote location to the local git:**  
git remote add origin https://github.com/user/test.git  

**Log** (get the latest log of what is new), less verbose with pretty oneline  
git log --pretty=oneline  

**Set your name and email**  
git config --global user.email you@example.com  
git config --globaluser.name “username”  

**Status** (get the current status)  
git status

**Commit** (current changes w/ msg)  
git commit -m "created index file"  

**Push** (Uploads the current from the local git commits to the   remote git)    
git push origin master  
caution: you may want to do a "git fetch origin master" after a push, to arrive at the same point in time as the remote, as an alternative you can just push again and you will arrive at the the same point in time as the remote.

**Pull** (Download remote commits to local repo)  
git pull origin master
/usr/local/git/bin/git push https://user:pass@github.com/user/test.git master

**Attach remote repo**: (ssh)  
git remote rm origin    
git remote add origin 'git@github.com:username/repo.git'    
Maybe:  
git remote set-url origin git@github.com:user/test.git  
git remote set-url origin https://user:pass@github.com/user/test.git  

**Cherry:** (can be used to assert if there are any local commits ready to be pushed)  
git cherry -v https://user:password@github.com/user/test.git ma  

**Pull:**  
In the simplest terms, git pull does a git fetch followed by a git merge.  

**Manual clone** ( supports pre existing files in the folder):  
"git init" <--Installs the invisible .git folder   
"git remote add origin https://github.com/eonist/testing.git" <-- attach a remote repo  
"git fetch origin master" <--Download the latest .git data  
"git checkout master" <-- Downloads all the **files** from the remote repo  
"git fetch origin master" <-- Again to download the latest .git data  

**Clone into a pre existing folder in OS X: must be empty**  (can't have preexisting files)  
git clone https://github.com/eonist/testing.git /Users/John/test

**Go into the folder** (your in the user dir, use ../to get backward):  
cd desktop/test