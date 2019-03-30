
git ** get latest**
save you local changes to your local branch <br/>
	git add ./ file_name   -> stages your changes to your  local branch <br/>
	git commit -m 'your_msg_' -> commit your local changes in your branch only <br/>. 
	git pull origin master	-> get latest code from master branch <br/>
       git pull --rebase <br/>
**Push** <br/>
git push origin Prabhat -> push and saves code to the server with your previous commit messages.<br/>

**Get latest from the master**
_1. Commit your changes<br/>_
_2. git pull origin master<br/>_

******************************************

`git stash`
`git stash list`
`git stash push -m "message"`

Calling "git stash apply <stashname>" will also apply the specified Stash, but it will remain saved. 
You can delete it later via "git stash drop <stashname>".
git stash pop


--------------------------------------------------------------------------------------------------------------
		http://XXX/XX/automation-ui.git
		git clone -b <branch_Name> master_url.git or create branch on git portal with master branch. after clone move to clone folder till src file. Now it will display name of the branch.	

**-------------------------------- Undo the git last commit-------------**
 git reset --soft HEAD~1
**--------------Adding the exiting project to git-------------------**
1. create the repo in git
2. git init
3. git add .
4. git commit -m 'First commit'
5. git remote add origin remote repository URL
# Sets the new remote
git remote -v
# Verifies the new remote URL
6. git push origin master