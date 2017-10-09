Where: **ITER, Cadarache, France.** 

When: **5. October 2017** [EPICS Developers Meeting Fall 2017](https://sites.google.com/view/epics2017/home)

Who: areaDetector developers. See up to date list of participants [here](https://docs.google.com/spreadsheets/d/19ABFrTJv9rBt1E-jkR-ADo4ejv8hblTH8o6LHVkt37I/pubhtml?gid=553714983&single=true). 

## Agenda

Scheduling to follow the other EPICS meetings going on at the same time:

* 09:00 - 09:30        **Overview of recent developments  (Mark Rivers)**
* 09:30 - 09:50        **Reports from Diamond Ulrik Pedersen), NSLS-II (Kaz Gofron)**
* 09:50 - 10:30        **Reports from PSI (Xiaoqiang Wang, Juraj Krempasky), SLAC (Bruce Hill), Australian Synchrotron (William Rambold)**
* 10:30 - 11:00        Morning Break
* 11:00 - 11:20        **areaDetector Roadmap Overview (Mark Rivers)**
* 11:20 - 12:30        **areaDetector Roadmap Discussion**
* 12:30 - 13:30        Lunch Break
* 13:30 - 14:00        **Using EPICS V4 for Plugin Communication (Bruno Martins, remote from NSLS-II)**
* 14:00 - 15:00        **Discussion**
* 15:00 - 15:30        Afternoon Break
* 15:30 - 16:00        **Eiger, other new detectors and plugins**
* 16:00 - 17:00        **Discussion**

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


## Notes from the meeting

### Overview of recent developments  (Mark Rivers)

ImageJ viewer plugin to view pva stream from NDPluginPva. Further ImageJ plugin functionality to directly control a number of AD standard plugins from ImageJ.

**areaDetector v3:** 

 * multiple threads per plugin is now possible. 
 * Some changes to the plugin/driver API.
 * NDArrays can come out of order - option to sort the output by uniqueID. However, there is not guarantee of ordered output - a frame with a very long processing time can be output eventually out of order anyway. Ulrik: we may consider simply dropping a frame that has taken so long that the sorting queue has timed out.
 * Scatter + Gather plugins now available as an alternative mechanism for parallelising plugins.
 * TinyXML deprecated and removed from ADCore. XML2 is now built-in.
 * Blosc support for HDF5 is now on ADCore master and should be released with ADCore 3.2. ACTION: We need documentation to explain the requirement to install the hdf5 blosc filter for reading applications.
 * New NDDriverStdArrays driver - input driver to pull in data from CA Waveform records.
 * Lot's of plugin tweaks and updates...

### Reports from Diamond Ulrik Pedersen)

 * Mainly reporting on the Mapping Project.
 * New HDF5 features available in the NDFileHDF5 plugin.
 * DLS now have an Eiger and done a lot of testing of the ADEiger driver from Bruno during commissioning of this detector. Proposal to fully adopt the ADEiger in the areaDetector organization.

### NSLS-II (Kaz Gofron)

 * AVT GoldEye camlink - writing binary protocol through streamDevice, working on asynInterpose layer driver.
 * Python front-end (AD stream) to generate the IOC for specific cameras. Users specify what kind of stream they want and then an appropriate IOC is auto-generated.

### Reports from PSI (Xiaoqiang Wang, Juraj Krempasky)

 * slsDetector. C++ library.
 * X-ray Grating Interferometry (XGI).
 * areaDetector for XGI: online analysis. Shot-to-shot operation.
 * LTP: measuring mirrors up to 600mm. areaDetector plugin to live analysis.
 * Question about capturing accurate/synchronised timestamps from EVR hardware and attach it to NDArrays. A: there is a facility in asyn to get timestamps from any source other than the system time.


### Using EPICS V4 for Plugin Communication (Bruno Martins, remote from NSLS-II)

 * Using PVA on the same process we have zero-copy using the local provider. 
 * Bruno has implemented a proof-of-concept NTNDArray for ADSimDetector, ROI and stats plugins.
 * V4 makes heavy use of shared pointers. Inside NTArrays there are several layers of pointers which is complex.
 * Discussion on API changes: keep the old API around while implementing the new API (to access NTNDArrays) - it may be difficult to keep the old API around as it is very low-level with direct access to memory. A major version increment could introduce a breaking API and all drivers + plugins have to change to use this API.
 * shared pointers are difficult to understand and can cause some complex resource managment issues - i.e. small leaks.
 * EPICS7 is probably the right time to start moving towards using pva/ntndarrays. EPICS7 is very close to be released (few weeks away)
 * Right now the proof-of-concept is hardcoded to use a 'pva' provider - when using a 'local' provider in-process there is no additional copies done. We need an automatic 'meta' provider which will search for pva pvs first locally and then via pva. Is this not already present in V4?


