# Writing and Integrating Data Processors

This page introduces aspects to consider when creating a data processor intended for use with prosEO and when integrating existing data processors into prosEO.

- [The Job Order File](#the-job-order-file)
- [Processor Design Consideration](#processor-design-considerations)
- [Creating a prosEO Wrapper for Integration](#creating-a-proseo-wrapper-for-integration)

The application examples presented below are based on the `Sample Processor` and `Sample Wrapper` provided in the prosEO source code in the directory `<project root>/samples/sample-processor` and `<project root>/samples/sample-wrapper`, respectively.


## The Job Order File

The main link between the prosEO Production Planner and any data processor being run by prosEO is the Job Order File (JOF). Any processor to be run within the prosEO framework is required to adhere to ESA's Generic IPF Interface Specification (MMFI-GSEG-EOPG-TN-07-0003 or its variant GMES-GSEG-EOPG-TN-09-0016; see [Configure Processor Classes, Versions and Configurations](https://github.com/dlr-eoc/prosEO/wiki/Creating-and-Configuring-a-Mission#configure-processor-classes-versions-and-configurations)). The two reference documents present slightly different versions of the XML structure of a Job Order File, which will be detailed below.

First let's have a look at a simple Job Order File, as it would be fed into the `Sample Processor`:
```
<?xml version="1.0" encoding="utf-8" standalone="no"?>
<Ipf_Job_Order>
  <Ipf_Conf>
    <Processor_Name>PTML2</Processor_Name>
    <Version>2.0.0</Version>
    <Stdout_Log_Level>INFO</Stdout_Log_Level>
    <Stderr_Log_Level>INFO</Stderr_Log_Level>
    <Test>false</Test>
    <Breakpoint_Enable>false</Breakpoint_Enable>
    <Processing_Station>prosEO Test Mission localhost</Processing_Station>
    <Config_Files>
      <Conf_File_Name>/usr/share/sample-processor/conf/ptm_l2_config.xml</Conf_File_Name>
    </Config_Files>
    <Sensing_Time>
      <Start>20191104_090000200000</Start>
      <Stop>20191104_104110300000</Stop>
    </Sensing_Time>
    <Dynamic_Processing_Parameters>
      <Processing_Parameter>
        <Name>Threads</Name>
        <Value>10</Value>
      </Processing_Parameter>
      <Processing_Parameter>
        <Name>logging.root</Name>
        <Value>notice</Value>
      </Processing_Parameter>
      <Processing_Parameter>
        <Name>Processing_Mode</Name>
        <Value>OPER</Value>
      </Processing_Parameter>
    </Dynamic_Processing_Parameters>
  </Ipf_Conf>
  <List_of_Ipf_Procs count="1">
    <Ipf_Proc>
      <Task_Name>ptm_l2</Task_Name>
      <Task_Version>2.0.0</Task_Version>
      <List_of_Inputs count="1">
        <Input>
          <File_Type>PTM_L1B_P1</File_Type>
          <File_Name_Type>Physical</File_Name_Type>
          <List_of_File_Names count="1">
            <File_Name>/proseo/data/cache/2025/8/28/16/54/PTM_TEST_PTM_L1B_P1_20191104T090000_20191104T104110_03000_2_2.0.0_20250828T165438.nc</File_Name>
          </List_of_File_Names>
        </Input>
      </List_of_Inputs>
      <List_of_Outputs count="1">
        <Output>
          <File_Type>PTM_L2_B</File_Type>
          <File_Name_Type>Physical</File_Name_Type>
          <File_Name>/proseo/data/processor/364176106/PTM_TEST_PTM_L2_B_20191104T090000_20191104T104110_03000_99_2.0.0_20250828T165452.nc</File_Name>
        </Output>
      </List_of_Outputs>
    </Ipf_Proc>
  </List_of_Ipf_Procs>
</Ipf_Job_Order>

```
Basically a Job Order File consists of a configuration section and a list of one or more processor declarations (depending on the number of tasks defined in the selected processor). It is important to understand, where the elements in the Job Order File come from in prosEO:

<table>
<thead>
<tr class="header">
  <th><strong>Job Order Element</strong></th><th><strong>prosEO Entity/Attribute</strong></th><th><strong>Explanation</strong></th>
</tr>
</thead>

<tbody>
<tr class="odd">
  <td>Processor_Name</td><td>ProcessorClass/processorName</td><td>The name of the processor algorithm to run</td>
</tr>
<tr class="even">
  <td>Version</td><td>Processor/processorVersion</td><td>Version of the processor executable, a "newer" version is denoted by a lexicographically higher version string</td>
</tr>
<tr class="odd">
  <td>Stdout_Log_Level<br>Stderr_Log_Level</td><td>JobStep/stdoutLogLevel<br>JobStep/stderrLogLevel</td><td>Log level settings (in prosEO currently fixed to the default value `INFO`)</td>
</tr>
<tr class="even">
  <td>Test</td><td>Processor/isTest</td><td>Flag indication test processing mode</td>
</tr>
<tr class="odd">
  <td>Breakpoint_Enable</td><td>N/A</td><td>Use of breakpoints (in prosEO currently fixed to the default value `false`)</td>
</tr>
<tr class="even">
  <td>Processing_Station</td><td>Mission/Name + " " + ProcessingFacility/name</td><td>Data processing entity</td>
</tr>
<tr class="odd">
  <td>Config_Files</td><td>Configuration/configurationFiles/fileName</td><td>List of file paths for configuration files</td>
</tr>
<tr class="even">
  <td>Sensing_Time/Start<br>Sensing_Time/Stop</td><td>ProcessingOrder/startTime<br>ProcessingOrder/stopTime</td><td>Start and stop time for the output product(s)</td>
</tr>
<tr class="odd">
  <td>Dynamic_Processing_Parameters</td><td>Configuration/dynProcParameters and/or<br>ProcessingOrder/dynamicProcessingParameters</td><td>A list of key/value pairs with processing parameters</td>
</tr>
<tr class="even">
  <td>Task_Name</td><td>Task/taskName</td><td>The name of the processing task</td>
</tr>
<tr class="odd">
  <td>Task_Version</td><td>Task/taskVersion</td><td>The task version string</td>
</tr>
<tr class="even">
  <td>Input</td><td>N/A</td><td>Description of one or more input files of the same `File_Type` (derived from Configuration/staticInputFiles and/or determined dynamically through [selection rules](https://github.com/dlr-eoc/prosEO/wiki/Creating-and-Configuring-a-Mission#configure-product-classes-and-selection-rules))</td>
</tr>
<tr class="odd">
  <td>Input/File_Type</td><td>ProductClass/productType</td><td>The product class name of the input product ("product type" in ESA terminology)</td>
</tr>
<tr class="even">
  <td>Input/File_Name_Type</td><td>Configuration/staticInputFiles/fileNameType<br>or fixed value `Physical`</td><td>Type of the file path given: typically either a physical file (`Physical`) or a directory (`Directory`)</td>
</tr>
<tr class="odd">
  <td>Input/List_of_File_Names</td><td>Configuration/staticInputFiles/fileNameType<br>or determined dynamically</td><td>A list of file paths to input files (either defined in the configuration or determined through selection rules)</td>
</tr>
<tr class="even">
  <td>Output</td><td>N/A</td><td>Description of the expected output product (the prosEO Production Planner always generates exactly one `Output` element per Job Order File)</td>
</tr>
<tr class="odd">
  <td>Output/File_Type<br>Output/File_Name_Type<td>ProcessingOrder/requestedProductClasses</td><td>Same as for `Input`</td>
</tr>
<tr class="even">
  <td>Output/File_Name</td><td>Mission/productFileTemplate or<br>ProductClass/productFileTemplate</td><td>File path to the expected output product; the file name is determined using the [product file template](https://github.com/dlr-eoc/prosEO/wiki/Creating-and-Configuring-a-Mission#configuring-the-product-file-template) defined in either the mission or the product class</td>
</tr>
</tbody>
</table>

As mentioned above, ESA has two documents specifiying the format of Job Order Files with the following differences to the tag names:

<table>
<thead>
<tr>
  <td><strong>MMFI-GSEG-EOPG-TN-07-0003, issue 1.8</strong></td><td><strong>GMES-GSEG-EOPG-TN-09-0016, issue 1.1</strong></td>
</tr>
</thead>

<tbody>
<tr class="odd">
  <td>Config_Files</td><td>List_of_Config_Files</td>
</tr>
<tr class="even">
  <td>Conf_File_Name</td><td>Config_File</td>
</tr>
<tr class="odd">
  <td>Dynamic_Processing_Parameters</td><td>List_of_Dyn_Processing_Parameters</td>
</tr>
<tr class="even">
  <td>Processing_Parameter</td><td>Dyn_Processing_Parameter</td>
</tr>
</tbody>
</table>

The JOF structure is the same for both variants. The applicable variant can be selected by setting the `jobOrderVersion` attribute of the Processor object to either `MMFI_1_8` or `GMES_1_1`.

There is a newer "Generic Processor ICD" by ESA (ESA-EOPG-EEGS-ID-0083, issue 1.3), but its specifications have not yet been implemented in prosEO.


## Processor Design Considerations

In order to minimize the integration effort for a data processor, the following recommendations should be kept in mind when designing a processor:
1. Use the `Output/File_Type` JOF element rather than the `Processor_Name` element to select the applicable processing algorithm. The `Processor_Name` element uniquely identifies the processor executable, not individual algorithms within it.
2. The values for `Stdout_Log_Level`, `Stderr_Log_Level` and `Breakpoint_Enable` currently cannot be configured in prosEO, so the default values (`INFO` and `false`, respectively) shall be acceptable for the processor.
3. Static data comes in two flavours: Configuration files and static input files. Configuration files are assumed to be comparatively small and may be included in the processor container image, they go into the `Config_Files` element. "Static input files" may be much larger (e. g. a global Digital Elevation Model), so they should be kept outside of the container image (they can be linked into the container via bind mounts on a common NFS share) and should be defined in the corresponding section of the Configuration object.
4. Dynamically selected input files are provided as `Physical` file paths, never as directories.
5. If multiple input files are selected for any given product type (`File_Type`), they will be combined in a single `Input` element with several file paths in the `List_of_File_Names`.
6. A processing order requesting multiple output product classes will be split into several job steps, each with exactly one output product class. Therefore the JOF contains exactly one `Output` element per task (but if several tasks are generated, they all get the same output product specification).
7. The processor may choose between the JOF standards given in either ESA specification (MMFI-GSEG-EOPG-TN-07-0003 or GMES-GSEG-EOPG-TN-09-0016), but the standards must not be mixed or element tags changed.

Not adhering to these recommendations will complicate the processor integration. Except for recommendation (1), which can be handled by the processor configuration, all deviations have to be addressed in the processor wrapper.


## Creating a prosEO Wrapper for Integration

TODO
