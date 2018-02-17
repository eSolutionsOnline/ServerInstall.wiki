To clone repository use the command `git clone git@github.com:eSolutionsOnline/ServerInstall.git`

If this is a development server you will need to add the RSA public key to your GitHub account but if this is a production server then you will need to add this as a deploy key.

If you want to clone the repository in to a different folder then add the folder name to the end of the command `git clone git@github.com:eSolutionsOnline/ServerInstall.git folderName`

Once you have cloned the repository and you are on a development server you will need to initialise git flow `git flow init`

If you get and error `git: 'flow' is not a git command. See 'git --help'.` then you may need to install git flow `sudo apt-get install git-flow`
