# Rewrite History

## Resources

[Rewriting History](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)

## Usage

### Changing Email Addresses Globally

```sh
git filter-branch --commit-filter '
        if [ "$GIT_AUTHOR_EMAIL" = "roger.xu@wrong.com" ] && [ "$GIT_AUTHOR_EMAIL" = "$GIT_COMMITTER_EMAIL" ];
        then
                GIT_AUTHOR_NAME="Roger Xu";
                GIT_AUTHOR_EMAIL="roger.xu@good.com";
                GIT_COMMITTER_NAME="Roger Xu";
                GIT_COMMITTER_EMAIL="roger.xu@good.com";
                git commit-tree "$@";
        else
                git commit-tree "$@";
        fi' HEAD
```