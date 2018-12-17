**# Setup Git**

***

* To proceed with Git version control, click [here](https://git-scm.com/downloads) to download git and install it in your 
  local system.
* Open the Git command control and config your name(@any name) and mail(@used for github registration)<br>
     ex: git config --global user.name "admin" <br>
      <span><p> </p></span>git config --global user.email "your_email@youremail.com"
* Create your project folder<br>
        -> mkdir ~/Project_Name  
        -> cd ~/Project_Name
*  To tell current repository is git repository, open Git Bash in Project_Name and execute <br>
   -> git init
* Then add the Project_Name directory into Git using,<br>
   -> git add -f Project_Name 
* you can check latest changes or status of the files using,<br>
   -> git status
* Commit your code to local git by using,<br>
   -> git commit -m "commit_message"
* Now add git hub remote location to store your local copy usin, <br>
   -> git remote add origin https://github.com/git_userName/git_repositoryName
* To commit your changes first time use, <br>
   -> git push --set-upstream origin master
* To create and move to new branch use, <br>
   -> git checkout -b branch_Name
* Push the newly created branch to git remote
   -> git push origin sub_branch
* To view branch list use, <br>
   -> git branch

