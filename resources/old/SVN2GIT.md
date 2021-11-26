
= SVN repository migration to Git =

This section exists in case there's a need to convert any other project from '''''Subversion''''' to '''''Git''''', including ''tags'', the same way that has been done for the ''DRM4G'' and ''WRF4G''. There may be better ways of doing it, but this is the only one that we've tested.

The program used is called [https://github.com/nirvdrum/svn2git#installation svn2git]. Follow the link to see how to install it.

Once installed, you can try to use the options they have listed in [https://github.com/nirvdrum/svn2git#usage usage].

* First create a new folder where you want to have your local repository and change into it

{{{#!sh
mkdir <local_repository_folder>
cd <local_repository_folder>
}}}

* This next command will then '''__convert the whole remote svn repository__''' into a local git repository.
 * You'll need the `--username` option since our repository is protected by password.
 * This process will take a long time.

{{{#!sh
svn2git https://meteo.unican.es/svn/repos/WRF4G/ --username <user_name>
}}}

* When it's done, get into the branch you want to start a project from and rename it as the ''__master__''
 * You might have to clean up a bit the root folder, since there might be some folders that shouldn't be there. But they should be empty and should be fine to just delete them.

{{{#!sh
git checkout <project_branch>
rm -rf WRF* #if you need to clean up
#if they were empty you won't need to make a commit
}}}
{{{#!sh
#rename the project branch
git branch -m master old-master
git branch -m <project_branch> master
}}}

* Then push it to our remote repository in '''''!GitHub'''''

{{{#!sh
git remote add origin https://github.com/SantanderMetGroup/<project_name>.git
git push -u origin master
}}}

* After delete the tags that don't have anything to do with the project and push them onto the remote repository

{{{#!sh
git tag
git tag -d <tag-names>
git push origin --tags
}}}

* Finally, depending on whether you'll need the rest of them or not, delete the remaining branches.

{{{#!sh
git branch
git branch -D <every_branch>
}}}
