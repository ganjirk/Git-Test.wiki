$ git Head .

-- Create new branch

$ git checkout -b newbranch existingbranch

-- Switch to branch

$ git checkout newbranch

-- merge changes to master without a fast-forward


$ git checkout master

$ git merge --no-ff newbranch

$ git clone

-- add files for commit

$ git add .

-- Current files status

$ git status

-- commit all changed files at once

$ git commit -m ""

$ git push origin master



$ git init -b main

$ git remote add origin  <REMOTE_URL> 

--Sets the new remote

$ git remote -v

--Verifies the new remote URL