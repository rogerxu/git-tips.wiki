## Single Command

```sh
$ git config --global alias.logg 'log --oneline --decorate --graph --all'
```

Run this command

```sh
$ git logg
```

## Multiple Commands

We need to fetch the changes from remote repository and remove deleted remote branches in local repository.

Add a Git alias named `cleanup` in the global configuration file `<USER_HOME>/.gitconfig`.

```
[alias]
	cleanup = !git fetch origin && git remote prune origin
```

Run this command

```sh
$ git cleanup
```
