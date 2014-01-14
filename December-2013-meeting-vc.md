Present: Mark, Marty, Dave, Jon, Simon, Ulrik


## Agenda
* Github repositories
 * Does everyone have access and basic skills to clone etc?
 * Use of https or ssh (public key can be loaded in your profile)
* Documentation. Where to put various documents and instructions. Currently we have the ability to put documents in a confusing number of places:
  * Each repository has a wiki. 
  * Each repository can have a “github.io pages” branch (gh-pages) with html. Top-level areaDetector module for example: http://areaDetector.github.io/areaDetector 
  * The areaDetector organisation (top-level) has a github.io pages with html (or MarkDown format): http://areaDetector.github.io
  * The APS areaDetector pages where Mark has always hosted areaDetector. Documents are in html in the repo documentation directory.
* We also have different categories of documentation:
  * User manual
  * Developers documentation (classes, functions etc)
  * Build instructions and external dependencies. Per module and top-level.
  * Collaboration organisation: meeting minutes, workflow, instructions, discussions.
* Git/Github workflow. Others have thought long and hard about this before us, for instance:
 *  www.atlassian.com/git/workflows
 * http://git-scm.com/book/en/Distributed-Git-Distributed-Workflows
* New areaDetector build system with top-level module and git submodules
* Next planned areaDetector release
* Next steps in areaDetector development
 * Reference the meeting in Brookhaven: https://github.com/areaDetector/areaDetector.github.io/wiki/December-2013-meeting 
* Next working group meeting
* AOB


## Minutes
A google document was used for agenda and notes: [Hangout notes: 18/12/2013 15:09](https://docs.google.com/document/d/1XyhjpLkpvx_59P73r-qRyFLb1i83kdcjfR_7z2E96Ug/edit?usp=sharing)

* Discussion of git workflow: branching and pull requests. Best Practices Git: Use merge instead of rebase.
* Simon to continue workflow documentation. Note that Simon created and shared the document: [AreaDetector Git Workflows](https://docs.google.com/document/d/14b3ydAUG41N0rOVp7oQU3Fb-ACf0f8pqIa53ZWEtUaw/edit?usp=sharing)
* Documentation discussion: 
 * Suggestion: per module, use the README or README.md in the root of each repository.
 * The areaDetector main (original) documentation is currently inside ADCore/documentation -  but should be moved to the top-level areaDetector/documentation instead. **Action:** Mark and Marty to investigate how and where to build documentation for publishing on the AD website.
 * Use the areaDetector top-level wiki for working group docments: minutes, workflow description etc. **Action:** Ulrik to remove the github.io pages as they will not be used (Simon:removed the one in areaDetector repo).
* Build system discussion: Tree structure of submodules up for discussion - in particular the iocs directory. We will continue this way, but probably need to make some tweaks to make it build properly.
* Mark may want to do a 1.10 release from the subversion repo. The first github release will be 2.0. Maybe by the end of January 2014.
* Next working group meeting: Plan for january: Marty prefers wednesdays. Mark suggests 15th or 29th.


