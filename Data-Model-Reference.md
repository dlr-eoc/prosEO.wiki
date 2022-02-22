Table of Content
----------------

[Data Model Overview](#data-model-overview)
1. [General Approach](#general-approach)
2. [Data Model Aspects](#data-model-aspects)

[Class Descriptions](#class-descriptions)
1. [General Classes](#general-classes)
2. [Mission Configuration](#mission-configuration)
3. [Product Classes, Selection Rules and Products](#product-classes-selection-rules-and-products)
4. [Processor Classes, Versions and Configurations](#processor-classes-versions-and-configurations)
5. [Order Entry and Job Generation](#order-entry-and-job-generation)
6. [User Management](#user-management)

Last updated: 2021-07-08 (version 1.4)


Data Model Overview
===================

General Approach
----------------

The prosEO Metadata Database holds all knowledge about products,
processors, processor configurations, orders and jobs in the
reprocessing system. An overview diagram is given in Figure ‎2‑1 below.

<img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/prosEOMetadataDatabase.png" title="prosEO Metadata Database" style="width:6.46512in;height:4.55039in" />

<span id="_Ref23231061" class="anchor"></span>Figure ‎2‑1: Product,
processor, order and job metadata database

The table below describes the purpose of the entities contained in the
Metadata Database:

<table>
<thead>
<tr class="header">
<th><strong>Entity (Class)</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Configuration</td>
<td>A specific processor configuration, tied to a specific ConfiguredProcessor object. It mainly consists of a set of configuration files and template information for creating Job Order files for the associated processor.</td>
</tr>
<tr class="even">
<td>ConfiguredProcessor</td>
<td>A specific version of a Processor combined with a specific Configuration object (i. e. a specific set of configuration data for the given processor version). A ConfiguredProcessor is what must be specified for the generation of the products of a prosEO order.</td>
</tr>
<tr class="odd">
<td>Job</td>
<td><p>A collection of job steps required to fulfil an order for a specific period of time (e. g. one orbit).</p>
<p>Note: As a future extension a selection by geographical area in addition to or instead of a period of time is envisioned.</p></td>
</tr>
<tr class="even">
<td>JobStep</td>
<td>A single processor execution to produce a defined output product based on a defined set of required input product (modelled as ProductQuery objects). A JobStep can be executed as soon as all its ProductQuerys are satisfied.</td>
</tr>
<tr class="odd">
<td>Orbit</td>
<td><p>The description of an orbit identified by its start and stop times (e. g. the "spacecraft midnight" events of the Sentinel-5P satellite). There must be no time gap between subsequent orbits of the same spacecraft.</p>
<p>Orbit times (and all derived times in prosEO) are given in UTC-STS (leap seconds spread evenly over the last 1000 seconds of the day) and to a microsecond precision. The public static variable orbitTimeFormatter gives a standard format for parsing and formatting orbit times.</p></td>
</tr>
<tr class="even">
<td>OrderTemplate</td>
<td>OrderTemplates may be introduced to ease the operator task of defining a processing order. OrderTemplates are also used for the generation of Orders by an OrderTimer.</td>
</tr>
<tr class="odd">
<td>OrderTimer</td>
<td>A timer for the generation of new processing orders from OrderTemplates, e. g. for the creation of background products.</td>
</tr>
<tr class="even">
<td>PersistentObject</td>
<td>The root class of all persistent objects. It provides an ID, a version and a set of mission-specific parameters for the object.</td>
</tr>
<tr class="odd">
<td>ProcessingOrder</td>
<td>A customer order to process a specific set of ProductClasses for a specific period of time using a specific set of ConfiguredProcessors. An order may have properties like a product quality indicator (test vs operational), specific product delivery endpoints, specific (potentially mission-dependent) product generation attributes (e. g. a Copernicus collection number) etc.</td>
</tr>
<tr class="even">
<td>Processor</td>
<td>A specific version of a ProcessorClass. Each permissible combination of a specific Processor with a specific Configuration is modelled as a ConfiguredProcessor. A Processor can consist of multiple tasks (note: for Sentinel-5P only one task per Processor is expected).</td>
</tr>
<tr class="odd">
<td>ProcessorClass</td>
<td>A type of processor capable of generating products of a specific set of ProductClasses. There can be only one ProcessorClass capable of generating products of any one ProductClass.</td>
</tr>
<tr class="even">
<td>Product</td>
<td><p>An instantiation of a ProductClass for a specific period of time (e. g. one orbit) and of a specific version. It is allowed to generate multiple products for the same ProductClass and time period, since equality of products is defined based on their attribute values.</p>
<p>Products are considered equal if either of the following alternatives holds:</p>
<ol type="1">
<li><p>The database IDs are equal (inherited from PersistentObject)</p></li>
<li><p>The UUIDs are equal</p></li>
<li><p>All of the following attributes are equal:</p>
<ul>
<li><p>Product class</p></li>
<li><p>Configured processor</p></li>
<li><p>Sensing start/stop times</p></li>
<li><p>Processing mode</p></li>
<li><p>File class</p></li>
<li><p>Product quality</p></li>
<li><p>Production type</p></li>
<li><p>All product parameters</p></li>
</ul></li>
</ol>
<p>Note that the generation time is not considered relevant for product equality, because two processings with the same set of attributes as listed above are expected to produce the same output.</p>
<p>If a product is associated to an orbit, its validity period may still differ from the orbit times, but its validity end time must not extend further than into the following orbit (e. g. a near-realtime time slice beginning in one orbit, but also including some data from the subsequent orbit).</p></td>
</tr>
<tr class="odd">
<td>ProductClass</td>
<td>A class of products pertaining to a specific Mission, e. g. the L2_O3 products of Sentinel-5P. A ProductClass can describe final (deliverable) products as well as intermediate products. For a ProductClass its dependency on base products can be described using SelectionRules. Alternatively a ProductClass may be composed of other product classes (e. g. the S5P NPP products consist of three separate single-band NPP sub-products).</td>
</tr>
<tr class="even">
<td>ProductQuery</td>
<td>A ProductQuery models the need of a JobStep to use a Product of a certain ProductClass for a specific time period. The time period can be defined by conditions, and a Product is said to satisfy a ProductQuery, if it matches the given conditions. A JobStep can be executed as soon as all its ProductQuerys are satisfied.</td>
</tr>
<tr class="odd">
<td>SimplePolicy</td>
<td><p>A product retrieval policy consisting of a retrieval mode and a time interval with delta times as defined in Annex B of ESA's Generic IPF Interface Specifications.</p>
<p>Note: As a future extension selection policies based on spatial coverage are envisioned.</p></td>
</tr>
<tr class="even">
<td>SimpleSelectionRule</td>
<td>A rule defining the required input ProductTypes for a certain output ProductType using an ordered list of SelectionPolicys. When selecting applicable Products for a JobStep the matching SelectionPolicy defines whether a Product satisfies a ProductQuery. Simple Selection Rules may be restricted to be applicable for only a well-defined set of Configured Processors.</td>
</tr>
<tr class="odd">
<td>Task</td>
<td>A single, separately adressable execution step of a Processor. Tasks may be flagged as "external", in which case the input data products are forwarded to an external entity for processing, and the output products are retrieved from that external entity. (Level 4 "Task" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
</tr>
</tbody>
</table>

<span id="_Toc31304603" class="anchor"></span>Table ‎2‑1: Metadata
database classes

As a future extension, the reprocessing system shall be capable to serve
multiple missions. Therefore, a mission metadata model has been designed
for the configuration of individual missions operating one or more
spacecrafts each:

<img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/ConfigurationData.png" title="Configuration Data" style="width:6.00775in;height:2.74419in" />

<span id="_Toc31304595" class="anchor"></span>Figure ‎2‑2: Data model
extension for multi-mission configuration

The table below details the classes for the multi-mission configuration
extension:

<table style="width:100%">
<thead>
<tr class="header">
<th><strong>Entity (Class)</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Mission</td>
<td>An Earth Observation mission (currently only Sentinel-5P).</td>
</tr>
<tr class="even">
<td>Orbit</td>
<td><p>The description of an orbit identified by its start and stop times (e. g. the "spacecraft midnight" events of the Sentinel-5P satellite). There must be no time gap between subsequent orbits of the same spacecraft.</p>
<p>Orbit times (and all derived times in prosEO) are given in UTC-STS (leap seconds spread evenly over the last 1000 seconds of the day) and to a microsecond precision. The public static variable orbitTimeFormatter gives a standard format for parsing and formatting orbit times.</p></td>
</tr>
<tr class="odd">
<td>Payload</td>
<td>The payload of a spacecraft, e. g. the TROPOMI instrument of Sentinel-5P. A spacecraft may have multiple payloads, each with its own set of ProductClasses.</td>
</tr>
<tr class="even">
<td>ProcessingOrder</td>
<td>A customer order to process a specific set of ProductClasses for a specific period of time using a specific set of ConfiguredProcessors. An order may have properties like a product quality indicator (test vs operational), specific product delivery endpoints, specific (potentially mission-dependent) product generation attributes (e. g. a Copernicus collection number) etc.</td>
</tr>
<tr class="odd">
<td>ProcessorClass</td>
<td>A type of processor capable of generating products of a specific set of ProductClasses. There can be only one ProcessorClass capable of generating products of any one ProductClass.</td>
</tr>
<tr class="even">
<td>ProductClass</td>
<td>A class of products pertaining to a specific Mission, e. g. the L2_O3 products of Sentinel-5P. A ProductClass can describe final (deliverable) products as well as intermediate products. For a ProductClass its dependency on base products can be described using SelectionRules. Alternatively a ProductClass may be composed of other product classes (e. g. the S5P NPP products consist of three separate single-band NPP sub-products).</td>
</tr>
<tr class="odd">
<td>Spacecraft</td>
<td>A spacecraft used for a specific Mission. A Mission may operate more than one spacecraft.</td>
</tr>
</tbody>
</table>

<span id="_Toc31304604" class="anchor"></span>Table ‎2‑2: Multi-mission
configuration classes

Data Model Aspects
------------------

Several aspects of the data model are shown in greater detail in the
following diagrams.

<img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/DetailedDesignProduct.png" title="Detailed Design Product" style="width:6.47287in;height:4.33333in" />

<span id="_Toc31304596" class="anchor"></span>Figure ‎2‑3: Data model
for product classes and products

<img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/DetailedDesignProcessor.png" title="Detailed Design Processor" style="width:6.46512in;height:4.08527in" />

<span id="_Toc31304597" class="anchor"></span>Figure ‎2‑4: Data model
for processor classes, processors and configurations

<img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/DetailedDesignOrder.png" title="Detailed Design Order" style="width:6.46512in;height:3.37209in" />

<span id="_Toc31304598" class="anchor"></span>Figure ‎2‑5: Data model
for order entry and job generation

<img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/DetailedDesignUserMgmt.png" title="Detailed Design User Mgmt" style="width:4.83721in;height:3.6124in" />

<span id="_Toc31304599" class="anchor"></span>Figure ‎2‑6: Data model
for user management

Class Descriptions
==================

The tables below describe each of the classes for the prosEO Metadata
Database (note that attribute multiplicities are not shown due to the
way this document is generated):

General Classes
---------------

<table>
<thead>
<tr class="header">
<th><strong>Entity (Class)</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>PersistentObject</td>
<td><p>The root class of all persistent objects. It provides an ID, a version and a set of mission-specific parameters for the object.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>id</td>
<td>long</td>
<td>The persistent database ID of the object (an "assigned identifier" according to JPA)</td>
</tr>
<tr class="even">
<td>version</td>
<td>int</td>
<td>A version identifier to track updates to the object (especially to detect concurrent update attempts).</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>Parameter</td>
<td><p>This class allows to add mission-specific parameters to any persistent object. A parameter consists of a type (of the enum ParameterType) and a value with a class that corresponds to the type.</p>
<p>Example: Parameters for S5P include "collectionNumber", "revision" etc.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>parameterName</td>
<td>String</td>
<td>The parameter name</td>
</tr>
<tr class="even">
<td>parameterType</td>
<td>ParameterType</td>
<td>The type of the parameter</td>
</tr>
<tr class="odd">
<td>parameterValue</td>
<td>Object</td>
<td>The parameter value</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>ParameterType</td>
<td><p>The Java data type of the parameter</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>BOOLEAN</td>
<td>A boolean value ("true" or "false")</td>
</tr>
<tr class="even">
<td>DOUBLE</td>
<td>A double-precision floating-point number (Java Double)</td>
</tr>
<tr class="odd">
<td>INTEGER</td>
<td>An integer number</td>
</tr>
<tr class="even">
<td>STRING</td>
<td>A Java string</td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

Mission Configuration
---------------------

<table>
<thead>
<tr class="header">
<th><strong>Entity (Class)</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Mission</td>
<td><p>An Earth Observation mission (currently only Sentinel-5P).</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>code</td>
<td>String</td>
<td>The mission code (e. g. S5P)</td>
</tr>
<tr class="even">
<td>fileClasses</td>
<td>String</td>
<td>Allowed file classes for this mission (Ground Segment F<strong>i</strong>le Format Standard, sec. 4.1.2)</td>
</tr>
<tr class="odd">
<td>name</td>
<td>String</td>
<td>The mission name (e. g. Sentinel-5 Precursor)</td>
</tr>
<tr class="even">
<td>processingCentre</td>
<td>String</td>
<td>An identifying string for the processing centre (organisation) operating this prosEO instance according to mission-specific conventions</td>
</tr>
<tr class="odd">
<td>processingModes</td>
<td>String</td>
<td><p>Processing mode tags as agreed for this mission (level 7 "Mode" from Generic IPF Interface Specifications, sec. 4.1.3).</p>
<p>The tag names can be chosen according to the processing operational needs and configuration. Examples of name operationally used in existing Processing Facilities are herewith provided:</p>
<p>NRT: near real time orders</p>
<p>SYSTEMATIC: routine production orders</p>
<p>REPROCESSING: Batch reprocessing (with new auxiliary files) of previously executed orders</p>
<p>SUBS: “slice” orders, that is, orders dedicated to extract a sub- portion from a previously generate product</p></td>
</tr>
<tr class="even">
<td>productFileTemplate</td>
<td>String</td>
<td>Template for the generation of product files, indicating variable parts using Spring Expression Language, e. g. "S5P_${fileClass}_${productClass.missionType}_${T(java.time.format.DateTimeFormatter).ofPattern(\"uuuuMMdd'T'HHmmss\").withZone(T(java.time.ZoneId).of(\"UTC\")).format(sensingStartTime)}_${T(java.time.format.DateTimeFormatter).ofPattern(\"uuuuMMdd'T'HHmmss\").withZone(T(java.time.ZoneId).of(\"UTC\")).format(sensingStopTime)}_${(new java.text.DecimalFormat(\"00000\")).format(orbit.orbitNumber)}_${parameters.get(\"copernicusCollection\").getParameterValue()}_${configuredProcessor.processor.processorVersion.replaceAll(\"\\.\", \"\")}_${T(java.time.format.DateTimeFormatter).ofPattern(\"uuuuMMdd'T'HHmmss\").withZone(T(java.time.ZoneId).of(\"UTC\")).format(generationTime)}.nc" (based on the Sentinel-5P file naming convention). May be overriden at ProductClass level.</td>
</tr>
<tr class="odd">
<td>productRetentionPeriod</td>
<td>Duration</td>
<td>The default period of time for keeping products after their generation. If not set for the mission or a processing order, automatic product deletion will not take place.</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>Spacecraft</td>
<td><p>A spacecraft used for a specific Mission. A Mission may operate more than one spacecraft.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>code</td>
<td>String</td>
<td>The short code for the spacecraft (e. g. TDX1), unique within a mission</td>
</tr>
<tr class="even">
<td>name</td>
<td>String</td>
<td>The spacecraft name (e. g. TanDEM-X)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>Payload</td>
<td><p>The payload of a spacecraft, e. g. the TROPOMI instrument of Sentinel-5P. A spacecraft may have multiple payloads.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>description</td>
<td>String</td>
<td>The payload description</td>
</tr>
<tr class="even">
<td>name</td>
<td>String</td>
<td>The payload name (instrument short name), e. g. "TROPOMI".</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>Orbit</td>
<td><p>The description of an orbit identified by its start and stop times (e. g. the "spacecraft midnight" events of the Sentinel-5P satellite). There must be no time gap between subsequent orbits of the same spacecraft.</p>
<p>Orbit times (and all derived times in prosEO) are given in UTC-STS (leap seconds spread evenly over the last 1000 seconds of the day) and to a microsecond precision. The public static variable orbitTimeFormatter gives a standard format for parsing and formatting orbit times.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>orbitNumber</td>
<td>Integer</td>
<td>The orbit number (usually starting at 1 at launch); unique for a spacecraft and usually gapless</td>
</tr>
<tr class="even">
<td>startTime</td>
<td>Instant</td>
<td>The start time of the orbit (e. g. using a Spacecraft Midnight Crossing [SMX] event)</td>
</tr>
<tr class="odd">
<td>stopTime</td>
<td>Instant</td>
<td>The stop time of the orbit (e. g. using a Spacecraft Midnight Crossing [SMX] event); usually the stop time of one orbit is the start time of the subsequent orbit</td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

<span id="_Toc31304605" class="anchor"></span>Table ‎3‑1: Mission
configuration class detail

Product Classes, Selection Rules and Products
---------------------------------------------

<table>
<thead>
<tr class="header">
<th><strong>Entity (Class)</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>ProductClass</td>
<td><p>A class of products pertaining to a specific Mission, e. g. the L2_O3 products of Sentinel-5P. A ProductClass can describe final (deliverable) products as well as intermediate products. For a ProductClass its dependency on base products can be described using SelectionRules. Alternatively a ProductClass may be composed of other product classes (e. g. the S5P NPP products consist of three separate single-band NPP sub-products).</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>defaultSliceDuration</td>
<td>Duration</td>
<td>The default slice length to be applied; mandatory if the default slicing type is "TIME_SLICE"</td>
</tr>
<tr class="even">
<td>defaultSlicingType</td>
<td>OrderSliceType</td>
<td>A default slicing method to apply for the generation of products of this type. This allows for the generation of products of varying validity interval lengths with a single order. If it is not set, then the slicing type given for the order or (if this is an intermediate product) for the products further down in the processing chain will be applied.</td>
</tr>
<tr class="odd">
<td>description</td>
<td>String</td>
<td>A short description of the product type to display as informational text on the user interface</td>
</tr>
<tr class="even">
<td>processingLevel</td>
<td>ProcessingLevel</td>
<td>The level of processing required for this product class (roughly equivalent to the number of processing steps required to produce data of this product class from unprocessed [level 0] data)</td>
</tr>
<tr class="odd">
<td>productFileTemplate</td>
<td>String</td>
<td>Template for the generation of product files, indicating variable parts using Spring Expression Language; overrides file naming convention set in the Mission object.</td>
</tr>
<tr class="even">
<td>productType</td>
<td>String</td>
<td>The product type as it is agreed in the mission specification documents (e. g. L2_CLOUD___); unique within a mission</td>
</tr>
<tr class="odd">
<td>visibility</td>
<td>ProductVisibility</td>
<td>Visibility of products of this class to external users (internally all products are visible at all times)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>ProductVisibility</td>
<td><p>Visibility of products to external users (internally all products are visible at all times)</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>INTERNAL</td>
<td>Products of this class are not visible on external APIs</td>
</tr>
<tr class="even">
<td>PUBLIC</td>
<td>Products of this class are visible to all users on external APIs</td>
</tr>
<tr class="odd">
<td>RESTRICTED</td>
<td>Products of this class are only visible to specially authorized users on external APIs</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>ProcessingLevel</td>
<td><p>Processing level, usually indicating the number of processing steps required to create a product of this class from unprocessed ("level 0") data. The enumeration values have been derived from a number of sources (listed below).</p>
<p><em>Justification:</em>Informational attribute requested in ESA's Sentinel-5P Product Unit Definition and Metadata ICD (ESA-EOPG-EOPGC-SP-4, issue 1.4; a similar attribute will probably be requested for other Sentinel missions). In the framework of the Sentinel missions at least the following processing levels are used: L0, L1, L1A, L1B, L1C, L2, L2A, L2C. Processing of L3 products is planned for Sentinel-5P.</p>
<p><em>Sources:</em></p>
<p>[1] https://science.nasa.gov/earth-science/earth-science-data/data-processing-levels-for-eosdis-data-products/</p>
<p>[2] https://cera-www.dkrz.de/docs/PostprocessingLevelDescriptions_for_CERA.pdf (based on [1])</p>
<p>[3] http://uregina.ca/piwowarj/Think/ProcessingLevels.html</p>
<p>[4] https://sentinel.esa.int/web/sentinel/sentinel-technical-guides</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>L0</td>
<td>Level zero: Reconstructed, unprocessed instrument and payload data at full resolution, with any and all communications artifacts</td>
</tr>
<tr class="even">
<td>L1</td>
<td>Level one: Data derived from Level 0 at the instrument’s full time/space resolution, including supplemental information needed for further processing; the generic level L1 shall only be used, if none of the more specific levels L1A, L1B, L1C is applicable</td>
</tr>
<tr class="odd">
<td>L1A</td>
<td>Level 1A: Reconstructed, unprocessed instrument data at full resolution, time-referenced, and annotated with ancillary information, including radiometric and geometric calibration coefficients and georeferencing parameters</td>
</tr>
<tr class="even">
<td>L1B</td>
<td>Level 1B: Level 1A data that have been processed to sensor units</td>
</tr>
<tr class="odd">
<td>L1C</td>
<td>Level 1C: Further processed data at sensor units (e. g. orthorectified data)</td>
</tr>
<tr class="even">
<td>L2</td>
<td>Level 2: Data derived from Level 1 data that have been processed to geophysical quantities of interest, e.g. wave height, cloud fraction, aerosol optical depth or radiation at the top of atmosphere, possibly including uncertainty or quality estimates; the generic level L2 shall only be used, if none of the more specific levels L2A, L2B, L2C is applicable</td>
</tr>
<tr class="odd">
<td>L2A</td>
<td>Level 2A: Level 2 data in a first or intermediate processing stage</td>
</tr>
<tr class="even">
<td>L2B</td>
<td>Level 2B: Further processed level 2(A) data</td>
</tr>
<tr class="odd">
<td>L2C</td>
<td>Level 2C: Sometimes referred to as “level 2 cumulative”, i. e. aggregation of level 2 data over a larger time frame</td>
</tr>
<tr class="even">
<td>L3</td>
<td>Level 3: Variables mapped on uniform space-time grid scales (resampling), usually with some completeness and consistency; some sources (e. g. [3]) differentiate further into levels 3A, 3B etc.</td>
</tr>
<tr class="odd">
<td>L4</td>
<td>Level 4: Further derived products, e.g. climate indices, obtained from analysis of multiple lower-level products</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>SimpleSelectionRule</td>
<td><p>A rule defining the required input ProductTypes for a certain output ProductType using an ordered list of SelectionPolicys. When selecting applicable Products for a JobStep the matching SelectionPolicy defines whether a Product satisfies a ProductQuery. Simple Selection Rules may be restricted to be applicable for only a well-defined set of Configured Processors.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>filterConditions</td>
<td>Map&lt;String, Parameter&gt;</td>
<td>Parameter values to filter the selected products (triple of parameter key, parameter type and parameter value); checked against product parameter values by equality.</td>
</tr>
<tr class="even">
<td>isMandatory</td>
<td>Boolean</td>
<td>Indicates whether the required source product is mandatory for the production of the target product (level 7 "Mandatory" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
</tr>
<tr class="odd">
<td>minimumCoverage</td>
<td>Short</td>
<td>Minimum percentage of coverage of the desired validity period for fulfilment of this rule (default 0)</td>
</tr>
<tr class="even">
<td>mode</td>
<td>String</td>
<td>Processing mode, for which this selection rule is valid (level 7 "Mode" from Generic IPF Interface Specifications, sec. 4.1.3); the attribute is optional, its values are restricted by the processing modes defined for the mission. If Selection Rules both without a mode and with a specific processing mode exist for a given source product class and configured processor combination, the rule for the specific processing mode prevails.</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>SimplePolicy</td>
<td><p>A product retrieval policy consisting of a retrieval mode and a time interval with delta times as defined in Annex B of ESA's Generic IPF Interface Specifications.</p>
<p>Note: As a future extension selection policies based on spatial coverage are envisioned.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>deltaTimes</td>
<td>DeltaTime</td>
<td>The delta time to apply to the start (index 0) and end (index 1) of the selection period. Note that delta times always enlarge the selection period, they cannot be negative (i. e. reduce the interval).</td>
</tr>
<tr class="even">
<td>policyType</td>
<td>PolicyType</td>
<td>The policy type to use</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>DeltaTime</td>
<td><p>Class representing a single overlapping time period</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>duration</td>
<td>long</td>
<td>The duration of the time period in time units</td>
</tr>
<tr class="even">
<td>unit</td>
<td>TimeUnit</td>
<td>The time unit applicable for this time period</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>PolicyType</td>
<td><p>Available policy types as defined in ESA's Generic IPF Interface Specifications.</p>
<p>Note: For Sentinel-5P only the policies LatestValCover, LatestValIntersect, ValIntersect, LatestValidityClosest, LatestValidity are used.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>BestCenteredCover</td>
<td>This mode gets the latest file which covers entirely time interval [t0 – dt0 , t1 + dt1], and for which is maximized the minimum distance of his extremes from the time interval borders. That is, if we name A and B the left and right endpoint of the file validity interval, the selected file is the one corresponding to <strong>max</strong>i(min(Ai – (t0 – dt0 ), Bi – (t1 + dt1 )).</td>
</tr>
<tr class="even">
<td>LargestOverlap</td>
<td><p>This mode gets the file (only one) that satisfies both the following conditions:</p>
<ul>
<li><p>covers entirely time interval interval [t0- dt0, t1+ dt1]</p></li>
<li><p>has got the largest overlap.</p></li>
</ul>
<p>Basically the outcomes of this mode is the same as the following sequence is applied:</p>
<ol type="1">
<li><p>Get files with “ValCover” mode</p></li>
<li><p>Among the returned files select the one with the largest overlap.</p></li>
</ol>
<p>If there are several products with the same overlap (e.g. full coverage), the product with the start time that is closest to t0- dt0is chosen. Note that in the full coverage case the result is identical to "ValCoverClosest".</p></td>
</tr>
<tr class="odd">
<td>LargestOverlap85</td>
<td>This mode is the same as LargestOverlap but only products with at least 85% coverage of the query interval are selected.</td>
</tr>
<tr class="even">
<td>LatestValCover</td>
<td>This mode gets the latest file that covers entirely time interval [t0 – dt0 , t1 + dt1]. The latest record is the one with the more recent Generation Date.</td>
</tr>
<tr class="odd">
<td>LatestValCoverClosest</td>
<td><p>This mode gets the file that:</p>
<ul>
<li><p>covers entirely time interval interval [t0- dt0, t1+ dt1] and</p></li>
<li><p>has got the start time closest to t0-dt0.</p></li>
</ul>
<p>Basically the outcomes of this mode is the same as the following sequence is applied:</p>
<ol type="1">
<li><p>Get files with “ValCover” mode</p></li>
<li><p>Among the returned files select the one with start time closest to t0-dt0.</p></li>
</ol></td>
</tr>
<tr class="even">
<td>LatestValCoverNewestValidity</td>
<td>This mode applies first “LatestValCover”. If no file is returned then it applies "Latest Validity"</td>
</tr>
<tr class="odd">
<td>LatestValidity</td>
<td>This mode gets a product with the latest Validity Start Time.</td>
</tr>
<tr class="even">
<td>LatestValidityClosest</td>
<td>This mode gets the latest file which is nearest to ((t0–dt0)+( t1+dt1))/2.</td>
</tr>
<tr class="odd">
<td>LatestValIntersect</td>
<td>This mode gets the latest file that covers partly time interval [t0 – dt0 , t1 + dt1]. The latest record is the one with the more recent Generation Date.</td>
</tr>
<tr class="even">
<td>ValCover</td>
<td>This mode gets all files that cover entirely time interval [t0 – dt0 , t1 + dt1].</td>
</tr>
<tr class="odd">
<td>ValIntersect</td>
<td>This mode gets all files that cover partly time interval [t0 – dt0 , t1 + dt1].</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>Product</td>
<td><p>An instantiation of a ProductClass for a specific period of time (e. g. one orbit) and of a specific version. It is allowed to generate multiple products for the same ProductClass and time period, since equality of products is defined based on their attribute values.</p>
<p>Products are considered equal if either of the following alternatives holds:</p>
<ol type="1">
<li><p>The database IDs are equal (inherited from PersistentObject)</p></li>
<li><p>The UUIDs are equal</p></li>
<li><p>All of the following attributes are equal:</p>
<ul>
<li><p>Product class</p></li>
<li><p>Configured processor</p></li>
<li><p>Sensing start/stop times</p></li>
<li><p>Processing mode</p></li>
<li><p>File class</p></li>
<li><p>Product quality</p></li>
<li><p>Production type</p></li>
<li><p>All product parameters</p></li>
</ul></li>
</ol>
<p>Note that the generation time is not considered relevant for product equality, because two processings with the same set of attributes as listed above are expected to produce the same output.</p>
<p>If a product is associated to an orbit, its validity period may still differ from the orbit times, but its validity end time must not extend further than into the following orbit (e. g. a near-realtime time slice beginning in one orbit, but also including some data from the subsequent orbit).</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>evictionTime</td>
<td>Instant</td>
<td>The time from which on this product including its product files will be deleted from prosEO, unless other consistency constraints (e. g. existing processing orders) prevent it. Computed as the product generation time plus the product retention period from the generating processing order or from the mission. If the eviction time is not set and cannot be computed, then no automatic product deletion takes place.</td>
</tr>
<tr class="even">
<td>fileClass</td>
<td>String</td>
<td>One of the file classes defined for the mission (Ground Segment FIle Format Standard, sec. 4.1.2)</td>
</tr>
<tr class="odd">
<td>generationTime</td>
<td>Instant</td>
<td>Product generation time</td>
</tr>
<tr class="even">
<td>mode</td>
<td>String</td>
<td>Processing modes as defined for the enclosing mission</td>
</tr>
<tr class="odd">
<td>productClass</td>
<td>ProductClass</td>
<td>A reference to the ProductClass this Product realizes.</td>
</tr>
<tr class="even">
<td>productionType</td>
<td>ProductionType</td>
<td>Type of production process generating this product.</td>
</tr>
<tr class="odd">
<td>productQuality</td>
<td>ProductQuality</td>
<td>Indicator for the suitability of this product for general use</td>
</tr>
<tr class="even">
<td>publicationTime</td>
<td>Instant</td>
<td>Earliest time, at which a product file for this product was ingested; this timestamp will be preserved even after the deletion of all related product files</td>
</tr>
<tr class="odd">
<td>rawDataAvailabilityTime</td>
<td>Instant</td>
<td>The latest point in time, at which the input satellite raw data (e. g. CADU chunks) for this product or any of its input products became available for processing. This timestamp is primarily used to control timeliness requirements in systematic processing.</td>
</tr>
<tr class="even">
<td>sensingStartTime</td>
<td>Instant</td>
<td>Sensing start time</td>
</tr>
<tr class="odd">
<td>sensingStopTime</td>
<td>Instant</td>
<td>Sensing stop time</td>
</tr>
<tr class="even">
<td>uuid</td>
<td>UUID</td>
<td>Universally unique product identifier (Production Interface Delivery Point Specification, sec. 3.1)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>ProductQuality</td>
<td><p>Quality annotation for products (determin<strong>e</strong>d by processor configuration)</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>EXPERIMENTAL</td>
<td>Products created with an experimental configuration, possibly not suitable for general use</td>
</tr>
<tr class="even">
<td>NOMINAL</td>
<td>Products with nominal (production, operational) quality</td>
</tr>
<tr class="odd">
<td>SYSTEMATIC</td>
<td>Products with nominal (production, operational) quality, generated from systematic processing.</td>
</tr>
<tr class="even">
<td>TEST</td>
<td>Products generated for test use only, usually not suited for general use</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>ProductionType</td>
<td><p>Production context for the generation of a product (from the ESA PRIP API specification, ESA-EOPG-EOPGC-IF-3, issue 1.4, sec. 3.2)</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>ON_DEMAND_DEFAULT</td>
<td>The production is the result of an on-demand processing request with default workflow options applied.</td>
</tr>
<tr class="even">
<td>ON_DEMAND_NON_DEFAULT</td>
<td>The production is the result of an on-demand processing request with non-default workflow options applied.</td>
</tr>
<tr class="odd">
<td>SYSTEMATIC</td>
<td>Standard systematic production has been applied.</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>ProductFile</td>
<td><p>The data file and pertinent auxiliary files for a product at a given processing facility. Each product has at most one</p>
<p>* data file representation at each of the processing facilities.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>auxFileNames</td>
<td>String</td>
<td>Names of auxiliary files being part of the product</td>
</tr>
<tr class="even">
<td>checksum</td>
<td>string</td>
<td>Checksum value for the primary product file (computed by MD5 algorithm)</td>
</tr>
<tr class="odd">
<td>checksumTime</td>
<td>Instant</td>
<td>Checksum generation time</td>
</tr>
<tr class="even">
<td>filePath</td>
<td>String</td>
<td>The path to the product files (POSIX file path, S3 bucket etc.)</td>
</tr>
<tr class="odd">
<td>fileSize</td>
<td>long</td>
<td>The size of the primary product file in bytes</td>
</tr>
<tr class="even">
<td>productFileName</td>
<td>String</td>
<td>File name of the main product file</td>
</tr>
<tr class="odd">
<td>storageType</td>
<td>StorageType</td>
<td>Type of the storage location</td>
</tr>
<tr class="even">
<td>zipChecksum</td>
<td>string</td>
<td>The MD5 checksum for the ZIP archive</td>
</tr>
<tr class="odd">
<td>zipChecksumTime</td>
<td>Instant</td>
<td>ZIP archive checksum generation time</td>
</tr>
<tr class="even">
<td>zipFileName</td>
<td>string</td>
<td>The file name of the ZIP archive containing all product and auxiliary files intended for distribution</td>
</tr>
<tr class="odd">
<td>zipFileSize</td>
<td>long</td>
<td>The file size of the ZIP archive in bytes</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>StorageType</td>
<td><p>The available storage types</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>ALLUXIO</td>
<td>Alluxio storage meta-engine</td>
</tr>
<tr class="even">
<td>POSIX</td>
<td>Plain file system storage conforming to the POSIX standard</td>
</tr>
<tr class="odd">
<td>S3</td>
<td>Storage conforming to Amazon Web Services S3 protocol</td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

<span id="_Toc31304606" class="anchor"></span>Table ‎3‑2: Product class,
selection rule and product class detail

Processor Classes, Versions and Configurations
----------------------------------------------

<table>
<thead>
<tr class="header">
<th><strong>Entity (Class)</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>ProcessorClass</td>
<td><p>A type of processor capable of generating products of a specific set of ProductClasses. There can be only one ProcessorClass capable of generating products of any one ProductClass.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>processorName</td>
<td>String</td>
<td>User-defined processor class name (Processor_Name from Generic IPF Interface Specifications, sec. 4.1.3), unique within a mission</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>Processor</td>
<td><p>A specific version of a ProcessorClass. Each permissible combination of a specific Processor with a specific Configuration is modelled as a ConfiguredProcessor. A Processor can consist of multiple tasks (note: for Sentinel-5P only one task per Processor is expected).</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>dockerImage</td>
<td>String</td>
<td>The name of the docker image (without registry address, to be configured externally!)</td>
</tr>
<tr class="even">
<td>dockerRunParameters</td>
<td>Map&lt;String, String&gt;</td>
<td>Parameters to add to the "docker run" command</td>
</tr>
<tr class="odd">
<td>isTest</td>
<td>boolean</td>
<td>Indicates a test version of the processor ("Test" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
</tr>
<tr class="even">
<td>jobOrderVersion</td>
<td>JobOrderVersion</td>
<td>The Job Order file specification version to apply when generating Job Order files</td>
</tr>
<tr class="odd">
<td>maxTime</td>
<td>Integer</td>
<td>Execution time limit in seconds (default 0 means no limit; "Max_Time" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
</tr>
<tr class="even">
<td>minDiskSpace</td>
<td>Integer</td>
<td>Minimum disk space in MB, worst case estimate plus safety margin ("Min_Disk_Space" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
</tr>
<tr class="odd">
<td>processorClass</td>
<td>ProcessorClass</td>
<td>The processor class this processor (version) belongs to</td>
</tr>
<tr class="even">
<td>processorVersion</td>
<td>string</td>
<td>Version identification of the processor executable (Docker image; level 1 "Version" from Generic IPF Interface Specifications, sec. 4.1.3); a "newer" version is denoted by a lexicographically higher version string.</td>
</tr>
<tr class="odd">
<td>sensingTimeFlag</td>
<td>Boolean</td>
<td>Indicates whether the processor uses a sensing time interval as main processing parameter; if "true" a start/stop time is to be inserted into the "Sensing_Time" tag of the Job Order File ("Sensing_Time_flag" from Generic IPF Interface Specifications, sec. 4.1.3; deviating from the specification the default value is "true", because prosEO aims primarily at time-based processing)</td>
</tr>
<tr class="even">
<td>useInputFileTimeIntervals</td>
<td>boolean</td>
<td>Indicates whether for input files in the Job Order file time intervals shall be given (this element is optional in the Job Order file).</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>Task</td>
<td><p>A single, separately adressable execution step of a Processor. Tasks may be flagged as "external", in which case the input data products are forwarded to an external entity for processing, and the output products are retrieved from that external entity. (Level 4 "Task" from Generic IPF Interface Specifications, sec. 4.1.3)</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>breakpointFileNames</td>
<td>String</td>
<td>Intermediate output files for testing/evaluation purposes (level 5 "List_of_Breakpoints" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
</tr>
<tr class="even">
<td>criticalityLevel</td>
<td>Integer</td>
<td>Used in case of Pools composed by more than one task. If a critical task with a criticality level of "n" fails it will cause the kill of all the tasks in the pool having criticality level less than or equal to "n". The tasks with a criticality level higher than "n" will complete their execution before the whole processor is interrupted and marked as "failed". (level 5 "Criticality_Level" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
</tr>
<tr class="odd">
<td>isCritical</td>
<td>Boolean</td>
<td>Indicates whether a failure of the task results in a failure of the whole processor (level 5 "Critical" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
</tr>
<tr class="even">
<td>minMemory</td>
<td>Integer</td>
<td>Minimum memory (RAM) requirement for this task in GiB (used by the Production Planner to request memory resources on a Kubernetes worker node when scheduling a task; if not set, no specific request will be made)</td>
</tr>
<tr class="odd">
<td>numberOfCpus</td>
<td>Integer</td>
<td>The number of CPUs used by the task (level 5 "Number_of_CPUs" from Generic IPF Interface Specifications, sec. 4.1.3; used by the Production Planner to request CPU resources on a Kubernetes worker node when scheduling a job step; if not set, no specific request will be made)</td>
</tr>
<tr class="even">
<td>taskName</td>
<td>String</td>
<td>The task name (unique for the Processor, but no further restrictions; level 5 "Name" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
</tr>
<tr class="odd">
<td>taskVersion</td>
<td>String</td>
<td>A version identifier for the task (level 5 "Version" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>Configuration</td>
<td><p>A specific processor configuration, tied to a specific ConfiguredProcessor object. It mainly consists of a set of configuration files and template information for creating Job Order files for the associated processor.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>configurationVersion</td>
<td>string</td>
<td>Version identification of the configuration environment (level 1 "Version" from Generic IPF Interface Specifications, sec. 4.1.3; but may be different from Processor version); a "newer" version is denoted by a lexicographically higher version string.</td>
</tr>
<tr class="even">
<td>dockerRunParameters</td>
<td>Map&lt;String, String&gt;</td>
<td>Specific parameter for "docker run" valid for this configuration</td>
</tr>
<tr class="odd">
<td>dynProcParameters</td>
<td>Map&lt;String, Parameter&gt;</td>
<td>Dynamic processing parameters, the values denoting default values, which may be changed by the Job Order File generator ("List_of_Dyn_ProcParam" from Generic IPF Interface Specifications, sec. 4.1.3).</td>
</tr>
<tr class="even">
<td>mode</td>
<td>String</td>
<td>The processing mode, for which this configuration is valid; optional attribute, if set, it must match one of the processing modes for the mission. If not set, this configuration is valid for all processing modes; if for any individual planning case both a configuration without a mode and a configuration with a mode matching the requested processing mode exists, the more specific configuration prevails. Note that this does not make the "Processing_Mode" dynamic parameter obsolete: Since this parameter is mission-specific, no generic approach can ensure that it is set properly (or at all).</td>
</tr>
<tr class="odd">
<td>processorClass</td>
<td>ProcessorClass</td>
<td>The processor class this configuration version belongs to</td>
</tr>
<tr class="even">
<td>productQuality</td>
<td>ProductQuality</td>
<td>Indicates the suitability for general use of products generated with this configuration</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>ConfigurationFile</td>
<td><p>A processor configuration file; configuration files must be provided statically to the processor container and will not be stored in the Storage Manager</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>fileName</td>
<td>String</td>
<td>The POSIX file path for the configuration file (TBD: absolute according to IPF Spec or relative to some TBD mount point?; level 3 "File_Name" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
</tr>
<tr class="even">
<td>fileVersion</td>
<td>String</td>
<td>A configuration file version identifier (level 3 "Version" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>InputFile</td>
<td><p>Input files for inclusion in generated Job Order Files; these files will be stored in the Storage Manager and provided from there, if they have the file name type "Physical".</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>fileNames</td>
<td>String</td>
<td>A list of legal and valid filenames</td>
</tr>
<tr class="even">
<td>fileNameType</td>
<td>String</td>
<td>Type of the file names (one of { "Physical", "Logical", "Stem", "Regexp", "Directory" }; Generic IPF Interface Specification, sec. 4.2.3); case-insensitive (will be forwarded to Job Order File as written)</td>
</tr>
<tr class="odd">
<td>fileType</td>
<td>String</td>
<td>File type according to processor-specific ICD or "LOG" (Generic IPF Interface Specification, sec. 4.2.3)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>ConfiguredProcessor</td>
<td><p>A specific version of a Processor combined with a specific Configuration object (i. e. a specific set of configuration data for the given processor version). A ConfiguredProcessor is what must be specified for the generation of the products of a prosEO order.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>enabled</td>
<td>boolean</td>
<td>A job step using this configured processor for the generation of its output product can only be started, if the processor is enabled</td>
</tr>
<tr class="even">
<td>identifier</td>
<td>String</td>
<td>User-defined identifier for this processor configuration (recommended to be derived from ProcessorClass::processorName and the version information of the associated Processor and Configuration objects), unique within the mission</td>
</tr>
<tr class="odd">
<td>uuid</td>
<td>UUID</td>
<td>A universally unique identifier (UUID) for this configured processor to identify it as "workflow" on ESA's ODPRIP API.</td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

<span id="_Toc31304607" class="anchor"></span>Table ‎3‑3: Processor
class, version and configuration class detail

Order Entry and Job Generation
------------------------------

<table>
<thead>
<tr class="header">
<th><strong>Entity (Class)</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>ProcessingOrder</td>
<td><p>A customer order to process a specific set of ProductClasses for a specific period of time using a specific set of ConfiguredProcessors. An order may have properties like a product quality indicator (test vs operational), specific product delivery endpoints, specific (potentially mission-dependent) product generation attributes (e. g. a Copernicus collection number) etc.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>executionTime</td>
<td>Instant</td>
<td>Expected execution time (optional, used for scheduling)</td>
</tr>
<tr class="even">
<td>hasFailedJobSteps</td>
<td>Boolean</td>
<td>Indicates whether at least one of the job steps for this order is in state FAILED</td>
</tr>
<tr class="odd">
<td>identifier</td>
<td>String</td>
<td>User-defined order identifier (unique within the mission)</td>
</tr>
<tr class="even">
<td>orderState</td>
<td>OrderState</td>
<td>State of the processing order</td>
</tr>
<tr class="odd">
<td>outputParameters</td>
<td>Parameter</td>
<td><p>Parameters to set for the generated products.</p>
<p>Note: For Sentinel-5P at least the parameters "copernicusCollection" and "revision" are required</p></td>
</tr>
<tr class="even">
<td>processingMode</td>
<td>String</td>
<td>The processing mode to run the processor(s) in (one of the modes specified for the mission)</td>
</tr>
<tr class="odd">
<td>productionType</td>
<td>ProductionType</td>
<td>Production type context, in which the order is running</td>
</tr>
<tr class="even">
<td>productRetentionPeriod</td>
<td>Duration</td>
<td>Period between product generation time and product eviction time for all products generated by job steps of this processing order (not just those of the output product classes). If the eviction period is not set, it will be taken from the mission default value; if that is not present either, no eviction time will be computed for the products.</td>
</tr>
<tr class="odd">
<td>sliceDuration</td>
<td>Duration</td>
<td>Duration of a time slice for slicing type TIME_SLICE</td>
</tr>
<tr class="even">
<td>sliceOverlap</td>
<td>Duration</td>
<td>Overlap between adjacent time slices, half of the overlap is added at each end of the slice time interval.</td>
</tr>
<tr class="odd">
<td>slicingType</td>
<td>OrderSlicingType</td>
<td>Method for slicing the orbit time interval into jobs for product generation</td>
</tr>
<tr class="even">
<td>startTime</td>
<td>Instant</td>
<td>The start time of the time interval to process. If a range of orbit numbers is given, this time is set to the earliest start time of the selected orbits.</td>
</tr>
<tr class="odd">
<td>stopTime</td>
<td>Instant</td>
<td>The end time of the time interval to process. If a range of orbit numbers is given, this time is set to the latest stop time of the selected orbits.</td>
</tr>
<tr class="even">
<td>uuid</td>
<td>UUID</td>
<td>The universally unique identifier (UUID) for this order</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>InputFilter</td>
<td><p>Filter conditions to apply to an input product of a specific product class in addition to filter conditions contained in the applicable selection rule</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>filterConditions</td>
<td>Parameter</td>
<td>Input filter conditions consisting of a key (a product attribute or parameter name) and a value, which must be matched</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>ClassOutputParameter</td>
<td><p>Set of parameters to apply to a generated product of the referenced product class replacing the general output parameters</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>outputParameters</td>
<td>Parameter</td>
<td>Output parameters consisting of a key (attribute or parameter name) and a value to set on a generated product</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>OrderState</td>
<td><p>Possible states for a processing order; recommended state transitions:</p>
<p>INITIAL -&gt; APPROVED: Customer approved order parameters and/or committed budget</p>
<p>APPROVED -&gt; PLANNED: Jobs for the processing order have been generated</p>
<p>APPROVED/PLANNED -&gt; INITIAL: Reset order to initial state, deleting all existing jobs and job steps</p>
<p>PLANNED -&gt; RELEASED: The order is released for running as planned</p>
<p>RELEASED -&gt; RUNNING: The first jobs have started, further jobs can be started</p>
<p>RUNNING -&gt; SUSPENDING: Order execution halted, no further jobs will be started (started jobs will be completed, if they are not halted themselves)</p>
<p>SUSPENDING -&gt; PLANNED: All jobs for the order are either completed or halted (after suspending the order)</p>
<p>RUNNING -&gt; COMPLETED: All jobs have been completed successfully</p>
<p>RUNNING -&gt; FAILED: All jobs have been completed, but at least one of them failed</p>
<p>PLANNED -&gt; FAILED: The order was cancelled by the operator</p>
<p>COMPLETED/FAILED -&gt;; CLOSED: Delivery/failure has been acknowledged by customer and/or order fee has been paid</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>APPROVED</td>
<td>The order parameters have been approved by the customer</td>
</tr>
<tr class="even">
<td>CLOSED</td>
<td>The operator has acknowledged (successful or unsuccessful) order completion by closing it</td>
</tr>
<tr class="odd">
<td>COMPLETED</td>
<td>All job steps for the order have been completed successfully</td>
</tr>
<tr class="even">
<td>FAILED</td>
<td>All job steps of the order are finished, but at least one job step has failed, or the order has been cancelled.</td>
</tr>
<tr class="odd">
<td>INITIAL</td>
<td>The order has been created (or reset) and is open for modification.</td>
</tr>
<tr class="even">
<td>PLANNED</td>
<td>The order has been planned by the Production Planner</td>
</tr>
<tr class="odd">
<td>RELEASED</td>
<td>The planning result for the order has been approved by the prosEO operator</td>
</tr>
<tr class="even">
<td>RUNNING</td>
<td>The first job step for the order has started execution</td>
</tr>
<tr class="odd">
<td>SUSPENDING</td>
<td>A "suspend" command was issued on the order, but there are still job steps running</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td></td>
<td><img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/OrderStateStateMachineDiagram.png" title="OrderState State Machine Diagram" width="718" height="540" /></td>
</tr>
<tr class="even">
<td>OrderSlicingType</td>
<td><p>Possible methods for partitioning the order time period into individual job time periods for product generation</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>CALENDAR_DAY</td>
<td>Create jobs by calendar day (in such a way that the first job starts no later than the beginning of the order time interval and the last job ends no earlier than the end of the time interval)</td>
</tr>
<tr class="even">
<td>CALENDAR_MONTH</td>
<td>Create jobs by calendar month (in such a way that the first job starts no later than the beginning of the order time interval and the last job ends no earlier than the end of the time interval)</td>
</tr>
<tr class="odd">
<td>CALENDAR_YEAR</td>
<td>Create jobs by calendar year (in such a way that the first job starts no later than the beginning of the order time interval and the last job ends no earlier than the end of the time interval)</td>
</tr>
<tr class="even">
<td>NONE</td>
<td>Do not attempt to create slices, but create a single job spanning exactly the time interval from startTime to stopTime.</td>
</tr>
<tr class="odd">
<td>ORBIT</td>
<td>Create jobs by orbit (preferably a list of orbits is then given for the order, if no such lists exists, generate jobs orbit-wise so that the time interval is fully covered, i. e. with the first orbit starting no later than the beginning of the time interval and the last orbit ending no earlier than the end of the time interval; jobs will be linked to their respective orbits)</td>
</tr>
<tr class="even">
<td>TIME_SLICE</td>
<td>Create jobs in fixed time slices, starting with the start time of the order time interval and ending no earlier than the end of the time interval</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>Job</td>
<td><p>A collection of job steps required to fulfil an order for a specific period of time (e. g. one orbit).</p>
<p>Note: As a future extension a selection by geographical area in addition to or instead of a period of time is envisioned.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>hasFailedJobSteps</td>
<td>Boolean</td>
<td>Indicates whether at least one of the job steps for this job is in state FAILED</td>
</tr>
<tr class="even">
<td>jobState</td>
<td>JobState</td>
<td>Status of the whole job; jobs in status INITIAL or ON_HOLD need to be released to reach status STARTED, jobs in status STARTED can be set to ON_HOLD, meaning that all qualifying dependent job steps are returned to status INITIAL (i. e. except those in status RUNNING, COMPLETED and FAILED).</td>
</tr>
<tr class="odd">
<td>priority</td>
<td>Integer</td>
<td>A processing priority (lower numbers indicate lower priority, higher numbers higher priority; the default value is 0).</td>
</tr>
<tr class="even">
<td>startTime</td>
<td>Instant</td>
<td>The start time of the time interval, for which products shall be generated. If the job is orbit-related, this time is copied from the start time of the orbit.</td>
</tr>
<tr class="odd">
<td>stopTime</td>
<td>Instant</td>
<td>The end time of the time interval, for which products shall be generated. If the job is orbit-related, this time is copied from the stopt time of the orbit.</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>JobState</td>
<td><p>Enumeration describing possible job states.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>COMPLETED</td>
<td>All job steps of this job terminated successfully</td>
</tr>
<tr class="even">
<td>FAILED</td>
<td>All job steps of this jobs terminated, but at least one job step failed</td>
</tr>
<tr class="odd">
<td>INITIAL</td>
<td>The job has been created, but the associated order has not yet been released</td>
</tr>
<tr class="even">
<td>ON_HOLD</td>
<td>The associated order has been suspended, and no new job steps may be started (job steps already running will finish, unless they are cancelled manually)</td>
</tr>
<tr class="odd">
<td>RELEASED</td>
<td>The order associated with this job has been released, and its job steps may start running</td>
</tr>
<tr class="even">
<td>STARTED</td>
<td>At least one job step of this job has started execution</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td></td>
<td><img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/JobStateStateMachineDiagram.png" title="JobState State Machine Diagram" width="668" height="417" /></td>
</tr>
<tr class="even">
<td>JobStep</td>
<td><p>A single processor execution to produce a defined output product based on a defined set of required input product (modelled as ProductQuery objects). A JobStep can be executed as soon as all its ProductQuerys are satisfied.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>jobOrderFilename</td>
<td>String</td>
<td>The filename of the Job Order file in the associated processing facility</td>
</tr>
<tr class="even">
<td>jobStepState</td>
<td>JobStepState</td>
<td>The currenet status of the job step; job steps in status INITIAL need to be released to advance to WAITING_INPUT status, job steps in status WAITING_INPUT and READY can be returned to INITIAL status. All other status transitions are automatic depending on processing progress.</td>
</tr>
<tr class="odd">
<td>outputParameters</td>
<td>Parameter</td>
<td>Additional parameters to set in the output product (derived from processing order)</td>
</tr>
<tr class="even">
<td>processingCompletionTime</td>
<td>Instant</td>
<td>The completion time of the processing job</td>
</tr>
<tr class="odd">
<td>processingMode</td>
<td>String</td>
<td>The processing mode to run the processor(s) in (one of the modes specified for the mission)</td>
</tr>
<tr class="even">
<td>processingStartTime</td>
<td>Instant</td>
<td>The start time of the processing job</td>
</tr>
<tr class="odd">
<td>processingStdErr</td>
<td>String</td>
<td>The standard error output of the processing job</td>
</tr>
<tr class="even">
<td>processingStdOut</td>
<td>String</td>
<td>The standard output of the processing job</td>
</tr>
<tr class="odd">
<td>stderrLogLevel</td>
<td>StdLogLevel</td>
<td>Logging level for the processor’s error output.</td>
</tr>
<tr class="even">
<td>stdoutLogLevel</td>
<td>StdLogLevel</td>
<td>Logging level for the processor’s standard output.</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>JobStepState</td>
<td><p>The possible processing states for a job step</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>COMPLETED</td>
<td>The job step completed successfully</td>
</tr>
<tr class="even">
<td>FAILED</td>
<td>The job step terminated unsuccessfully or has been cancelled</td>
</tr>
<tr class="odd">
<td>INITIAL</td>
<td>The job step has been created, but the associated order has not yet been released</td>
</tr>
<tr class="even">
<td>READY</td>
<td>The job step is ready for execution and can be forwarded to a processing facility</td>
</tr>
<tr class="odd">
<td>RUNNING</td>
<td>The job step has started execution on some processing facility</td>
</tr>
<tr class="even">
<td>WAITING_INPUT</td>
<td>The order associated with this job step has been released, but the expected input for the job step as defined by its product queries is not yet available</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td></td>
<td><img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/JobStepStateStateMachineDiagram.png" title="JobStepState State Machine Diagram" width="771" height="519" /></td>
</tr>
<tr class="odd">
<td>ProductQuery</td>
<td><p>A ProductQuery models the need of a JobStep to use a Product of a certain ProductClass for a specific time period. The time period can be defined by conditions, and a Product is said to satisfy a ProductQuery, if it matches the given conditions. A JobStep can be executed as soon as all its ProductQuerys are satisfied.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>filterConditions</td>
<td>Map&lt;String, Parameter&gt;</td>
<td>Additional filter conditions to apply to the selected products (derived from processing order)</td>
</tr>
<tr class="even">
<td>isSatisfied</td>
<td>boolean</td>
<td>Indicates whether this query is fully satisfied by the satisfying products.</td>
</tr>
<tr class="odd">
<td>jpqlQueryCondition</td>
<td>String</td>
<td>The product query as a JPQL (Java Persistence Query Language) query condition (if set, sqlQueryCondition must not be set)</td>
</tr>
<tr class="even">
<td>requestedProductClass</td>
<td>ProductClass</td>
<td>The product class requested by the selection rule</td>
</tr>
<tr class="odd">
<td>sqlQueryCondition</td>
<td>String</td>
<td>The product query as a native SQL query condition (if set, jpqlQueryCondition must not be set)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>ProcessingFacility</td>
<td><p>A processing facility for running prosEO jobs and storing prosEO product files, e. g. at a cloud service provider.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>defaultStorageType</td>
<td>StorageType</td>
<td>The default storage type (S3, POSIX, ...) to use in this facility.</td>
</tr>
<tr class="even">
<td>description</td>
<td>String</td>
<td>A short description of the processing facility</td>
</tr>
<tr class="odd">
<td>facilityState</td>
<td>FacilityState</td>
<td>The run state the facility currently is in</td>
</tr>
<tr class="even">
<td>localStorageManagerUrl</td>
<td>string</td>
<td>URL of the locally accessible Storage Manager instance on a specific processing node (to be used by the Processing Engine).</td>
</tr>
<tr class="odd">
<td>maxJobsPerNode</td>
<td>Integer</td>
<td>Maximum number of jobs, which may on average be scheduled per processing node on this processing facility (on a Kubernetes cluster with n worker nodes the Production Planner will never schedule more than n * maxJobsPerNode job steps).</td>
</tr>
<tr class="even">
<td>name</td>
<td>String</td>
<td>The facility name (unique key)</td>
</tr>
<tr class="odd">
<td>processingEngineToken</td>
<td>string</td>
<td>Authentication token for connecting to this facility's processing engine (Kubernetes instance)</td>
</tr>
<tr class="even">
<td>processingEngineUrl</td>
<td>String</td>
<td>The URL to access this facility's processing engine (Kubernetes instance)</td>
</tr>
<tr class="odd">
<td>storageManagerPassword</td>
<td>string</td>
<td>Password for connecting to the Storage Manager (locally and from external services)</td>
</tr>
<tr class="even">
<td>storageManagerUrl</td>
<td>String</td>
<td>The URL to access this facility's storage manager</td>
</tr>
<tr class="odd">
<td>storageManagerUser</td>
<td>string</td>
<td>User name for connecting to the Storage Manager (locally and from external services)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>FacilityState</td>
<td><p>For the user as well as for planning and product access purposes it is important to know, whether a processing facility is operational or not. To this end the enumeration FacilityState provides the following values:</p>
<ul>
<li><p>DISABLED</p></li>
<li><p>STOPPED</p></li>
<li><p>STARTING</p></li>
<li><p>RUNNING</p></li>
<li><p>STOPPING</p></li>
</ul>
<p>Allowed state transitions are DISABLED &lt;--&gt; STOPPED --&gt; STARTING --&gt; RUNNING --&gt; STOPPING --&gt; STOPPED.</p>
<p>Justification: Processing facilities may be taken down for maintenance, and processing facilities may be defined before they actually become available in the Cloud. Introducing a facility state prevents failing requests to unavailable facilities and creates transparency for the user.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>DISABLED</td>
<td>The processing facility must not be used. All requests concerning a facility in this state shall return the HTTP code 400 (Bad Request)</td>
</tr>
<tr class="even">
<td>RUNNING</td>
<td>The processing facility is fully available. All requests are allowed.</td>
</tr>
<tr class="odd">
<td>STARTING</td>
<td>The processing facility is in the run-up process. The facility is available for order planning, job step starting may be initiated, but may time out, all other requests shall return the HTTP code 503 (Temporarily Unavailable) either immediately or after a reasonable time out period.</td>
</tr>
<tr class="even">
<td>STOPPED</td>
<td>The processing facility is temporarily halted. The facility is available for order planning, but no job steps shall be started, and requests for product ingestion or download shall return the HTTP code 503 (Temporarily Unavailable) immediately.</td>
</tr>
<tr class="odd">
<td>STOPPING</td>
<td>The processing facility is in the process of being stopped. No new job steps shall be started, but running job steps are allowed to finish and can be queried. All other requests shall return the HTTP code 503 (Temporarily Unavailable) immediately.</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td></td>
<td><img src="media/image16.png" title="FacilityState State Machine Diagram" style="width:4.79845in;height:2.77204in" /></td>
</tr>
</tbody>
</table>

<span id="_Toc31304608" class="anchor"></span>Table ‎3‑4: Order entry
and job generation class detail

User Management
---------------

<table>
<thead>
<tr class="header">
<th><strong>Entity (Class)</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>User</td>
<td><p>A prosEO user (actually the user's credentials).</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>enabled</td>
<td>boolean</td>
<td>Flag indicating whether the user account is enabled.</td>
</tr>
<tr class="even">
<td>expirationDate</td>
<td>Date</td>
<td>The expiration date for the user account</td>
</tr>
<tr class="odd">
<td>password</td>
<td>string</td>
<td>The user's password (BCrypt encoded).</td>
</tr>
<tr class="even">
<td>passwordExpirationDate</td>
<td>Date</td>
<td>The expiration date of the password</td>
</tr>
<tr class="odd">
<td>quota</td>
<td>Quota</td>
<td>Data download quota for this user (if not set, no quota applies)</td>
</tr>
<tr class="even">
<td>username</td>
<td>string</td>
<td>The (unique) user name, consisting of the mission code, a hyphen ("-") and the actual user name (which is intended to be used across missions).</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>Authority</td>
<td><p>An authority (also called a "privilege") is an atomic entitlement for a user to access a prosEO method or domain object.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>authority</td>
<td>string</td>
<td>The authority identifier (may be prefixed by "ROLE_" to indicate a user role, or by other common prefixes). An authority identifier may occur at most once for each user.</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>Group</td>
<td><p>A group of users</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>groupName</td>
<td>string</td>
<td>The (unique) name of the group, consisting of the mission code, a hyphen ("-") and the actual group name (which may be used across missions to denote equivalent functional groups).</td>
</tr>
<tr class="even">
<td>id</td>
<td>long</td>
<td>Database generated ID value for the group.</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>GroupAuthority</td>
<td><p>A group authority (also called a "privilege") is an atomic entitlement for a group of users to access a prosEO method or domain object.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>authority</td>
<td>string</td>
<td>The identifier of the authority. A group authority may occur at most once for each group.</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>UserRole</td>
<td><p>Low-level user roles, which can be bundled for user groups.</p>
<p>In Spring Security, the user role values are prefixed with "ROLE_" to create authority strings for the Authority and GroupAuthority classes.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>CLI_USER</td>
<td>User with command line access</td>
</tr>
<tr class="even">
<td>CONFIGURATION_MGR</td>
<td>Create, update and delete access to configurations and configured processors</td>
</tr>
<tr class="odd">
<td>FACILITY_MGR</td>
<td>Create, update and delete access to processing facilities</td>
</tr>
<tr class="even">
<td>FACILITY_MONITOR</td>
<td>Read access to facility monitoring data</td>
</tr>
<tr class="odd">
<td>FACILITY_READER</td>
<td>Read access to processing facilities</td>
</tr>
<tr class="even">
<td>GUI_USER</td>
<td>User with GUI access</td>
</tr>
<tr class="odd">
<td>JOBSTEP_PROCESSOR</td>
<td>Notify of job step completion</td>
</tr>
<tr class="even">
<td>MISSION_MGR</td>
<td>Update access to missions, spacecrafts and orbits</td>
</tr>
<tr class="odd">
<td>MISSION_READER</td>
<td>Read access to missions, spacecrafts and orbits</td>
</tr>
<tr class="even">
<td>ORDER_APPROVER</td>
<td>Approve orders</td>
</tr>
<tr class="odd">
<td>ORDER_MGR</td>
<td>Create, update, close and delete orders</td>
</tr>
<tr class="even">
<td>ORDER_MONITOR</td>
<td>Read access to order monitoring data</td>
</tr>
<tr class="odd">
<td>ORDER_PLANNER</td>
<td>Plan, release, suspend, cancel and retry orders, jobs and job steps</td>
</tr>
<tr class="even">
<td>ORDER_READER</td>
<td>Read access to processing order, jobs and job steps</td>
</tr>
<tr class="odd">
<td>PRIP_USER</td>
<td>User with PRIP API access</td>
</tr>
<tr class="even">
<td>PROCESSOR_READER</td>
<td>Read access to processor classes, processors, configurations, configured processors and any sub-objects of them</td>
</tr>
<tr class="odd">
<td>PROCESSORCLASS_MGR</td>
<td>Create, update and delete access to processor classes, processors and tasks</td>
</tr>
<tr class="even">
<td>PRODUCT_GENERATOR</td>
<td>Upload products from internal source</td>
</tr>
<tr class="odd">
<td>PRODUCT_INGESTOR</td>
<td>Upload products from external source</td>
</tr>
<tr class="even">
<td>PRODUCT_MGR</td>
<td>Update and delete products and product files</td>
</tr>
<tr class="odd">
<td>PRODUCT_READER</td>
<td>Query and download public products</td>
</tr>
<tr class="even">
<td>PRODUCT_READER_ALL</td>
<td>Query and download all products</td>
</tr>
<tr class="odd">
<td>PRODUCT_READER_RESTRICTED</td>
<td>Query and download public and restricted products</td>
</tr>
<tr class="even">
<td>PRODUCTCLASS_MGR</td>
<td>Create, update and delete access to product classes and selection rules</td>
</tr>
<tr class="odd">
<td>PRODUCTCLASS_READER</td>
<td>Read access to product classes and selection rules</td>
</tr>
<tr class="even">
<td>ROOT</td>
<td>Root user, intended for mission creation/deletion and for creating the first user of a mission</td>
</tr>
<tr class="odd">
<td>USERMGR</td>
<td>A user role intended for managing users and groups and assigning authorities to them</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>Quota</td>
<td><p>Monthly data volume granted to and actually used by a user</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Type</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>assigned</td>
<td>Long</td>
<td>Monthly data volume allowance in Bytes</td>
</tr>
<tr class="even">
<td>lastAccessDate</td>
<td>Date</td>
<td>Date of last recorded access (determines calendar month, for which the "used" volume count is valid)</td>
</tr>
<tr class="odd">
<td>used</td>
<td>Long</td>
<td>Data volume in Bytes used in the last recorded calendar month (will be reset, when an access in another calendar month than recorded in "lastAccessDate" happens)</td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

<span id="_Toc31304609" class="anchor"></span>Table ‎3‑5: User
management class detail

