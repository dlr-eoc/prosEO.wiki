# Creating and Configuring a Mission

This page aims to lead you through the steps required to set up the static configuration of a mission in prosEO. The following
sequence of steps is recommended:

- [Create the mission](#create-a-mission)
- [Setup users and user groups](#setup-users-and-user-groups)
- [Configure product classes and selection rules](#configure-product-classes-and-selection-rules)
- [Configure processor classes, versions and configurations](#configure-producessor-classes,-versions-and-configurations)

The documentation below is based on a configuration using the prosEO Command Line Interface (CLI). At the time of this 


## Create a Mission

In order to create a mission, a few attributes must be set. Basic attributes are:

- `code`: The short code for the mission (e.g. `S1B` for the Sentinel-1A mission)
- `name`: A longer, descriptive name (e.g. `Sentinel-1A`)
- `processingCentre`: An identifying string for the processing centre (organisation) operating this prosEO instance (optional)

General options for file naming include:

- `fileClasses`: A list of product file classifications (e.g. `OPER`, `TEST` etc.)
- `productFileTemplate`: A template for generating output product file names in Spring Expression Language (SPEL), see below for
  examples
  
The following attributes influence processing and data storage:

- `processingModes`: A list of operational modes for data processors (e.g. `NRT` for near-realtime processing mode vs. `NTC` for
  non-time critical processing, which may lead to different algorithms being applied)
- `productRetentionPeriod`: The default period of time for keeping products after their generation in seconds (optional, if
  not set here or in a specific processing order, no automated product eviction will take place)
- `orderRetentionPeriod`: The default period of time for keeping orders after their completion in seconds (optional; if 
  set, processing orders in `SYSTEMATIC` production mode will be deleted automatically the given number of seconds after closing)
  
For the mission, its spacecraft(s) and payload(s) on the spacecraft(s) can be configured. This is required if production planning
by orbits is intended. For each spacecraft the following attributes are available:

- `code`: The short code for the spacecraft (e. g. `TDX1` for the first satellite of the TanDEM-X mission)
- `name`: The spacecraft name (e. g. `TanDEM-X 1`)
- `payloads`: A list of payloads flown on the satellite (may be empty). Each payload is specified with:
  - `name`: The payload name (instrument short name), e. g. "TROPOMI" (on the Sentinel-5P satellite)
  - `description`: A descriptive text (optional)
  

### Configuring the Product File Template

The product file template is a mandatory element in prosEO, which is needed when the Production Planner creates output product
entries for the Job Order file, which is passed to the data processors. In order to be able to address the wildly different
naming conventions for product files across (and even within) satellite missions, this attribute must be specified in the form
of a template in Spring Expression Language, which allows for a significant degree of freedom in the specification of the
template, but also incurs a certain unavoidable complexity in the definition.

Let's start with the simplest workable example:

```
product_${id}.nc
```

This will generate product files with the prefix `product_`, the database id of the product entry and the extension `.nc`, which
is common for product files in the widely used NetCDF format. The variable part `${id}` indicates that for the file name generation
the `id` attribute of the `Product` class shall be used. For available attributes please see the
[Data Model Reference](Data-Model-Reference#product-classes-selection-rules-and-products).

Since such a file name has not much information for the human reader, let us consider a more extended template (line breaks for
readability inserted):

```
PTM_${fileClass}
  _${productClass.productType}
  _${T(java.time.format.DateTimeFormatter).ofPattern("uuuuMMdd'T'HHmmss").withZone(T(java.time.ZoneId).of("UTC")).format(sensingStartTime)}
  _${T(java.time.format.DateTimeFormatter).ofPattern("uuuuMMdd'T'HHmmss").withZone(T(java.time.ZoneId).of("UTC")).format(sensingStopTime)}
  _${(new java.text.DecimalFormat("00000")).format(null == orbit ? 0 : orbit.orbitNumber)}
  _${parameters.get("revision").getParameterValue()}
  _${configuredProcessor.processor.processorVersion}.nc
```

This template will generate files looking something like:

```
PTM_OPER_L2_SAR_20220218T132201_20220218T133201_01234_01_1.0.0.nc
```

where:

- `PTM` is a fixed prefix used throughout the mission (`PTM` might be the mission code for some `prosEO Test Mission`)
- `OPER` is one of the mission file classes as defined above
- `L2_SAR` is the name of a product class (apparently some Synthetic Aperture Radar product at processing level L2)
- `20220218T132201` and `20220218T133201` are the sensing start and stop times for the data acquisition on the satellite
- `01234` is the orbit number
- `1.0.0` is the version of the data processor used
- `.nc` is a fixed extension, assuming that all output products of this mission are single files in NetCDF format

The remaining underscore characters are included literally in the template and are inserted to separate the individual,
meaning-bearing parts from each other.

The template contains some idioms for selecting product attributes and formatting them according to the mission needs. Some idioms
we have come across so far are listed below (line breaks inserted for readability):

<table>
<thead>
<tr class="header">
  <th><strong>Idiom</strong></th><th><strong>Parameters</strong></th><th><strong>Explanation</strong></th>
</tr>
</thead>

<tbody>
<tr class="odd">
  <td>${X}</td><td>X</td><td>Include attribute X from class Product</td>
</tr>
<tr class="even">
  <td>${X.Y}</td><td>X, Y</td><td>Include attribute Y from the object referenced as X in the class Product;
  such references may also be used over several link levels, see examples for product type and processor version above;
  to avoid null pointer exceptions, the expression `X.Y` can be extended to `(null == X ? Z : X.Y)`, with `Z` being
  some suitable replacement value</td>
</tr>
<tr class="odd">
  <td>${T(java.time.format.DateTimeFormatter)<br>
  &nbsp;&nbsp;.ofPattern("uuuuMMdd'T'HHmmss")<br>
  &nbsp;&nbsp;.withZone(T(java.time.ZoneId).of("UTC"))<br>
  &nbsp;&nbsp;.format(X)}</td>
  <td>X</td><td>Include attribute X from class Product, but format it as a time stamp in the format `yyyymmddThhmmss`,
  using the UTC representation of the timestamp stored for the product</td>
</tr>
<tr class="even">
  <td>${(new java.text.DecimalFormat("00000"))<br>
  &nbsp;&nbsp;.format(X}</td><td>X</td><td>Include attribute X from class Product,
  formatted as a five-digit number with leading zeroes</td>
</tr>
</tbody>
</table>

For a full description of the Spring Expression Language see
[Spring Framework Reference – Core Technologies](https://docs.spring.io/spring-framework/docs/5.1.6.RELEASE/spring-framework-reference/core.html#expressions).

For the full description of prosEO's data model see [Data Model Reference](Data-Model-Reference).



## Setup Users and User Groups

TODO


## Configure Product Classes and Selection Rules

TODO


## Configure Processor Classes, Versions and Configurations

TODO
