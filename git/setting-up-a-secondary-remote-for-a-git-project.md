## Setting up a Secondary Remote for a Git Project

Assumptions:

- You have a repo and want to connect to a secondary repo
- The secondary repository is created and fully set up
- To avoid confusion the names of the branches between repos will be always different

### Add a secondary repository (as a remote) to this project:

```bash
$ git remote add secondary ssh://project2@192.168.56.231/git/project2
```

### List the remotes:

```bash
$ git remote -v
origin  ssh://project1@192.168.56.230/git/project1 (fetch)
origin  ssh://project1@192.168.56.230/git/project1 (push)
secondary  ssh://project2@192.168.56.231/git/project2 (fetch)
secondary  ssh://project2@192.168.56.231/git/project2 (push)
```

### Get the secondary repository:

```
$ git fetch secondary
From ssh://192.168.56.231/git/project2
 * [new branch]      master     -> secondary/master
```

### Push the project to the secondary repository

```
$ git push secondary master
```
