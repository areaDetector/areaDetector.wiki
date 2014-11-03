The workshop agenda: [[October 2014 Workshop Agenda]]


## Tasks ##



## Roadmap ##
What to do for the upcoming releases

* **(ASYN release 4.25)** new function called callParamCallbackAll without any address argument should do the callback on all addresses, rather than just address 0 as callParamCallback does.
* **(ADCore release 2.2)** Tom to put DLS tags in AD templates and issue pull request
* **(ADCore release 2.2)** will use info fields in AD templates
* **(ADCore release 2.2)** Circular buffer / scope buffering plugin into ADcore, with its documentation and edm screens, to be assigned to someone from DLS
* **(ADCore release 3)** change file writer to single mode (stream) but extending to cover all previous usecases, supported by the Capture and Single modes.
* areaDetector and EPICS V4 (pvAccess & friends):
 * **(ADCore release 4)** task: change the ad ndarray to conform to vv4 ndarray, implementing ntndarray
 * **(ADCore release 4)** 2nd stage task: prototype/implement code to see how replacing AD pointer queues with a v4 server/monitor. Let Dave prototype first version, to see how buffering/queueing works



## Decisions ##

