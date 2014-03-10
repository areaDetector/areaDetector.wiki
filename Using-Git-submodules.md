Git submodules are simply other repositories that appears as directories inside your source tree. Three submodules have been created in the 'submodules' branch, pointing to the ADCore, ADBinaries and ADProsilica repositories.

Inside the top-level repository a submodule is simply a link to a repository at a specific revision. The idea is that a specific top-level repo revision can depend on a specific revision of the submodule.

This page describe how the submodule can be used in the areaDetector top-level repository.

Creating the submodules
=======================

Creation of a submodule is very simple. The top-level repository simply need to be made aware of the submodule repository. The following commands added the ADCore repository as a submodule. This work was done on the submodules branch to avoid disturbing any work on the master branch:

```
up45@pc0009 ~/v/a/areaDetector (master)> git checkout submodules 
Switched to branch 'submodules'

up45@pc0009 ~/v/a/areaDetector (submodules)> git submodule add git@github.com:areaDetector/ADCore.git ADCore
Initialized empty Git repository in /home/up45/vendor/areaDetector_git/areaDetector/ADCore/.git/
remote: Counting objects: 14599, done.
remote: Compressing objects: 100% (3458/3458), done.
remote: Total 14599 (delta 10971), reused 14484 (delta 10859)
Receiving objects: 100% (14599/14599), 66.55 MiB | 172 KiB/s, done.
Resolving deltas: 100% (10971/10971), done.

up45@pc0009 ~/v/a/areaDetector (submodules)> git status
# On branch submodules
# Changes to be committed:
#   (use "git reset HEAD <file>..." to unstage)
#
#	new file:   .gitmodules
#	new file:   ADCore

up45@pc0009 ~/v/a/areaDetector (submodules)> cat .gitmodules 
[submodule "ADCore"]
	path = ADCore
	url = git@github.com:areaDetector/ADCore.git

up45@pc0009 ~/v/a/areaDetector (submodules)> ls
ADCore/  configure/  Makefile  README.md
up45@pc0009 ~/v/a/areaDetector (submodules)> ls ADCore/
ADApp/  configure/  documentation/  iocBoot/  iocs/  Makefile  Viewers/

#### Adding ADProsilica and ADBinaries as submodules here... ####

#### List the submodules status, i.e. the revision they are currently pointing to ####
up45@pc0009 ~/v/a/areaDetector (submodules)> git submodule status
-53af7cf6303511e25433ab77724a04ec12037ec3 ADBinaries
-a67cffe7332031c96c28ad675852e60c43951ce5 ADCore
-675a44748b5094b13223564764f2e9524fa37c22 ADProsilica

#### Push the submodule branch up to the github origin ####
up45@pc0009 ~/v/a/areaDetector (submodules)> git remote
origin

up45@pc0009 ~/v/a/areaDetector (submodules)> git branch
  master
* submodules

up45@pc0009 ~/v/a/areaDetector (submodules)> git push origin submodules:submodules
Counting objects: 10, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (6/6), done.
Writing objects: 100% (7/7), 1.29 KiB, done.
Total 7 (delta 0), reused 0 (delta 0)
To git@github.com:areaDetector/areaDetector.git
 * [new branch]      submodules -> submodules

```

Cloning top-level repo with all dependencies
============================================

Now that the submodules have been added - and pushed up to the github origin - it is easy to clone the the repository and get all of the dependencies at exactly the revision they have been defined at in the top-level repository, regardless of whether the submodules own master branch has moved on.

```
[up45@pc0009 ad]$ git clone --recursive git@github.com:areaDetector/areaDetector.git -b submodules
Initialized empty Git repository in /home/up45/vendor/areaDetector_git/ad/areaDetector/.git/
remote: Counting objects: 38, done.
remote: Compressing objects: 100% (27/27), done.
remote: Total 38 (delta 8), reused 26 (delta 2)
Receiving objects: 100% (38/38), 5.83 KiB, done.
Resolving deltas: 100% (8/8), done.
Submodule 'ADBinaries' (git@github.com:areaDetector/ADBinaries.git) registered for path 'ADBinaries'
Submodule 'ADCore' (git@github.com:areaDetector/ADCore.git) registered for path 'ADCore'
Submodule 'ADProsilica' (git@github.com:areaDetector/ADProsilica.git) registered for path 'ADProsilica'
Initialized empty Git repository in /home/up45/vendor/areaDetector_git/ad/areaDetector/ADBinaries/.git/
remote: Counting objects: 1057, done.
remote: Compressing objects: 100% (584/584), done.
remote: Total 1057 (delta 455), reused 1046 (delta 444)
Receiving objects: 100% (1057/1057), 80.01 MiB | 211 KiB/s, done.
Resolving deltas: 100% (455/455), done.
Submodule path 'ADBinaries': checked out '53af7cf6303511e25433ab77724a04ec12037ec3'
Initialized empty Git repository in /home/up45/vendor/areaDetector_git/ad/areaDetector/ADCore/.git/
remote: Counting objects: 14638, done.
remote: Compressing objects: 100% (3483/3483), done.
remote: Total 14638 (delta 10994), reused 14512 (delta 10871)
Receiving objects: 100% (14638/14638), 66.55 MiB | 320 KiB/s, done.
Resolving deltas: 100% (10994/10994), done.
Submodule path 'ADCore': checked out 'a67cffe7332031c96c28ad675852e60c43951ce5'
Initialized empty Git repository in /home/up45/vendor/areaDetector_git/ad/areaDetector/ADProsilica/.git/
remote: Counting objects: 8584, done.
remote: Compressing objects: 100% (2442/2442), done.
remote: Total 8584 (delta 5926), reused 8558 (delta 5900)
Receiving objects: 100% (8584/8584), 24.65 MiB | 210 KiB/s, done.
Resolving deltas: 100% (5926/5926), done.
Submodule path 'ADProsilica': checked out '675a44748b5094b13223564764f2e9524fa37c22'

[up45@pc0009 areaDetector]$ git submodule
 53af7cf6303511e25433ab77724a04ec12037ec3 ADBinaries (53af7cf)
 a67cffe7332031c96c28ad675852e60c43951ce5 ADCore (a67cffe)
 675a44748b5094b13223564764f2e9524fa37c22 ADProsilica (675a447)

[up45@pc0009 areaDetector]$ cd ADCore/
[up45@pc0009 ADCore]$ git status
# Not currently on any branch.
nothing to commit (working directory clean)
[up45@pc0009 ADCore]$ ls
ADApp  configure  documentation  iocBoot  iocs  Makefile  Viewers
[up45@pc0009 ADCore]$ cd ..
[up45@pc0009 areaDetector]$ cat .gitmodules 
[submodule "ADCore"]
	path = ADCore
	url = git@github.com:areaDetector/ADCore.git
[submodule "ADBinaries"]
	path = ADBinaries
	url = git@github.com:areaDetector/ADBinaries.git
[submodule "ADProsilica"]
	path = ADProsilica
	url = git@github.com:areaDetector/ADProsilica.git

```


Updating the top-level repo dependencies to HEAD
================================================

When developing new features, bugfixes, etc inside the submodules it is important to push the commits up to the github origin *before* updating the submodules revision pointers in the top-level repository. If you update the top-level dependencies to a revision which only exists locally on your system - and then push this to github, then it will not be possible for others to clone the repository as it will reference a submodule dependency which only exists on your disk!

If you want to do development on a submodule, it is possible to do so inside the clone of the top-level repository. Just remember that the submodule is a separate repository and all git commands has to be issued inside the submodule directory.

To begin working it is a good idea to either checkout a branch or start a new one in the particular submodule:

```
[up45@pc0009 areaDetector]$ git submodule
 53af7cf6303511e25433ab77724a04ec12037ec3 ADBinaries (53af7cf)
 a67cffe7332031c96c28ad675852e60c43951ce5 ADCore (a67cffe)
 675a44748b5094b13223564764f2e9524fa37c22 ADProsilica (675a447)
[up45@pc0009 areaDetector]$ cd ADCore/
[up45@pc0009 ADCore]$ git status
# Not currently on any branch.
nothing to commit (working directory clean)
[up45@pc0009 ADCore]$ git checkout master
Previous HEAD position was a67cffe... Define new top-level AREA_DETECTOR directory and use its configure directory to get CONFIG_SITE files
Switched to branch 'master'
[up45@pc0009 ADCore]$ git status
# On branch master
nothing to commit (working directory clean)

# Do some work...
[up45@pc0009 ADCore]$ vim configure/RELEASE 
[up45@pc0009 ADCore]$ git status
# On branch master
# Changed but not updated:
#   (use "git add <file>..." to update what will be committed)
#   (use "git checkout -- <file>..." to discard changes in working directory)
#
#	modified:   configure/RELEASE
#
no changes added to commit (use "git add" and/or "git commit -a")
 
[up45@pc0009 ADCore]$ git commit -m "modified ADCore RELEASE file to pick up DLS environment" configure/RELEASE 
[master 8f7a50c] modified ADCore RELEASE file to pick up DLS environment
 1 files changed, 6 insertions(+), 8 deletions(-)
```

At this point you can rebuild your top-level module which should drill down and rebuild each dependency submodule. Debug, modify, debug, modify and eventually commit the changes in each submodule. When it is time to push the changes upstream, follow this practice:
* First commit and push up each of the submodules changes to the origin/github.
* Then in the top-level directory, commit the changes (i.e. submodule revisions have moved on)
* Finally push the top-level commits up to the origin/github as the very last step.

For example:

```
[up45@pc0009 ADCore]$ cd ..
[up45@pc0009 areaDetector]$ git submodule
 53af7cf6303511e25433ab77724a04ec12037ec3 ADBinaries (53af7cf)
+8f7a50c4203bc536edd3ad45dc715936b290315e ADCore (heads/master)
 675a44748b5094b13223564764f2e9524fa37c22 ADProsilica (675a447)

[up45@pc0009 areaDetector]$ git status
# On branch submodules
# Changed but not updated:
#   (use "git add <file>..." to update what will be committed)
#   (use "git checkout -- <file>..." to discard changes in working directory)
#
#	modified:   ADCore (new commits)
#
no changes added to commit (use "git add" and/or "git commit -a")
[up45@pc0009 areaDetector]$ cd ADCore/
[up45@pc0009 ADCore]$ git status
# On branch master
# Your branch is ahead of 'origin/master' by 1 commit.
#
nothing to commit (working directory clean)
[up45@pc0009 ADCore]$ git push origin 

### Now back to the top-level for commits and finally push
[up45@pc0009 ADCore]$ cd ..
[up45@pc0009 areaDetector]$ git add ADCore
[up45@pc0009 areaDetector]$ git status
g# On branch submodules
# Changes to be committed:
#   (use "git reset HEAD <file>..." to unstage)
#
#	modified:   ADCore
#
[up45@pc0009 areaDetector]$ git commit -m "updated ADCore"
[submodules 540ab71] updated ADCore
 1 files changed, 1 insertions(+), 1 deletions(-)
[up45@pc0009 areaDetector]$ git submodule
 53af7cf6303511e25433ab77724a04ec12037ec3 ADBinaries (53af7cf)
 8f7a50c4203bc536edd3ad45dc715936b290315e ADCore (heads/master)
 675a44748b5094b13223564764f2e9524fa37c22 ADProsilica (675a447)
[up45@pc0009 areaDetector]$ git push origin submodules
```

Pointing to released dependencies
=================================

The typical way of doing releases in git/github is to create a *tag* on a given revision - typically on the master branch (detailed work-flow is yet to be defined and agreed). If the submodules have all been individually released/tagged then it is simple to point the top-level repository to the tagged revisions.

Say for instance that ADCore is tagged as v1.1, ADBinaries v2.2, ADProsilica v3.3; you can then update the top-level module (areaDetector) to point to the revisions with these version tags:

```
cd areaDetector
cd ADCore
git checkout v1.1
cd ..
git add ADCore
cd ADBinaries
git checkout v2.2
cd ..
git add ADBinaries
cd ADProsilica
git checkout v3.3
cd ..
git add ADProsilica
git commit -m "Updated submodule dependencies to released versions v1.1, v2.2, v3.3"
git push origin
```

If another developer then want to use the tagged versions of dependencies in his local clone, he just needs to do:
```
git pull origin
git submodule update
```

References
==========

The following links are useful reading for understanding git submodules:
* [git-submodule manual](http://git-scm.com/docs/git-submodule)
* [kernel.org Git submodule tutorial](https://git.wiki.kernel.org/index.php/GitSubmoduleTutorial)

