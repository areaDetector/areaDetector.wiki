Agenda
------

**Previous actions**
* Ulrik to do the merge from Nicks github fork. There are 2 features: ability to create directories and the ability to rename a file on closing the file.
* Edmund to update the [Pull request for NDPluginCircularBuff](https://github.com/areaDetector/ADCore/pull/45) with suitable HTML documentation for the functionality of the new plugin.
* Everyone to look through the task list from the Workshop and report back on any actions they have done (or want done urgently!).

**Discussion**
* New parameter bitsPerPixel and setting TSE fields in [Pull Request #53](https://github.com/areaDetector/ADCore/pull/53)
* Updating HDF5 libraries in ADBinaries from 1.8.7 to 1.8.14
 * [ADBinaries Pull Request #2](https://github.com/areaDetector/ADBinaries/pull/2)
 * Do we need to maintain the static build HDF5 libs? (See comments on the above PR#2)
* Status of work on next areaDetector/ADCore (2.2) release
* AOB
* Next meeting

**Minutes**
* Nicks changes merged in master.
 * Some work to be done to add the PVs to the medm screens. ACTION: Mark
* Edmund updated pull request #45 with html docs
 * Some work to be done to add this buffer plugin to the simdetector.
* Pull Request regarding bitsPerPixel and TSE fields.
 * Feedback and some discussion happened on the pull request. A summary is at the end. We are not waiting for this in the 2.2 release.
 * Action is with the Bruce to update the bitsPerPixel feature on the existing Pull Request - or issue another PR.

* HDF5 libs updated in ADBinaries: Mark to check out the Pull Request and evaluate. Arthur has a newer compiler to test with (MSVS2013)
* ADCore 2.2 release 
 * DLS tags in templates (still todo). Ulrik to discuss with Tom Cobb.
 * Missing a few release notes: circular buffer. ACTION: Mark
 * Dependency on releasing asyn 4-26. ACTION: Mark
 * Expect around 2 weeks before release (mid. Feb).
 * Andrew Johnson mentioned that plugins had optimizations switched off. ACTION: Mark to investigate this.
* AOB
 * A strange issue has been issued: https://github.com/areaDetector/ADAndor/issues/2 ACTION: Ulrik to forward this on to his colleagues who work with Andor on Linux.
 * Dave was at the V4 meeting where they discussed areaDetector, V4 and CSS. There is a new Widget for CSS which will display a V4 NTNDArray.

