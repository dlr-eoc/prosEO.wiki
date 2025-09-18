# Writing and Integrating Data Processors

This page introduces aspects to consider when creating a data processor intended for use with prosEO and when integrating existing data processors into prosEO.

- [The Job Order File](#the-job-order-file)
- [Processor Design Consideration](#processor-design-considerations)
- [Creating a prosEO Wrapper for Integration](#creating-a-proseo-wrapper-for-integration)

The application examples presented below are based on the `Sample Processor` and `Sample Wrapper` provided in the prosEO source code in the directory `<project root>/samples/sample-processor` and `<project root>/samples/sample-wrapper`, respectively.


## The Job Order File

The main link between the prosEO Production Planner and any data processor being run by prosEO is the Job Order File. Any processor to be run within the prosEO framework is required to adhere to ESA's Generic IPF Interface Specification (MMFI-GSEG-EOPG-TN-07-0003 or its variant GMES-GSEG-EOPG-TN-09-0016; see [Configure Processor Classes, Versions and Configurations](https://github.com/dlr-eoc/prosEO/wiki/Creating-and-Configuring-a-Mission#configure-processor-classes-versions-and-configurations)). The two reference documents present slightly different versions of the XML structure of a Job Order File, which will be detailed below.

First let's have a look at a simple Job Order File:
```

```


## Processor Design Considerations

TODO


## Creating a prosEO Wrapper for Integration

TODO
