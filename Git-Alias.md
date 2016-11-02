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

## Alias

Graphic log

```sh
alias.logg=log --oneline --decorate --graph --all
```

Checkout

```sh
alias.co=checkout
```

Cleanup

```sh
alias.cleanup=fetch --prune origin
```

ls

```sh
alias.ls=log --pretty=format:"%C(yellow)%h %Cgreen%ai%Cred%d %Creset%s %Cblue[%cn]" --decorate
```

ll

```sh
alias.ll=log --pretty=format:"%C(yellow)%h %Cgreen%ai%Cred%d %Creset%s %Cblue[%cn]" --decorate --numstat
```

Find file

```sh
alias.f=!git ls-files | grep -i
```

Search in files

```sh
alias.gr=grep -Ii
```
