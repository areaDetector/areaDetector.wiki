Where: **APS, US**

When: **12. June 2018** Satellite meeting at the [EPICS Collaboration Meeting](https://epics.anl.gov/meetings/2018-06/satellites.html)

Who: [areaDetector developers & users](https://epics.anl.gov/meetings/2018-06/workshops.html)

## Agenda

Scheduling to follow the other EPICS meetings going on at the same time:

* 9:00-9:40    Overview of recent developments (Mark Rivers)
* 9:40-10:00   [State and status of areaDetector at Diamond](https://drive.google.com/file/d/1VdsCss59bPKORJXWomz0Lj-u79ekBhJc/view?usp=sharing) (Ulrik Pedersen)
* 10:00-10:25  [Odin Detector DAQ framework and areaDetector integration](https://drive.google.com/file/d/1ifP7-2dgtguyZdaaqn82l_FAVFpRktJR/view?usp=sharing) (Ulrik Pedersen)
* 10:25-10:45  Coffee
* 10:45-11:00  Using Area Detector As A General Purpose Processing Framework (Siniša Veseli)
* 11:00-11:15  areaDetector Roadmap (Mark Rivers, discussion)
* 11:15-12:30  Other status reports, discussion

Additional presentations:

* Kaz Gofron (NSLS-II): deploying CSS screens matrix problem: multiple
beamlines, multiple detectors, multiple areaDetector versions.
* Oksana Ivashkevych (NSLS-II): debian packaging of areaDetector


### Presentations

#### Area Detector recent changes overview (Mark Rivers)

New EPICS NTNDArray Viewer plugin for ImageJ. The pva plugin offers a 5-10x
performance enhancement over the old ND std array plugin.
Viewers are now in a new repository ADViewers instead of ADCore.

NDPluginDriver (R3-0 onwards) supports multiple threads per plugin.
Plugins need to be modified to be threadsafe (thus the major version
increment)

NDPluginScatter & PVA Plugin: split the data stream and write multiple
HDF5 files which can be tied together to a single dataset using HDF5
Virtual Dataset (VDS). VDS would require a strict round-robin scheme
that the scatter plugin don't adhere to if pushed beyond limits.

NDArrayPool design enhancements from R3-3.
The maxBuffers argument to constructors are no longer used as the only
sensible parameter to use is the maxMemory. The argument is left in for
backwards compatibility.

Waiting for plugin chain to complete. Clients can wait on a PV on the
driver, regardless (and without knowing) what plugins are in the thread.
The driver maintain a counter of active plugins. 3 new records are used:
NumActivePlugins (name may change), WaitForPlugins and AcquireBusy.

NDFileTIFF: support for readFile() so it can read a file and do callbacks
on downstream plugins.

HDF5 plugin (R3-2) added support for blosc and ADSupport include blosc.

Operator displays (R3-2): medm, edm, caQtDM, CSS-BOY.

NDArrayPool enhancement (R3-2): optimizing memory allocation.

PointGrey Oryx camera: New ADSpinnaker driver

ADPixirad: added support for PIXI-III chip.

### Discussion

Discussion about how to manage multiple versions of areaDetector at a
facility with many instances of IOCs - in particular with respect to
screens for CSS (or EDM).

Processing with GPU's: Tim Madden has done some plugin that can pass the
data to GPU's. It may have just been a proof-of-concept rather than a
specific application.

Compression: discussion about implementing compression, perhaps using
blosc, either as separate plugins to compress/decompress - or as more
advanced NDArrays that have the ability to compress/decompress.

### areaDetector Roadmap

#### Release 3-3
Due to be released shortly.

#### Roadmap for 4-0

* Push more functionality (boilerplate) into the ADDriver so it has not
got to be repeated for every driver.
* Simplify the file saving mode.
* NDPluginFile flag to prevent over writing files.
* Support compression in NDArrays.

#### Roadmap for R5-0

Change NDArray to NTNDArray. Some prototyping done by Bruno Martins but
more work required. In particular we would need PVA to support a similar
feature to CAv3 that automatically determine whether to use a db or ca
connection to a PV.
