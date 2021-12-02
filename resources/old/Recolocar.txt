## Testing the DRM4G

Once you've made the changes you wanted to, you'll want to install your version to be sure that your new feature is working properly.

Just in case you would like to try out different versions, we recommend you use a __virtual environment__ to test it.

 * [[http://pythoncentral.io/how-to-install-virtualenv-python/|Here]] you can find a tutorial on how to install a virtual environment, or you can look for one on your own.

Before you can install and try out your own version, you'll have to build your own package:
* Open a terminal in the folder where your repository is located.
* Run the command `python setup.py sdist`

This will create a a distribution package under a folder called '''dist'''.=== Installing your version in a virtual environment ===


Go to wherever you have your virtual environment, open a terminal and execute the following commands:

```shell
source bin/activate
export DRM4G_DIR = $PWD/conf 
pip install path/to/drm4g/package
``` 
 ^DRM4G_DIR is where the configuration files will be installed. More information [[wiki:DRM4G/Installation#OptionalEnvironmentVariables|here]].^

And that's it. Now you can use and test your own version of DRM4G.[[BR]]

'''''For other ways to install the DRM4G, you can check [[wiki:DRM4G/Installation|here]].'''''

[[br]]

=== How to debug code ===

You have at your disposal a number of ways to check what could have gone wrong when something breaks.

----
'''''Via the DRM4G CLI'''''
* All of the ''drm4g commands'' can be executed in debug mode by adding the option ```--dbg```.

----
'''''Via the logger'''''
* If there has been any error, chances are that you can find the cause by looking at DRM4G's log files, found in "__$DRM4G_DIR/.drm4g/var__"
 * The DRM4G is divided into different parts, and each one of them has its own logger.
 * By default, the logger level is set to ''INFO'' for all of them. To see all of the log messages that the DRM4G can record, you'll have to modify the file ```__$DRM4G_DIR/.drm4g/etc/logger.conf__``` and change the level of the logger to ```DEBUG``` for each part that you wish to check.

----
'''''Via the job's logs'''''
* In addition, all of the individual jobs submitted have their own log files. They can help you see in which phase did the program stop working.
 * They are grouped in folders by their job ID, every hundred jobs. They can be located in "__$DRM4G_DIR/.drm4g/var__".
  * The folders will look like this: ```__000-099__```, ```__100-199__```, ...
 * Another way to view them is to use the command `drm4g job log <job_id>`


= Contributing for developers =
The aim of this section will be to explain the process we follow to contribute to the development of the DRM4G.


Internally we synchronize private work with **!GitBucket**, which is what will be considered as the  ''private repository'' of the '''Santander Meteorology Group'''.
* You can find the project [https://meteo.unican.es/gitbucket/DRM4G/DRM4G here], but to be able to access it you must first get a [https://meteo.unican.es/gitbucket/register GitBucket account] and get access to the private repository.
* Have in mind that we try to adopt the !DevOps development methodology.


We use something similar to a [http://nvie.com/posts/a-successful-git-branching-model/ gitflow] workflow. Our '''main repository''' is hosted in '''!GitHub''', found [https://github.com/SantanderMetGroup/DRM4G here].

[[br]]
== Necessary steps ==

There are a lot of tutorials showing how to use git, including [[wiki:versionControl/git|our own]], but this is more straightforward explanation on how to get started.

In Linux operating systems:
* Open a terminal on the folder in which you wish your local copy of the repository to be stored (it's recommended to use an empty folder) and run the following commands:

```shell
git init  #to initialize an empty Git repository
git remote add origin https://github.com/SantanderMetGroup/DRM4G.git #to make your local repository point to the remote repository in GitHub
git fetch
git checkout master #to create a local repository of the master branch
git checkout devel #to create a local repository of the devel branch
``` 
 ^If you want to see the changes your doing, check the file ```__.git/config__``` under your repository directory.^

With this, you will now have DRM4G's source code at your disposal.

{{{#!comment
https://help.github.com/articles/fetching-a-remote/ - aquí se ve como se podría hacer sin sar la interfaz de github, con el comando "git clone" 
```


From here you should follow our [wiki:DRM4G/Development#OurGitworkflow gitflow] and create branches for every new feature you'd like to include to the DRM4G.
* To create a new branch and switch to it you can use the command `git checkout -b <branch_name>`.
* For a more in depth tutorial on how branching works, click [https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging here].


{{{#!comment
== Code conventions ==

 * For the indentations, we use blocks of '''four spaces'''.
 * The codification of the text is UTF-8
```

== Our Git workflow ==

In this section you'll find the guidelines of how we tackle the development process.

As mentioned above, our ''central repository'' will be a public one hosted by '''''!GitHub''''' to make the DRM4G accessible to anyone that might want to contribute to the project, but in addition we have a second private one hosted in '''''!GitBucket'''''.

To add the '''!GitBucket''' repository as a new remote:

```shell
git remote add gitbucket https://meteo.unican.es/gitbucket/git/DRM4G/DRM4G.git
```
 * If using this repository, you can follow the instructions just by swapping "''__origin__''" with "''__gitbucket__''" (or any other name you'd like to call this remote).

[[br]]

Both this repositories have at least two branches, the '''master''' and the '''devel''' branches.
* Commits in the '''master''' branch represent all the stable versions of the DRM4G. This means that merges to this branch are only done when ready to publish a release.

* The '''devel''' branch reflects the whole evolution of the project. It shows all of the new features and bug fixes that have been included. This is the main branch where all of the work will be done.

----
If during development, you find yourself working in a team and  wish to share your code, push your work to our ''central'' repository in ''!GitHub''.
```shell
git push -u origin <branch_name>
```
Something to remember then, is that when you've finished your work on the branch, you mustn't forget to eliminate it from the remote repository.
```shell
git branch -d <branch_name> #deletes the branch from your local repository
git push origin :<branch_name> #deletes the same branch from the remote repository
```

----
Another reminder, is that before ''pushing'' your work onto the remote repositories, you should always check that no changes have been made in them.
```shell
git remote -v update #updates your remote refs and shows the state of the branches
git status -uno #informs you whether your current branch is ahead, behind or has diverged from the remote
```

In the case that changes exist in the remote repository, you should perform a ''pull'', resolve any possible conflicts, and then make the ''push''.
```shell
git pull origin <branch_name>
#do necessary operations
git push origin <branch_name>
```

{{{#!comment
Another way to avoid conflicts when making a push in Git: 
Taken from http://stackoverflow.com/questions/18529206/when-do-i-need-to-do-git-pull-before-or-after-git-add-git-commit
```shell
git stash #stash your local changes
git pull #update the branch to the latest code
git stash apply #Merge your local changes into the latest code
#Add, commit and push your changes code
git add
git commit
git push 
```
```

## Our Git workflow

In this section you'll find the guidelines of how we tackle the development process. The ```devel``` branch reflects the whole evolution of the project. It shows all of the new features and bug fixes that have been included. This is the main branch where all of the work will be done.

If during development, you find yourself working in a team and wish to share your code, push your work to our central repository in GitHub.

```shell
git push -u origin <branch_name>
```

Something to remember then, is that when you've finished your work on the branch, you mustn't forget to eliminate it from the remote repository.

```shell
git branch -d <branch_name> #deletes the branch from your local repository
git push origin :<branch_name> #deletes the same branch from the remote repository
```

Another reminder, is that before ''pushing'' your work onto the remote repositories, you should always check that no changes have been made in them.

```shell
git remote -v update #updates your remote refs and shows the state of the branches
git status -uno #informs you whether your current branch is ahead, behind or has diverged from the remote
```

In the case that changes exist in the remote repository, you should perform a ```pull```, resolve any possible conflicts, and then make the ```push```.

```shell
git pull origin <branch_name>
#do necessary operations
git push origin <branch_name>




[[br]]