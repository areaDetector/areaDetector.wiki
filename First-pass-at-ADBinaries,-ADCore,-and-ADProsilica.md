I've made some progress in areaDetector on github.

- Created a new repository, areaDetector/areaDetector.  This is the top-level repository which will eventually have sub-repositories.  For now it contains a Makefile and configure directory.  If you clone this directory and then put the ADBinaries, ADCore, and ADProsilica directories under it.  It has a .gitignore file to ignore those other directories

- Re-organized the ADCore directory as we discussed at the meeting.  It builds on 32-bit and 64-bit Linux, and on vxWorks.  ADCore no longer has any binary files in it, I deleted the tiffBin directory which was actually no longer being used even on R1-9-1.

- Modified the ADBinaries directory so it now only contains binaries and header files for WIN32 and cygwin32.  I have not tested this on those platforms yet.  I will test it tomorrow.

- Modified the ADProsilica directory as we discussed at the meeting.  It does still contain the PvAPI binary and header files for Linux, Windows and Darwin. We want Linux users to be able to run this out of the box, since there are no driver files that would otherwise need to be installed.

All of these changes have been pushed back to github.

Please look at the way I have organized these repositories and get me feedback ASAP.  Once we agree that ADProsilica is organized the way we want detectors to be organized I will work on converting the other detectors.
