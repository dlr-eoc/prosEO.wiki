## Workflow

List of workflows useable for on demand processing.

![workflow](https://github.com/dlr-eoc/prosEO/assets/49555742/d1bcf231-2462-47be-8b57-1cb5e37020df)

'Workflow', 'WorkflowOption' and 'WorkflowOptionType' in [Processor Classes, Versions and Configurations](https://github.com/dlr-eoc/prosEO/wiki/Data-Model-Reference#processor-classes-versions-and-configurations) describe most of the content.

There are some possibilities to select a subset of processors:

* _ID_: Insert the id of a workflow to show.
* _Name_: Enter the name or a simple name pattern for selection. The search is not case sensitive. In the pattern a '\*' is accepted for any character list, e.g. '\*a' matches 'abcd'.
* _Workflow Version_: Enter the version or a simple version pattern for selection. The search is not case sensitive. In the pattern a '\*' is accepted for any character list, e.g. '\*a' matches 'abcd'.
* _Input  Product Class_: Enter the product class or a simple pattern for selection. The search is not case sensitive. In the pattern a '\*' is accepted for any character list, e.g. '\*a' matches 'abcd'.

In addition there are:

**ID**: List of workflow ids. The '+' sign open the workflow details, '-' close it.

**Input product class**: Reference to the mandatory input product class.

**Input filters**, **Class output parameters** and **Output parameters**: They are described in [Creating Orders Manually](https://github.com/dlr-eoc/prosEO/wiki/Creating-Orders-Manually-(Reprocessing)#input-filter).
