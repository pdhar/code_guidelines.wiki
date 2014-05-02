```bash

# View all git remote configs
git remote -v

# Pull particular branch to local only
git clone -b <branch name> --single-branch < git clone url >

# Viewing Remote Origin
git remote show origin

# Pushing particular branch to remote 
git push <remote> <local branch name>:<remote branch to push into>

# Adding Heroku App to Git remote where <project> is the name of the heroku app

# 1. Using Heroku Toolbelt
heroku git:remote -a project
# 2. Using git
git remote add heroku git@heroku.com:project.git
 
```