Agenda
------

**Previous actions**
* Actions from previous video conference meetings related to preparation of ADCore release 2-2 which has now been done.
* Recall the roadmap from the [October 2014 Workshop Summary](https://github.com/areaDetector/areaDetector/wiki/October-2014-Workshop-Summary) - any updates on this?
 * DLS have published the PCO camera driver on github https://github.com/dls-controls/ADpco . After posting, We realized that the repo has PCO DLLs and header files which are probably under some copyright. 
 * **ACTION:** DLS to get permission to re-publish PCO DLLs or remove them from repo.

**Minutes**
* Unit test framework in the works... (Ulrik)
 * Currently in development with contributions from Edmund Warrick and Alan Greer. The codebase is currently somewhat unstable and experimental, so for the time being it lives on Ulrik's fork: https://github.com/ulrikpedersen/ADCore/tree/unittest-framework
 * This include a "Travis" continuous-integration configuration. [Travis](travis-ci.org) is a 3rd party service which monitor github repositories for Push and Pull Request events - and then clones and builds the code on event. It is more tightly integrated with github than Jenkins - for example it posts the build status straight into the Pull Request comments section. Example output from Ulrik's fork: https://travis-ci.org/ulrikpedersen/ADCore/builds/58604225
 * **ACTION:** Ulrik to merge unittest framework into ADCore on the "unittest-framework" branch.
* Two EPICS V4 plugins now exist and we need to decide how best to avoid duplicating efforts.
 * Please refer to [Considerations for adopting an EPICS V4 plugin](https://github.com/areaDetector/areaDetector/wiki/Considerations-for-adopting-an-EPICS-V4-plugin) for requirements for adopting such a plugin in areaDetector
 * The two plugins are now fairly similar (reviewed by at least Ulrik and David). Bruno has added an ADDriver “receiver” as well now.
 * Regardless of what solution we pick for continuing development, we would like all contributers to continue work on this. Bruno indicated that he is happy to support the future development of V4 in areaDetector.
 * One point where the two proposed solutions differ is in how they integrate with the areaDetector framework (in ADCore or in separate repo). Discussion on whether to pull V4 plugins into ADCore (we recently split areaDetector into smaller chunks) or keep in a separate repo.
 * Ideally we would like to have one unified solution proposed from the V4 working group. However, as these two solutions both originate from members of the V4 group, the areaDetector working group is having to decide which one to go with. Unfortunately Mark Rivers (co-chair with Ulrik) had network trouble and could not participate in the google hangout meeting. **ACTION**: Ulrik and Mark to discuss this further and announce a decision ASAP. There is some pressure to do this quickly, but please be patient - and thanks for co-operation with answering queries and doing requested tweaks/fixes.
 * Matt Pearson mention that he has developed a V4 "reciever" (i.e. an areaDetector driver) - but it bears little resemblance to the plugin under discussion and is bespoke for neutron experimental data.
* Possible change to NDArray.  Remove the NDAttributeList, pass a container with both an NDArray and an NDAttributeList.  See new [ADCore issue #95](https://github.com/areaDetector/ADCore/issues/95).
 * This looks like the requirement to implement some form of zero-copy semantics - or copy on write… Mark has not been able to connect to the hangout session, so cannot explain further now.




