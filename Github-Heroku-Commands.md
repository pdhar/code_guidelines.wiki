```bash

# Remove existing file from git
git rm --cached

# Push local repo to heroku master
git push heroku <local_branch_name>:<master_branch>

# View all git remote configs
git remote -v

# Remove origin config
git remote remove origin

# Pull particular branch to local only
git clone -b <branch name> --single-branch < git clone url >

# Viewing Remote Origin
git remote show origin

# Pushing particular branch to remote 
git push <remote> <local branch name>:<remote branch to push into>

# Adding Heroku App to Git remote where <project> is the name of the heroku app

# 1. Using Heroku Toolbelt
heroku git:remote -a project -r remote_name
# 2. Using git
git remote add heroku git@heroku.com:project.git
 
```