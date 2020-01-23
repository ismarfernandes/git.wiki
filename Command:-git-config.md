# Configure the options of git environment

Almost time people forget to set the options of Git environment, like the user e-mail and user name.

Git has 4 specific levels to configuring the options separately, the most used levels are:
- **System**: Used to configure options at level of Operational System.
- **Global**: Used to configure options at level of Git user configurations.
- **Local**: Used to configure options at level of Git repository.

At Global level we can set the user name and user e-mail, or some alias, the default editor, some tool to compare commits and etc.

To set the options we have two ways:
Opening a editor:
 ```bash
git config --global --edit
```

Or set specific option
```bash
git config --global user.name "Ismar Fernandes"
```


Below some example of Global options:
```bash
[user]
	name = Ismar Rafael Fernandes
	email = ismarfernandes@outlook.com
[core]
	editor = code
[alias]
	list = !git status -s
	save = !git commit -m
	revert = !git reset HEAD
	copy = !git fetch && git pull && git checkout -b
	amend = !git commit --amend --no-edit
	history = !git log --color --graph --pretty=format:'[%C(yellow)%h%Creset - %C(green)%an%Creset - %C(bold cyan)%cr%Creset] : %C(blue)%s' --abbrev-commit
[push]
	followTags = true
```
