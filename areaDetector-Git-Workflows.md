Overview
========
For the development of AreaDetector we foresee 2 roles of developers, Maintainers and Contributors. Maintainers are the gatekeepers of the project and responsible for the well being of the code. They direct the project toward certain goals and take care that the code stays sound and maintainable. Maintainers are working on the code on a regular basis and are familiar with it. Contributors are occasional developers and user of the code which submit patches and/or small features to the code base.

Maintainers do have direct write access to the central Git repository on http://github.com/areadetector, Contributors do not.
Both follow a slightly different workflow for submitting their changes and contribution to the central AreaDetector git repository.

Git Workflows
=============

Maintainer - Feature Branch Workflow
-----------------------------------

The Feature Branch Workflow is described in detail at https://www.atlassian.com/git/workflows#!workflow-feature-branch. Basically this workflows foresees that for each feature to be implemented a new branch is created that will be merged to the master branch after implementation and testing.

It is encourage to use pull requests (to another Maintainer) to discuss changes before they are merged to the master branch. However, this is not mandatory but regarded as best practice to keep up code quality of the project.

**Prerequisites**: All maintainers have to be configured in https://github.com/areadetector/teams as member of the Developer team. The Developer team has to have at least Push,Pull rights to all the AreaDetector git repositories.

**Example**

Clone the repository you want to work with: `git clone https://github.com/areadetector/<repository>.git`

Create new feature branch: `git checkout -b myfeaturebranch`
(this will create a new branch and immediately switch to it)

Implement the feature on the branch
```
...
<do something>
...
git commit -a -m "Your comment"
```

Push the branch to the central repository: `git push origin myfeaturebranch`

**Option 1 - Immediate Merge**

After testing merge branch to master:
```
git checkout master
git merge myfeaturebranch
```
Push merge to central repository: `git push origin master`

**Option 2 - Pull Request**

Push the branch to the central repository: `git push origin myfeaturebranch`

Switch to the https://github.com  webpage of the repository.
* Select the branches tab
* Click on compare and create new pull request
* The pull request should now be picked up, reviewed and merged by another Maintainer



Contributors - Forking Workflow
-------------------------------
The Forking Workflow is described in detail at https://www.atlassian.com/git/workflows#!workflow-forking . Whenever a contributor want to submit a feature/patch she has to fork the repository and push her changes there. Once the changes are pushed on her github fork, she has to  issue a pull request.

This request will be reviewed and merged by any of the Maintainers of the AreaDetector project.

Note: The forked repository will reside in the contributor's github.com "private" repository place, therefore the AreaDetector place will not be cluttered.

**Prerequisites**:
Contributors have Pull rights to the AreaDetector git repositories. This is standard setting for public repositories in github.com, therefore no contributor has to be configured in the project.

**Example**

On http://github.com/areaDetector go to the repository you want to contribute to. Click on the upper left fork button of the repository.

After forking the repository (to your private space), clone the forked repository commit your changes and push the changes to the forked repository.

```
git clone https://github.com/<yourUserName>/areaDetector.git
...
<do something>
...
git commit -a -m "Your comment"
git push origin master
```

After pushing your changes to the forked (central) repository create a pull request. Therefore go the github.com page of your forked repository, click on Pull-Requests on the left hand side and click on the green "New pull" request button.

Select the relevant commits for the pull request, add a comment and and create the request by clicking the green Send pull request button.


The pull request can now be reviewed, handled and merged by one of the Maintainers of the areaDetector project.

You will receive a confirmation once the pull request is merged.

Contributors - Forking Workflow with feature branches
-------------------------------
If you have multiple patches to submit, you may find it works better to organize each
feature or patch on it's own feature branch and submit them as independent pull requests.
That way each one can be accepted or rejected on it's own merits whether or not the
other pull requests are also accepted.

**Example of a forking workflow w/ feature branch using a patch file**

1. Make sure your master branch is uptodate  
    _git pull origin master_
2. Switch workspace to master prior to creating each new feature staging branch!  
    _git checkout master_
3. Create feature staging branch  
    _git checkout -b feature-name_
4. Apply patch (or make changes to files directly)  
    _patch --strip 0 -i path_to_patch_file_
5. Use git diff and git status to make sure all is well  
    Be sure to expand all tabs in any changed lines
6. Commit changes to local git repo  
    _git commit -a -m "What this patch does"_
7. Push back to origin on github  
    _git push -u origin feature-name_
8. Go to github and submit pull request(s) to developer's fork

This has the advantage of keeping each proposed change on it's own branch
where it can be tweaked or discarded as needed w/o impacting the master branch.

Notes
=====
This document based on Simons original: [AreaDetector Git Workflows](https://docs.google.com/document/d/14b3ydAUG41N0rOVp7oQU3Fb-ACf0f8pqIa53ZWEtUaw/edit?usp=sharing) 

