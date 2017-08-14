Where: **ITER, Cadarache, France.** 

When: **5. October 2017** [EPICS Developers Meeting Fall 2017](https://sites.google.com/view/epics2017/home)

Who: areaDetector developers. See up to date list of participants [here](https://docs.google.com/spreadsheets/d/19ABFrTJv9rBt1E-jkR-ADo4ejv8hblTH8o6LHVkt37I/pubhtml?gid=553714983&single=true). 

## Agenda (WIP)

Scheduling to follow the other EPICS meetings going on at the same time:

* 09:00 - 10:30        **First session**
* 10:30 - 11:00        Morning Break
* 11:00 - 12:30        **Second session**
* 12:30 - 13:30        Lunch Break
* 13:30 - 15:00        **Third session**
* 15:00 - 15:30        Afternoon Break
* 15:30 - 17:00        **Fourth session**

## Topics (WIP: to be slotted into the sessions in the agenda)

### New detectors
 * Eiger
 * ??

### New plugins
 * ??

### areaDetector Roadmap

#### Release 4-0  

This release will change the NDPluginFile API.

 * Create unittest for NDPluginDriver enhancement (#169)
 * File writing modes: proposed changes for R3-0 (#73)
 * Move more functionality into the ADDriver base class enhancement (#251)
 * Implement NDPluginFile::readFile() for some file formats enhancement (#254)
 * Add flag to prevent overwriting files in NDPluginFile enhancement (#255)

#### Release 5-0  

This release may change the NDArray and NDArrayPool classes to use shared pointers. This could either be done by changing the pData and pAttributeList pointers in NDArray into std::tr1:shared_ptr or by replacing NDArray with V4 NTNDArray. The latter would make V4 a requirement for ADCore.

 * NDArrayPool refactor (#1)
 * Possible changes to NDArray and NDArrayPool enhancement (#95)

