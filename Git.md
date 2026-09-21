# Git

## Settings

~/.gitconfig

```
[user]
        useConfigOnly = true
```


#### Protect account leak

#### List settings

```
git config --global --unset-all user.email
git config --global --unset-all user.name
git config --global user.useConfigOnly true
git config --global --list --show-origin
```


https://apribase.net/2021/09/01/git-local-name/
