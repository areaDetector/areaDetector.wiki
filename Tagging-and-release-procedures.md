Releasing an individual module
------------------------------

A release of an individual module is done by creating a git tag. This can be done directly on github: https://help.github.com/articles/creating-releases (note that you can attach files to your release - for instance a prebuilt tar or zip file)

A release can also be done in your local clone with the git tag command (use "annotated" tags with the -a flag). First ensure everything is committed (and tested and working etc etc). So for example to make a release 2-0 of firewireDCAM:

```
cd firewireDCAM
git tag -a -m "Brief release description" 2-0
git push --tags
```

When the tag is pushed up to github it will create zip and tar files for download through the 'releases' menu. For example ADCore: https://github.com/areaDetector/ADCore/releases


Updating top-level areaDetector dependencies
--------------------------------------------

In order for the top-level areaDetector module to pick up the released version of a given driver (example: ADMyDriver), it must have the submodule revision pointer updated to point to the tagged revision:

```
cd areaDetector   # the top-level repo, presumably up to date with origin
cd ADMyDriver
git fetch
git checkout tags/2-0
cd ..
git commit -m "Updated to use ADMyDriver release 2-0" ADMyDriver
git push          # when you are certain all is good
```

Releasing top-level areaDetector through Github
-----------------------------------------------

A release of the top-level areaDetector module should only be done once all of the dependencies (submodules) have been released - and their revision pointers updated to point to tagged revisions (i.e. the above steps for each submodule).

As github does not produce tar or zip files with the submodules included, the best way to do a release is to use the github release system to create the release (tag) and then generate the source tar/zip file locally.

These instructions assume that all submodules in the top-level repo has been tagged with a release - and the submodules updated to point to the released version. This can be confirmed with the `git submodule status` command; where each submodule should be listed with a release tag in paranthesis. Ensure you commit and push that exact state upstream to github. 

Once that is all complete, go to the 'release' area of the repo: https://github.com/areaDetector/areaDetector/releases - and click the "Draft new release" button. Fill in the fields: tag version (for example 2-0), title and description (note the option to mark it as a pre-release). Github will create a tar/zip source file - but it will lack the submodule content.

Once the tag/release has been created on github, do the following to create a source distribution, ready for zipping or tarring:

```
cd /tmp

git clone --recursive --depth=1 git@github.com:areaDetector/areaDetector.git areaDetector-2-0
cd areaDetector-2-0/

git checkout tags/2-0

git submodule status    # Just a check that all submodules are pointing to tagged revisions

# Remove the git data for all submodules
git submodule foreach rm -rf .git*

# Remove git data for the top-level
rm -rf .git*

cd ..
tar -czf areaDetector-2-0.tar.gz areaDetector-2-0/
```

Note that the clone above will only download the latest revision (depth=1). This is assuming that the tag is the latest revision. If the tag is not the very latest revision, then extend depth= to include the tag revision.

When a zip and/or tar file has been created, it can be uploaded to the release page on github: go to the module "Releases" page and click the "Edit" button. Follow instructions to upload the binary file. Prebuilt binaries can also be updloaded here.


