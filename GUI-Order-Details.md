## Order Details

Show the processing order in detail with all attributes. See [Creating Orders Manually](https://github.com/dlr-eoc/prosEO/wiki/Creating-Orders-Manually-(Reprocessing)#creating-orders-manually-reprocessing) for detailed description of attributes, filters and parameters. 

![order-detail3](https://github.com/dlr-eoc/prosEO/raw/master/src/images/GUI-order-attr-2.1.0.png)

**Job Step States** and **Finished Job Steps** monitor the job step states for running and finished orders (see [Running and Monitoring Processing Orders](https://github.com/dlr-eoc/prosEO/wiki/Running-and-Monitoring-Processing-Orders#running-and-monitoring-processing-orders) for details). 


After planning of the order the jobs and job steps are listed too. Following image shows the order after releasing it. 

![order-detail3](https://github.com/dlr-eoc/prosEO/raw/master/src/images/GUI-order-2.1.0.png)

The order (state) is now RUNNIG and the job and job step states represent the current situation. The columns contain:

**Jobs**: List of jobs. The '+' sign open the job step list, '-' close it.

**State**: The job state. It is possible to select the view of ALL, COMPLETED (successfully processed) or NON-COMPLETED (all other) jobs.

**Failed Steps**: Is true if at least one job step failed, otherwise it is false.

**Facility**: The processing facility name where the job and its job steps (shall) run.

**Priority**: The priority to select the next job steps in state READY for processing.

**Sensing Start and Stop Time**: The start and stop time of the job and its steps.

**Oribt Number**: The orbit number if slicing is orbitwise.

![menu](https://github.com/dlr-eoc/prosEO/assets/49555742/46693357-4ce7-42cb-9a7a-fa93fe27e0ef): Opens the job menu to handle the job only. As in order menu possible actions are active, the others are grayed:

![job-step-menu](https://github.com/dlr-eoc/prosEO/assets/49555742/3437b7b8-181b-4258-a3d0-9564b7965541)

In detailed view of a job the list of its steps is shown. The columns are:

**Job Steps**: List of job steps. The '+' sign open the job step details, '-' close it.

**State**: The job step state.

**Processing Mode**: The processing mode of the job step.

**Configured Processor**: The name and link to the configured processor used.

**Output Product**: The name and link to the output [product](https://github.com/dlr-eoc/prosEO/wiki/GUI-Product#product).

**Input Products**: The name(s) and link(s) to the input [product(s)](https://github.com/dlr-eoc/prosEO/wiki/GUI-Product#product) used for processing. Colors and mouse over popup text show whether the product exists and whether it is mandatory or optional.

**Processing Start and Stop Time**: The start and stop time when processing was started and finished.

**Log Level Stdout**: The log level for stdout stream.

**Log Level Stderr**: The log level for stderr stream.

![menu](https://github.com/dlr-eoc/prosEO/assets/49555742/46693357-4ce7-42cb-9a7a-fa93fe27e0ef): Opens the job  step menu to handle the job step only. As in order menu possible actions are active, the others are grayed:

![job-step-menu](https://github.com/dlr-eoc/prosEO/assets/49555742/3437b7b8-181b-4258-a3d0-9564b7965541)

The detailed view of a job step shows additional:

**Job Order Filename**: The storage path and name of the job order file created and used.

**Standard Output**: The link to open or download the log file produced by the wrapper and the processor. During a job step is running the request for the log initiate an update first. 
