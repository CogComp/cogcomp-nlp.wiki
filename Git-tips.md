# Revert a mistake
If you want to remove a [mistake from history](http://stackoverflow.com/questions/6459080/how-can-i-undo-a-git-commit-locally-and-on-a-remote-after-git-push) (something already committed and *pushed*): 

```
git reset --hard <the-sha-you-want-to-return-to>
git push -f <remote> <branch>
```

# Branching 

## Checkout a branch 

```
git checkout -b <name_you_want_to_call_it_locally> <remote_name_you're_reading_from>/<name_of_remote_branch>
```

## Renaming a branch 
If you want to rename a branch while pointed to any branch, simply do :

```
git branch -m <oldname> <newname>
```
If you want to rename the current branch, you can simply do:

```
git branch -m <newname>
```

## Removing a branch 
```
git branch -d <name-of-branch-to-be-removed>
```
And for deleting the remote branch:

```
git push <namre-of-remote> --delete <name-of-branch-to-be-removed>
```

## Delete a branch 

To remove a local branch from your machine:
```
git branch -d <the_local_branch>
```
To remove a remote branch from the server:
```
git push origin :<the_remote_branch>
```

## Get the total size of the repo

```
git count-objects -vH
```
As of Nov 20, 2016: 
```
count: 494
size: 2.01 MiB
in-pack: 22842
packs: 10
size-pack: 28.47 MiB
prune-packable: 50
garbage: 0
size-garbage: 0 bytes
```