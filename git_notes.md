# Git Basics
## Configure Globals
```
git config --add --global user.name "github_username_here"
git config --add --global user.email "email@example.com"
git config --global init.defaultBranch main
```
## To Check Config
```
cat ~/.gitconfig
```

## Plumbing 
### To see the content of hash Example: To read the commit object hash
```
git cat-file -p 762fb3e4d4d1f20cf5bbc839728ce1d7f9400c58
```

## Porceline Commands (Half the time used)
```
git status 
git add  # add untracked files to staging area
git commit -m "commit message" # Commit staged files 
git log -n 10  # View commits
git reset --soft HEAD~1 # Undo the commit
```
