Agenda
------

**Previous actions**

* Nick and Ulrik to merge all DLS changes together and issue a pull request.
* New feature: reset parameter for plugins (Matt)
* [Updates on tasks from workshop](https://github.com/areaDetector/areaDetector/wiki/October-2014-Workshop-Summary#tasks)

**Discussion**
* [Pull request for NDPluginCircularBuff](https://github.com/areaDetector/ADCore/pull/45)
* Status of work on next areaDetector/ADCore (2.2) release
* AOB
* Next meeting


Minutes
-------


**Previous actions**

* Nick and Ulrik to merge all DLS changes together and issue a pull request.
 * **ACTION:** Ulrik to do the merge from Nicks github fork (1-2 days work). 
 * There are 2 features: ability to create directories and the ability to rename a file on closing the file. 
 * We want this in release 2.2.
* New feature: reset parameter for plugins (Matt)
 * Matt has implemented a reset for the new ROI plugin.
 * Mark has suggested to add a reset feature in a database. Matt has not yet had time to try this out. The idea is to add a few seq records in the base class template which can do the basic reset of counters etc. 
 * Nick asks if this will address his Xspress3 problem… After a discussion, we think the answer is “no” - the Xspress3 problem is different as it refers to “resetting” NDArrays to “zero”.
 * It is not possible to define a reset-behaviour that works for every kind of plugin - or even different use-cases of a single plugin. A database with some seq records may cover the basic use-cases.
 * We may be discussing different forms of resets: parameter resets and NDArray resets… This just illustrate how difficult it is to settle on a reset behaviour...
* [Updates on tasks from workshop](https://github.com/areaDetector/areaDetector/wiki/October-2014-Workshop-Summary#tasks)
 * Matt reports done on: (ADCore release 2.2) will use info fields in AD templates.
 * **(Jon Thompson)** to demo how mix-in class can be designed into class hierarchy. Jon reported back on the areaDetector mailing list that he has prototyped this mix-in class - and the code is on his github fork. The details are on his message to the mailing list from 14-Nov-2014: http://sourceforge.net/p/epics-pvdata/mailman/message/33039530/

**Discussion**

* [Pull request for NDPluginCircularBuff](https://github.com/areaDetector/ADCore/pull/45)
 * Builds and runs for Ulrik. We can probably do that merge. Mark will look it over too.
 * **ACTION:** Edmund to update the Pull Request with suitable HTML documentation for the functionality of the new plugin. No need to create a new Pull Request: simply commit and push to the same branch again - the Pull Request updates automatically.
* Status of work on next areaDetector/ADCore (2.2) release
 * Timescale: we expect to have a release 2.2 ready “sometime” in January.
 * **ACTION:** Everyone to look through the task list from the Workshop and report back on any actions they have done (or want done urgently!).
 * **ACTION:** Ulrik to summarise the reports in the minutes of this meeting (at the time of posting these minutes, no reports received)
* AOB
 * Nick request the use of Marks slides at an internal meeting at Diamond. Mark agrees.
 * Discussion about areaDetector and use of V4. Matt reports that he has done some work with using V4 transport mechanism with areaDetector.
 * **ACTION:** Matt to send some information (link, talk, docs?) about this work. **DONE!** Here is a link to a presentation by Kay Kasemir: http://irfu.cea.fr/Meetings/epics/presentations/Tuesday/SNS_V4_Neutrons.pdf
* Next meeting
 * **ACTION:** Ulrik to schedule meeting at end of January after the V4 meeting.
