### Fast commits

Push / Commit your code in one command.

#### From:
```bash
git add .
git commit -m "commit message"
git push 
```

#### To:
```bash
igit up "commit message" 
```

![up](https://github.com/kobibarhanin/igit/blob/master/examples/up_cmd.png)

#### Or:
You can also go through the whole interactive process:
![up](examples/full_push_cmd.png)

#### Notes:
- If you don't specify a commit message it will default to 'fast commit'.
- Same goes for ```igit save``` - without pushing to remote.


### Undo changes

Undo changes (unstaged) in a file or in all files.

```bash
# To undo changes in an unstaged changed file:
igit undo file_1.py 
# To pick a file just drop the file's name:
igit undo
# undo all changes
igit undo -all
```

![undo](https://github.com/kobibarhanin/igit/blob/master/examples/undo_cmd.png)

#### Notes:
- Same goes for ```igit unstage``` with respect to added files.


### Branch hopping

Move easily between local branches, enable hopping to move seamlessly even in case of unstaged changes.

```bash
# To change branches:
igit branch
# To change branches with unstaged changes:
igit branch --hopping_on 
# Create a new branch and change into it:
igit branch --create
```
![branch](https://github.com/kobibarhanin/igit/blob/master/examples/branch_cmd.png)

#### Notes:
- When in hopping mode all change are stored to the git stash. 
You can use ```git stash list``` to see stashed changes and ```git stash pop``` to retrieve stashed changes


### git ignore

Add files to ignore, create ignore files from templetes.

```bash
# To add files to .gitignore:
igit ignore
# To create a .gitignore:
igit ignore --create  
```
![ignore](https://github.com/kobibarhanin/igit/blob/master/examples/ignore_cmd.png)

#### Notes:
- In case your local .gitignore is not in sync with your remote .gitignore you can use: 
```bash
# Reset .gitignore:
igit ignore --reset 
```
And then push to remote - your current .gitignore will take effect. 

### diff

Select a file to view diff.

```bash
igit diff
```
![diff](https://github.com/kobibarhanin/igit/blob/master/examples/diff_cmd.png)
