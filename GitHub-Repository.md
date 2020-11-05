To clone repository use the command `git clone git@github.com:eSolutionsOnline/ServerInstall.git`

If this is a development server you will need to add the RSA public key to your GitHub account but if this is a production server then you will need to add this as a deploy key.

If you want to clone the repository in to a different folder then add the folder name to the end of the command `git clone git@github.com:eSolutionsOnline/ServerInstall.git folderName`

Once you have cloned the repository and you are on a development server you will need to initialise git flow `git flow init`

If you get and error `git: 'flow' is not a git command. See 'git --help'.` then you may need to install git flow `sudo apt-get install git-flow`

### Showing the git status in shell

First create the functions by creating the file `nano ~/.bash_git` paste in the following and save

```[Shell]
function parse_git_dirty {
	[[ $(git status 2> /dev/null | tail -n1) != "nothing to commit, working tree clean" ]] && echo "*"
}
nano ~/.bash_git
function parse_git_branch {
	git branch --no-color 2> /dev/null | sed -e '/^[^*]/d' -e "s/* \(.*\)/[\1$(parse_git_dirty)]/"
}

export PS1='\u@\h \[\033[1;33m\]\w\[\033[0m\]$(parse_git_branch)$ '
```

Then at the end of the file `nano ~/.bashrc` paste in the following and save

```[Shell]

if [ -f ~/.bash_git ]; then
	. ~/.bash_git
fi

```
