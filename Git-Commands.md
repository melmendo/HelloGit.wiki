### PULL/FETCH
**fetch + merge fast forwards to latest**<br>
`git pull --ff-only upstream master`<br>
**fetch then merge**<br>
`git fetch upstream master`<br>
`git merge upstream/master`

### PUSH
**push all branches to remote repo**<br>
`git push -f`<br>
**push specific branch**<br>
`git push -u origin <branch_name>`<br>
**push specific branch to heroku**<br>
`git push heroku yourbranch:master`

### REBASE
`git rebase master`<br>
 It is important to update the time-stamp after rebasing<br>
`git commit --amend --reset-author`

### DIFF
`git log dev ^master --no-merges` -- show branches in dev but not master <br>
`git log master ^dev --no-merges` -- show branches in master but not dev<br>
`git diff --stat upstream/master`<br>
`git log --oneline --graph`<br>
**highlight trailing whitespace and such errors**<br>
`git diff --check <REPOSITORY/BRANCH>` <br>
**view diff's minus change**<br>
`git diff --stat -C <SHA>` <br>
**highlights exact changes down to the character**<br>
`git diff --word-diff=color`

**show differences since a certain commit**<br>
`git rev-list <SHA>..HEAD --no-merges --pretty=oneline --abbrev-commit`

**show differences since a date**<br>
git log --since="2017-06-12" --pretty=oneline

### REMOVE FILES
**Remove files all unstaged files from branch **<br>
`git checkout -- .`<br>
`git reset --hard`<br>
`git clean -fd`<br>

### STASH
**Stash new working set w/name**<br>
`git stash save "guacamole sauce WIP"` <br>
**show all stashes**<br>
`git stash list` <br>
**restore a stash**<br>
`git stash apply stash@{0}` 

### LOG
`git l`

### SQUASH
`git rebase -i <after-this-commit>`<br>
**the carrot represents your current branches parent**<br>
`git rebase -i <SHA>^` 

### GIT TRACKING
**remove tracking** 
[SO Article](http://stackoverflow.com/questions/1274057/making-git-forget-about-a-file-that-was-tracked-but-is-now-in-gitignore)<br>
`git update-index --assume-unchanged <file>`<br> 
**add tracking`**<br> 
`git update-index --no-assume-unchanged <file>`  

### GREP
`git grep -iF 'keyword'`<br>

### RESET
**Rewrite history**
[SO Article](http://stackoverflow.com/questions/4372435/how-can-i-rollback-a-github-repository-to-a-specific-commit)

`git reset --hard <old-commit-id>`

### GENERATE HASH
`openssl dgst -sha256 path/to/file`

### Heroku
**Push a feature branch** 
`git push heroku-staging feature-branch:master`

**Rake**
`heroku run:detached rake db:seed --remote heroku-staging`