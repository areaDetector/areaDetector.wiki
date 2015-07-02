Agenda
------

**Previous actions**
* DLS to get permission to re-publish PCO DLLs or remove them from repo. **DONE:** Jon removed the DLLs.
* Ulrik to merge unittest framework into ADCore on the "unittest-framework" branch. **DONE**
* Ulrik and Mark to discuss V4 plugin further and announce a decision ASAP. **DONE:** We will continue with the NSLS-II solution from Bruno.


**NDAttribute reset on alloc** (DLS query)
* We need to reset or even delete all NDAttributes when alloc'ing a new (reused) NDArray from the array pool. The issue is that 'old' NDAttributes still hang on to the NDArray and get saved to file.
* Is this related to ADCore issue #95 ? https://github.com/areaDetector/ADCore/issues/95 


Minutes
-------
Participants:
* APS:
* ORNL:
* DLS:
* NSLS-II:

