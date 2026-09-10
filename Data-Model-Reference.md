Table of Content
----------------

[Data Model Overview](#data-model-overview)
1. [General Approach](#general-approach)
2. [Data Model Aspects](#data-model-aspects)

[Class Descriptions](#class-descriptions)
1. [General Classes](#general-classes)
2. [Mission Configuration](#mission-configuration)
3. [Product Classes, Selection Rules Table of Content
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
6. [Automatic Order Generation](#automatic-order-generation)
7. [User Management](#user-management)
8. [Logging and History Recording](#logging-and-history-recording)

Last updated: 2026-09-09 (document version 2.0, valid for prosEO V2.2.0)and Products](#product-classes-selection-rules-and-products)
4. [Processor Classes, Versions and Configurations](#processor-classes-versions-and-configurations)
5. [Order Entry and Job Generation](#order-entry-and-job-generation)
6. [Automatic Order Generation](#automatic-order-generation)
7. [User Management](#user-management)
8. [Logging and History Recording](#logging-and-history-recording)

Last updated: 2026-09-09 (document version 2.0, valid for prosEO V2.2.0)

 

Data Model Overview
===================

General Approach
----------------

The prosEO Metadata Database holds all knowledge about products,
processors, processor configurations, orders and jobs in the processing
system. An overview diagram is given in Figure ‎2‑1 below.

<img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/prosEOMetadataDatabase.png" title="prosEO Metadata Database" style="width:6.4702in;height:5.01324in" />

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
<td>A collection of job steps required to fulfil an order for a specific period of time (e. g. one orbit).<br />
Note: As a future extension a selection by geographical area in addition to or instead of a period of time is envisioned.</td>
</tr>
<tr class="even">
<td>JobStep</td>
<td>A single processor execution to produce a defined output product based on a defined set of required input product (modelled as ProductQuery objects). A JobStep can be executed as soon as all its ProductQuerys are satisfied.</td>
</tr>
<tr class="odd">
<td>Orbit</td>
<td>The description of an orbit identified by its start and stop times (e. g. the "spacecraft midnight" events of the Sentinel-5P satellite). There must be no time gap between subsequent orbits of the same spacecraft.<br />
<br />
Orbit times (and all derived times in prosEO) are given in UTC-STS (leap seconds spread evenly over the last 1000 seconds of the day) and to a microsecond precision. The public static variable orbitTimeFormatter gives a standard format for parsing and formatting orbit times.</td>
</tr>
<tr class="even">
<td>OrderTrigger</td>
<td>Base class for all order generation triggers</td>
</tr>
<tr class="odd">
<td>PersistentObject</td>
<td>The root class of all persistent objects. It provides an ID, a version and a set of mission-specific parameters for the object.</td>
</tr>
<tr class="even">
<td>ProcessingOrder</td>
<td>A customer order to process a specific set of ProductClasses for a specific period of time using a specific set of ConfiguredProcessors. An order may have properties like a product quality indicator (test vs operational), specific product delivery endpoints, specific (potentially mission-dependent) product generation attributes (e. g. a Copernicus collection number) etc.</td>
</tr>
<tr class="odd">
<td>Processor</td>
<td>A specific version of a ProcessorClass. Each permissible combination of a specific Processor with a specific Configuration is modelled as a ConfiguredProcessor. A Processor can consist of multiple tasks (note: for Sentinel-5P only one task per Processor is expected).</td>
</tr>
<tr class="even">
<td>ProcessorClass</td>
<td>A type of processor capable of generating products of a specific set of ProductClasses. There can be only one ProcessorClass capable of generating products of any one ProductClass.</td>
</tr>
<tr class="odd">
<td>Product</td>
<td>An instantiation of a ProductClass for a specific period of time (e. g. one orbit) and of a specific version. It is allowed to generate multiple products for the same ProductClass and time period, since equality of products is defined based on their attribute values.<br />
<br />
Products are considered equal if either of the following alternatives holds:<br />
The database IDs are equal (inherited from PersistentObject)<br />
The UUIDs are equal or at least one of the UUIDs is null (i.e. they do not have different UUIDs)<br />
All of the following attributes are equal:<br />
Product class<br />
Configured processor<br />
Sensing start/stop times<br />
Processing mode<br />
File class<br />
Product quality<br />
Production type<br />
All product parameters present in both products (additional parameters on either product will be ignored)<br />
Note that the generation time is not considered relevant for product equality, because two processings with the same set of attributes as listed above are expected to produce the same output.<br />
<br />
If a product is associated to an orbit, its validity period may still differ from the orbit times, but its validity end time must not extend further than into the following orbit (e. g. a near-realtime time slice beginning in one orbit, but also including some data from the subsequent orbit).</td>
</tr>
<tr class="even">
<td>ProductClass</td>
<td>A class of products pertaining to a specific Mission, e. g. the L2_O3 products of Sentinel-5P. A ProductClass can describe final (deliverable) products as well as intermediate products. For a ProductClass its dependency on base products can be described using SelectionRules. A ProductClass may be composed of other product classes (e. g. the S5P NPP products consist of three separate single-band NPP sub-products), unless it it used as a source product class in any selection rule.</td>
</tr>
<tr class="odd">
<td>ProductQuery</td>
<td>A ProductQuery models the need of a JobStep to use a Product of a certain ProductClass for a specific time period. The time period can be defined by conditions, and a Product is said to satisfy a ProductQuery, if it matches the given conditions. A JobStep can be executed as soon as all its ProductQuerys are satisfied.</td>
</tr>
<tr class="even">
<td>SimplePolicy</td>
<td>A product retrieval policy consisting of a retrieval mode and a time interval with delta times as defined in Annex B of ESA's Generic IPF Interface Specifications.<br />
Note: As a future extension selection policies based on spatial coverage are envisioned.</td>
</tr>
<tr class="odd">
<td>SimpleSelectionRule</td>
<td>A rule defining the required input ProductTypes for a certain output ProductType using an ordered list of SelectionPolicys. When selecting applicable Products for a JobStep the matching SelectionPolicy defines whether a Product satisfies a ProductQuery. Simple Selection Rules may be restricted to be applicable for only a well-defined set of Configured Processors.</td>
</tr>
<tr class="even">
<td>Task</td>
<td>A single, separately adressable execution step of a Processor. Tasks may be flagged as "external", in which case the input data products are forwarded to an external entity for processing, and the output products are retrieved from that external entity. (Level 4 "Task" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
</tr>
<tr class="odd">
<td>Workflow</td>
<td>A Workflow is a template for a processing order. The class supports on-demand processing using ESA's ODPRIP interface. It allows to select a suitable ConfiguredProcessor based on a given input product type (and possibly also an output product type). Within a given mission, the combination of workflow name and version must be unique.<br />
<br />
This class must not be confused with the generic concept of a "workflow" in the sense of chained processing steps, since such a concept does not exist in prosEO. The class name is derived from ESA's On-Demand Production Interface Delivery Point (ODPRIP) API.</td>
</tr>
</tbody>
</table>

<span id="_Toc239848966" class="anchor"></span>Table ‎2‑1: Metadata
database classes

The processing system is capable to serve multiple missions. Therefore,
a mission metadata model has been designed for the configuration of
individual missions operating one or more spacecrafts each:

<img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/ConfigurationData.png" title="Configuration Data" style="width:5.68874in;height:4.81457in" />

<span id="_Toc239848956" class="anchor"></span>Figure ‎2‑2: Data model
extension for multi-mission configuration

The table below details the classes for the multi-mission configuration
extension:

<table>
<thead>
<tr class="header">
<th><strong>Entity (Class)</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>ArchiveType</td>
<td>Interface protocol to use for a Product Archive</td>
</tr>
<tr class="even">
<td>Mission</td>
<td>An Earth Observation mission (currently only Sentinel-5P).</td>
</tr>
<tr class="odd">
<td>Orbit</td>
<td>The description of an orbit identified by its start and stop times (e. g. the "spacecraft midnight" events of the Sentinel-5P satellite). There must be no time gap between subsequent orbits of the same spacecraft.<br />
<br />
Orbit times (and all derived times in prosEO) are given in UTC-STS (leap seconds spread evenly over the last 1000 seconds of the day) and to a microsecond precision. The public static variable orbitTimeFormatter gives a standard format for parsing and formatting orbit times.</td>
</tr>
<tr class="even">
<td>Payload</td>
<td>The payload of a spacecraft, e. g. the TROPOMI instrument of Sentinel-5P. A spacecraft may have multiple payloads.</td>
</tr>
<tr class="odd">
<td>ProcessingOrder</td>
<td>A customer order to process a specific set of ProductClasses for a specific period of time using a specific set of ConfiguredProcessors. An order may have properties like a product quality indicator (test vs operational), specific product delivery endpoints, specific (potentially mission-dependent) product generation attributes (e. g. a Copernicus collection number) etc.</td>
</tr>
<tr class="even">
<td>ProcessorClass</td>
<td>A type of processor capable of generating products of a specific set of ProductClasses. There can be only one ProcessorClass capable of generating products of any one ProductClass.</td>
</tr>
<tr class="odd">
<td>ProductArchive</td>
<td>Available archive locations for input products or auxiliary files. Product archives are by design mission-neutral, but the credentials may actually restrict an archive to a specific mission. In such a case, if the same endpoint shall be used for multiple missions, the product archives must be differentiated in their short codes.</td>
</tr>
<tr class="even">
<td>ProductClass</td>
<td>A class of products pertaining to a specific Mission, e. g. the L2_O3 products of Sentinel-5P. A ProductClass can describe final (deliverable) products as well as intermediate products. For a ProductClass its dependency on base products can be described using SelectionRules. A ProductClass may be composed of other product classes (e. g. the S5P NPP products consist of three separate single-band NPP sub-products), unless it it used as a source product class in any selection rule.</td>
</tr>
<tr class="odd">
<td>Spacecraft</td>
<td>A spacecraft used for a specific Mission. A Mission may operate more than one spacecraft.</td>
</tr>
</tbody>
</table>

<span id="_Toc239848967" class="anchor"></span>Table ‎2‑2: Multi-mission
configuration classes

Data Model Aspects
------------------

Several aspects of the data model are shown in greater detail in the
following diagrams.

<img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/DetailedDesignProduct.png" title="Detailed Design Product" style="width:6.4702in;height:4.74834in" />

<span id="_Toc239848957" class="anchor"></span>Figure ‎2‑3: Data model
for product classes and products

<img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/DetailedDesignProcessor.png" title="Detailed Design Processor" style="width:6.4702in;height:6.39735in" />

<span id="_Toc239848958" class="anchor"></span>Figure ‎2‑4: Data model
for processor classes, processors and configurations

<img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/DetailedDesignOrder.png" title="Detailed Design Order" style="width:6.4702in;height:4.66887in" />

<span id="_Toc239848959" class="anchor"></span>Figure ‎2‑5: Data model
for order entry and job generation

<img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/OrderGeneration.png" title="Order Generation" style="width:6.47682in;height:4.70861in" alt="Class structure for the automatic generation of processing orders in a systematic production scenario." />

<span id="_Toc239848960" class="anchor"></span>Figure ‎2‑6: Data model
for order generation

<img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/DetailedDesignUserMgmt.png" title="Detailed Design User Mgmt" style="width:4.13245in;height:3.17881in" />

<span id="_Toc239848961" class="anchor"></span>Figure ‎2‑7: Data model
for user management

<img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/LoggingAndHistoryClasses.png" title="Logging and History Classes" style="width:6.4702in;height:3.08609in" />

<span id="_Toc239848962" class="anchor"></span>Figure ‎2‑8: Data model
for logging and processing history recording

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
<td><p>This class allows to add mission-specific parameters to any persistent object. A parameter consists of a type (of the enum ParameterType) and a value with a class that corresponds to the type.<br />
Example: Parameters for S5P include "collectionNumber", "revision" etc.</p>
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
<td>parameterClob</td>
<td>String</td>
<td>A string parameter value of more than 255 characters (takes precedence over any value in the parameterValue attribute).</td>
</tr>
<tr class="even">
<td>parameterName</td>
<td>String</td>
<td>The parameter name</td>
</tr>
<tr class="odd">
<td>parameterType</td>
<td>ParameterType</td>
<td>The type of the parameter</td>
</tr>
<tr class="even">
<td>parameterValue</td>
<td>Object</td>
<td>The parameter value (unless it is a string of more than 255 characters, in which case the parameter value is stored in parameterClob).</td>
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
<td>INSTANT</td>
<td>A point in time (Java Instant)</td>
</tr>
<tr class="even">
<td>INTEGER</td>
<td>An integer number</td>
</tr>
<tr class="odd">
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
<td>Allowed file classes for this mission (Ground Segment File Format Standard, sec. 4.1.2)</td>
</tr>
<tr class="odd">
<td>name</td>
<td>String</td>
<td>The mission name (e. g. Sentinel-5 Precursor)</td>
</tr>
<tr class="even">
<td>orderRetentionPeriod</td>
<td>Duration</td>
<td>The default period of time for keeping orders after their completion. If not set for the mission, automatic order deletion will not take place. If set, must not be greater than productRetentionPeriod, otherwise products cannot be deleted, when reaching their eviction time. Order deletion will only take place for orders with productionType SYSTEMATIC_PRODUCTION.</td>
</tr>
<tr class="odd">
<td>processingCentre</td>
<td>String</td>
<td>An identifying string for the processing centre (organisation) operating this prosEO instance according to mission-specific conventions</td>
</tr>
<tr class="even">
<td>processingModes</td>
<td>String</td>
<td>Processing mode tags as agreed for this mission (level 7 "Mode" from Generic IPF Interface Specifications, sec. 4.1.3).<br />
<br />
The tag names can be chosen according to the processing operational needs and configuration. Examples of name operationally used in existing Processing Facilities are herewith provided:<br />
<br />
NRT: near real time orders<br />
SYSTEMA TIC: routine production orders<br />
REPROCESSING: Batch reprocessing (with new auxiliary files) of previously executed orders<br />
SUBS: “slice” orders, that is, orders dedicated to extract a sub- portion from a previously generate product</td>
</tr>
<tr class="odd">
<td>productFileTemplate</td>
<td>String</td>
<td>Template for the generation of product files, indicating variable parts using Spring Expression Language, e. g. "S5P_${fileClass}_${productClass.missionType}_${T(java.time.format.DateTimeFormatter).ofPattern(\"uuuuMMdd'T'HHmmss\").withZone(T(java.time.ZoneId).of(\"UTC\")).format(sensingStartTime)}_${T(java.time.format.DateTimeFormatter).ofPattern(\"uuuuMMdd'T'HHmmss\").withZone(T(java.time.ZoneId).of(\"UTC\")).format(sensingStopTime)}_${(new java.text.DecimalFormat(\"00000\")).format(orbit.orbitNumber)}_${parameters.get(\"copernicusCollection\").getParameterValue()}_${configuredProcessor.processor.processorVersion.replaceAll(\"\\.\", \"\")}_${T(java.time.format.DateTimeFormatter).ofPattern(\"uuuuMMdd'T'HHmmss\").withZone(T(java.time.ZoneId).of(\"UTC\")).format(generationTime)}.nc" (based on the Sentinel-5P file naming convention). May be overriden at ProductClass level.</td>
</tr>
<tr class="even">
<td>productRetentionPeriod</td>
<td>Duration</td>
<td>The default period of time for keeping products after their generation. If not set for the mission or a processing order, automatic product deletion will not take place. If set, must not be less than orderRetentionPeriod, otherwise products cannot be deleted, when reaching their eviction time.</td>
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
<td><p>The description of an orbit identified by its start and stop times (e. g. the "spacecraft midnight" events of the Sentinel-5P satellite). There must be no time gap between subsequent orbits of the same spacecraft.<br />
<br />
Orbit times (and all derived times in prosEO) are given in UTC-STS (leap seconds spread evenly over the last 1000 seconds of the day) and to a microsecond precision. The public static variable orbitTimeFormatter gives a standard format for parsing and formatting orbit times.</p>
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
<tr class="odd">
<td>ProductArchive</td>
<td><p>Available archive locations for input products or auxiliary files. Product archives are by design mission-neutral, but the credentials may actually restrict an archive to a specific mission. In such a case, if the same endpoint shall be used for multiple missions, the product archives must be differentiated in their short codes.</p>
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
<td>archiveType</td>
<td>ArchiveType</td>
<td>Interface protocol for this archive</td>
</tr>
<tr class="even">
<td>baseUri</td>
<td>String</td>
<td>Base URI to access the archive (of the form "http[s]://&lt;hostname&gt;[:&lt;port&gt;]", no trailing slash)</td>
</tr>
<tr class="odd">
<td>clientId</td>
<td>String</td>
<td>Client-ID for OpenID-based token requests</td>
</tr>
<tr class="even">
<td>clientSecret</td>
<td>String</td>
<td>Client secret for OpenID-based token requests</td>
</tr>
<tr class="odd">
<td>code</td>
<td>String</td>
<td>Short code for the archive</td>
</tr>
<tr class="even">
<td>context</td>
<td>String</td>
<td>The context path of the archive service endpoint</td>
</tr>
<tr class="odd">
<td>name</td>
<td>String</td>
<td>Descriptive name for the archive</td>
</tr>
<tr class="even">
<td>password</td>
<td>String</td>
<td>Password for Basic Authentication (CAUTION: Clear text)</td>
</tr>
<tr class="odd">
<td>sendAuthInBody</td>
<td>boolean</td>
<td>Flag indicating whether credentials for OpenID-based token requests shall be sent in request body</td>
</tr>
<tr class="even">
<td>tokenRequired</td>
<td>boolean</td>
<td>Flag indicating whether token-based authentication shall be used</td>
</tr>
<tr class="odd">
<td>tokenUri</td>
<td>String</td>
<td>The full URI for token requests (may be routed to a different host from the archive service itself)</td>
</tr>
<tr class="even">
<td>username</td>
<td>String</td>
<td>The username for Basic Authentication (either for a token request or for a service request, if token-based authentication is not used)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>ArchiveType</td>
<td><p>Interface protocol to use for a Product Archive</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>AIP</td>
<td>Archive Interface Point (see "Copernicus Space Component – Long Term Archive Interface Control Document", ESA-EOPG-EOPGC-IF-2)</td>
</tr>
<tr class="even">
<td>AUXIP</td>
<td>Auxiliary Data Interface Point (see "Copernicus Space Component – Auxiliary Data Interface Delivery Point Specification", ESA-EOPG-EOPGC-IF-10)</td>
</tr>
<tr class="odd">
<td>PODIP</td>
<td>Precise Orbit Determination Interface Delivery Point (see AUXIP for reference)</td>
</tr>
<tr class="even">
<td>PRIP</td>
<td>Production Service Interface Point (see "Copernicus Space Component – Production Interface Delivery Point Specification", ESA-EOPG-EOPGC-IF-3)</td>
</tr>
<tr class="odd">
<td>SIMPLEAIP</td>
<td>Long Term Archive with restricted AIP implementation. Searches will rely on the product type being part of the file name, and product detail data (expanded attributes) will be read in a separate AIP request.<br />
<br />
CAUTION: This approach may not work for all missions, esp. if the product type is not part of the file name, as may be the case for auxiliary files, which do not adhere to mission file naming conventions.</td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

<span id="_Toc239848968" class="anchor"></span>Table ‎3‑1: Mission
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
<td><p>A class of products pertaining to a specific Mission, e. g. the L2_O3 products of Sentinel-5P. A ProductClass can describe final (deliverable) products as well as intermediate products. For a ProductClass its dependency on base products can be described using SelectionRules. A ProductClass may be composed of other product classes (e. g. the S5P NPP products consist of three separate single-band NPP sub-products), unless it it used as a source product class in any selection rule.</p>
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
<td>The level of processing required for this product class (roughly equivalent to the number of processing steps required to produce data of this product class from unprocessed [level 0] data).<br />
<br />
Note: If the processing level is not set, products of this product class will not be reported by the monitoring component.</td>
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
<td><p>Processing level, usually indicating the number of processing steps required to create a product of this class from unprocessed ("level 0") data. The enumeration values have been derived from a number of sources (listed below).<br />
<br />
Justification: Informational attribute requested in ESA's Sentinel-5P Product Unit Definition and Metadata ICD (ESA-EOPG-EOPGC-SP-4, issue 1.4; a similar attribute will probably be requested for other Sentinel missions). In the framework of the Sentinel missions at least the following processing levels are used: L0, L1, L1A, L1B, L1C, L2, L2A, L2C. Processing of L3 products is planned for Sentinel-5P.<br />
<br />
Sources:<br />
[1] https://science.nasa.gov/earth-science/earth-science-data/data-processing-levels-for-eosdis-data-products/<br />
[2] https://cera-www.dkrz.de/docs/PostprocessingLevelDescriptions_for_CERA.pdf (based on [1])<br />
[3] http://uregina.ca/piwowarj/Think/ProcessingLevels.html<br />
[4] https://sentinel.esa.int/web/sentinel/sentinel-technical-guides</p>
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
<td>Level one: Data derived from level 0 at the instrument’s full time/space resolution, including supplemental information needed for further processing; the generic level L1 shall only be used, if none of the more specific levels L1A, L1B, L1C is applicable</td>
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
<td>filteredSourceProductType</td>
<td>String</td>
<td>Combined filter consisting of source product class and filter conditions in the form &lt;product type&gt;[/&lt;filter key&gt;:&lt;filter value&gt;[,&lt;filter key&gt;:&lt;filter value&gt;]...]</td>
</tr>
<tr class="odd">
<td>isMandatory</td>
<td>Boolean</td>
<td>Indicates whether the required source product is mandatory for the production of the target product (level 7 "Mandatory" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
</tr>
<tr class="even">
<td>minimumCoverage</td>
<td>Short</td>
<td>Minimum percentage of coverage of the desired validity period for fulfilment of this rule (default 0)</td>
</tr>
<tr class="odd">
<td>mode</td>
<td>String</td>
<td>Processing mode, for which this selection rule is valid (level 7 "Mode" from Generic IPF Interface Specifications, sec. 4.1.3); the attribute is optional, its values are restricted by the processing modes defined for the mission. If Selection Rules both without a mode and with a specific processing mode exist for a given source product class and configured processor combination, the rule for the specific processing mode prevails.</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>SimplePolicy</td>
<td><p>A product retrieval policy consisting of a retrieval mode and a time interval with delta times as defined in Annex B of ESA's Generic IPF Interface Specifications.<br />
Note: As a future extension selection policies based on spatial coverage are envisioned.</p>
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
<td><p>Available policy types as defined in ESA's Generic IPF Interface Specifications.<br />
Note: For Sentinel-5P only the policies LatestValCover, LatestValIntersect, ValIntersect, LatestValidityClosest, LatestValidity are used.</p>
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
<td>This mode gets the latest file which covers entirely time interval [t0 – dt0 , t1 + dt1], and for which is maximized the minimum distance of his extremes from the time interval borders. That is, if we name A and B the left and right endpoint of the file validity interval, the selected file is the one corresponding to maxi(min(Ai – (t0 – dt0 ), Bi – (t1 + dt1 )).</td>
</tr>
<tr class="even">
<td>ClosestStartValidity</td>
<td>Product with start validity closest to selection interval start (t0-dt0), if multiple such products exist, select the one with the latest generation time (Sentinel-1/3 specific).</td>
</tr>
<tr class="odd">
<td>ClosestStopValidity</td>
<td>Product with start validity closest to selection interval end (t1+dt1), if multiple such products exist, select the one with the latest generation time (Sentinel-1/3 specific).</td>
</tr>
<tr class="even">
<td>LargestOverlap</td>
<td>This mode gets the file (only one) that satisfies both the following conditions:<br />
covers entirely time interval interval [t0- dt0 , t1 + dt1]<br />
has got the largest overlap.<br />
Basically the outcomes of this mode is the same as the following sequence is applied:<br />
Get files with “ValCover” mode<br />
Among the returned files select the one with the largest overlap.<br />
If there are several products with the same overlap (e.g. full coverage), the product with the start time that is closest to t0 - dt0 is chosen. Note that in the full coverage case the result is identical to "ValCoverClosest".</td>
</tr>
<tr class="odd">
<td>LargestOverlap85</td>
<td>This mode is the same as LargestOverlap but only products with at least 85% coverage of the query interval are selected.</td>
</tr>
<tr class="even">
<td>LastCreated</td>
<td>Product with latest (newest) generation time (Sentinel-1/3 specific)</td>
</tr>
<tr class="odd">
<td>LatestStartValidity</td>
<td>Alias for LatestValidity (Sentinel-1/3 specific)</td>
</tr>
<tr class="even">
<td>LatestStopValidity</td>
<td>Latest product by validity stop time, which intersects with the selection time interval; if multiple such products exist, select the one with the latest generation time (Sentinel-1/3 specific)</td>
</tr>
<tr class="odd">
<td>LatestValCover</td>
<td>This mode gets the latest file that covers entirely time interval [t0 – dt0 , t1 + dt1]. The latest record is the one with the more recent Generation Date.</td>
</tr>
<tr class="even">
<td>LatestValCoverClosest</td>
<td>This mode gets the file that:<br />
covers entirely time interval interval [t0 - dt0 , t1 + dt1] and<br />
has got the start time closest to t0-dt0.<br />
Basically the outcomes of this mode is the same as the following sequence is applied:<br />
Get files with “ValCover” mode<br />
Among the returned files select the one with start time closest to t0-dt0.</td>
</tr>
<tr class="odd">
<td>LatestValCoverNewestValidity</td>
<td>This mode applies first “LatestValCover”. If no file is returned then it applies "Latest Validity"</td>
</tr>
<tr class="even">
<td>LatestValidity</td>
<td>This mode gets a product with the latest Validity Start Time.</td>
</tr>
<tr class="odd">
<td>LatestValidityClosest</td>
<td>This mode gets the latest file which is nearest to ((t0–dt0)+( t1+dt1))/2.</td>
</tr>
<tr class="even">
<td>LatestValIntersect</td>
<td>This mode gets the latest file that covers partly time interval [t0 – dt0 , t1 + dt1]. The latest record is the one with the more recent Generation Date.</td>
</tr>
<tr class="odd">
<td>ValCover</td>
<td>This mode gets all files that cover entirely time interval [t0 – dt0 , t1 + dt1].</td>
</tr>
<tr class="even">
<td>ValIntersect</td>
<td>This mode gets all files that cover partly time interval [t0 – dt0 , t1 + dt1].</td>
</tr>
<tr class="odd">
<td>ValIntersectWithoutDuplicates</td>
<td>Alias for ValIntersect (Sentinel-1/3 specific)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>Product</td>
<td><p>An instantiation of a ProductClass for a specific period of time (e. g. one orbit) and of a specific version. It is allowed to generate multiple products for the same ProductClass and time period, since equality of products is defined based on their attribute values.<br />
<br />
Products are considered equal if either of the following alternatives holds:<br />
The database IDs are equal (inherited from PersistentObject)<br />
The UUIDs are equal or at least one of the UUIDs is null (i.e. they do not have different UUIDs)<br />
All of the following attributes are equal:<br />
Product class<br />
Configured processor<br />
Sensing start/stop times<br />
Processing mode<br />
File class<br />
Product quality<br />
Production type<br />
All product parameters present in both products (additional parameters on either product will be ignored)<br />
Note that the generation time is not considered relevant for product equality, because two processings with the same set of attributes as listed above are expected to produce the same output.<br />
<br />
If a product is associated to an orbit, its validity period may still differ from the orbit times, but its validity end time must not extend further than into the following orbit (e. g. a near-realtime time slice beginning in one orbit, but also including some data from the subsequent orbit).</p>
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
<td>One of the file classes defined for the mission (Ground Segment File Format Standard, sec. 4.1.2)</td>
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
<td>requestedStartTime</td>
<td>Instant</td>
<td>Product (validity) start time as requested during order planning; used by Production Planner to prevent double processing of the same product. Initially same as sensingStartTime.</td>
</tr>
<tr class="odd">
<td>requestedStopTime</td>
<td>Instant</td>
<td>Product (validity) stop time as requested during order planning; used by Production Planner to prevent double processing of the same product. Initially same as sensingStopTime.</td>
</tr>
<tr class="even">
<td>sensingStartTime</td>
<td>Instant</td>
<td>Sensing start time; initially same as requestedStartTime, but may be updated after processing to reflect the actual product sensing times</td>
</tr>
<tr class="odd">
<td>sensingStopTime</td>
<td>Instant</td>
<td>Sensing stop time; initially same as requestedStopTime, but may be updated after processing to reflect the actual product sensing times</td>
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
<td><p>Quality annotation for products (determined by processor configuration)</p>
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
<td>DownloadHistory</td>
<td><p>History of product downloads; while originially bound to a ProductFile, the entry persists even after deletion of the ProductFile to give a full history of the Product downloads</p>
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
<td>dateTime</td>
<td>Instant</td>
<td>The time of the download</td>
</tr>
<tr class="even">
<td>productFileName</td>
<td>String</td>
<td>The file name of the downloaded ProductFile (persisted even after a possible deletion of the ProductFile)</td>
</tr>
<tr class="odd">
<td>productFileSize</td>
<td>Long</td>
<td>The product file size in bytes (persisted from ProductFile)</td>
</tr>
<tr class="even">
<td>username</td>
<td>String</td>
<td>The user who initiated the download</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>ProductFile</td>
<td><p>The data file and pertinent auxiliary files for a product at a given processing facility. Each product has at most one data file representation at each of the processing facilities.</p>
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
<tr class="odd">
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
<td>OTHER</td>
<td>Other, undefined storage type</td>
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

<span id="_Toc239848969" class="anchor"></span>Table ‎3‑2: Product
class, selection rule and product class detail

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
<td>The processing mode, for which this configuration is valid; optional attribute, if set, it must match one of the processing modes for the mission. If not set, this configuration is valid for all processing modes; if for any individual planning case both a configuration without a mode and a configuration with a mode matching the requested processing mode exists, the more specific configuration prevails.<br />
Note that this does not make the "Processing_Mode" dynamic parameter obsolete: Since this parameter is mission-specific, no generic approach can ensure that it is set properly (or at all).</td>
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
<td>The POSIX file path for the configuration file (absolute according to the interface specification or relative to the processor working directory; level 3 "File_Name" from Generic IPF Interface Specifications, sec. 4.1.3)</td>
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
<td>ConfigurationInputFile</td>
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
<tr class="even">
<td>Workflow</td>
<td><p>A Workflow is a template for a processing order. The class supports on-demand processing using ESA's ODPRIP interface. It allows to select a suitable ConfiguredProcessor based on a given input product type (and possibly also an output product type). Within a given mission, the combination of workflow name and version must be unique.<br />
<br />
This class must not be confused with the generic concept of a "workflow" in the sense of chained processing steps, since such a concept does not exist in prosEO. The class name is derived from ESA's On-Demand Production Interface Delivery Point (ODPRIP) API.</p>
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
<td>Textual description of the workflow, including details of the processor version and configuration applicable; default value is an empty string.</td>
</tr>
<tr class="even">
<td>uuid</td>
<td>UUID</td>
<td>The unique identifier of the workflow</td>
</tr>
<tr class="odd">
<td>workflowVersion</td>
<td>String</td>
<td>Version number applicable to the workflow</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>WorkflowOption</td>
<td><p>Description of possible options, which can be set as "Dynamic Processing Parameters" in Job Orders created using the embedding Workflow. The "parameterType" of the dynamic processing parameter will be derived from the workflow option's "type" parameter as follows:<br />
<br />
"string" --&gt; "STRING"<br />
"number" --&gt; if parameterValue is a valid integer then "INTEGER" else "DOUBLE"<br />
"datenumber" --&gt; "INTEGER"<br />
<br />
Note that this mapping will be reversed when creating the final Job Order file.</p>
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
<td>defaultValue</td>
<td>String</td>
<td>The default value of the option (if a value range is given, then the default value must be contained in that range)</td>
</tr>
<tr class="even">
<td>description</td>
<td>String</td>
<td>Textual description of the option, defaults to an empty string</td>
</tr>
<tr class="odd">
<td>name</td>
<td>String</td>
<td>Short name of the option</td>
</tr>
<tr class="even">
<td>type</td>
<td>WorkflowOptionType</td>
<td>Data type of the option</td>
</tr>
<tr class="odd">
<td>valueRange</td>
<td>String</td>
<td>List of all possible values of the option (if any are given, the list is considered exhaustive)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>WorkflowOptionType</td>
<td><p>Allowed types for workflow options</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>datenumber</td>
<td>Assumption is that this type means the day of year, i. e. it must be an integer number in the range 1..366</td>
</tr>
<tr class="even">
<td>number</td>
<td>The option value must be numeric, but may integer or rational</td>
</tr>
<tr class="odd">
<td>string</td>
<td>The option value may be any string</td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

<span id="_Toc239848970" class="anchor"></span>Table ‎3‑3: Processor
class, version and configuration class detail (for InputFIlter and
ClassOutputParameter see sec. ‎3.5)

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
<td>actualCompletionTime</td>
<td>Instant</td>
<td>Date and time when the output product(s) was/were available for download from the (OD)PRIP (mandatory for ProcessingOrders created via the ODIP, once they are in state "COMPLETED"; "CompletedDate" in ODPRIP ICD)</td>
</tr>
<tr class="even">
<td>autoClose</td>
<td>boolean</td>
<td>If set, the order will be closed immediately after successful completion.</td>
</tr>
<tr class="odd">
<td>autoRelease</td>
<td>boolean</td>
<td>If set the processing order will be released automatically either immediately after planning or when its executionTime is reached, whichever comes later.</td>
</tr>
<tr class="even">
<td>closingTime</td>
<td>Instant</td>
<td>The date and time of the "order close" operation</td>
</tr>
<tr class="odd">
<td>dynamicProcessingParameters</td>
<td>Parameter</td>
<td>Processing option settings (for on-demand processing called "WorkflowOptions" in the ICD); these options will be passed to the data processors in the "Dynamic Processing Parameter" section of the Job Order file.<br />
<br />
If derived from a WorkflowOptions object, then the "Type" value given in that object will be mapped to parameterType as follows (this mapping will be reversed when creating the Job Order file):<br />
"string" --&gt; "STRING"<br />
"number" --&gt; if parameterValue is a valid integer then "INTEGER" else "DOUBLE"<br />
"datenumber" --&gt; "INTEGER"</td>
</tr>
<tr class="even">
<td>estimatedCompletionTime</td>
<td>Instant</td>
<td>Estimated date and time when the output product(s) will be available for download from the (OD)PRIP (mandatory for ProcessingOrders created via the ODIP; "EstimatedDate" in ODPRIP ICD)</td>
</tr>
<tr class="odd">
<td>evictionTime</td>
<td>Instant</td>
<td>Time for automatic order deletion, if an orderRetentionPeriod is set for the mission and the productionType is SYSTEMATIC_PRODUCTION.</td>
</tr>
<tr class="even">
<td>executionTime</td>
<td>Instant</td>
<td>Expected execution time (optional, used for scheduling); if set, the order will not be released before this date and time is reached</td>
</tr>
<tr class="odd">
<td>hasFailedJobSteps</td>
<td>Boolean</td>
<td>Indicates whether at least one of the job steps for this order is in state FAILED</td>
</tr>
<tr class="even">
<td>identifier</td>
<td>String</td>
<td>User-defined order identifier (unique within the mission)</td>
</tr>
<tr class="odd">
<td>inputDataTimeoutPeriod</td>
<td>Duration</td>
<td>If set, the order will fail or will automatically be started regardless of input data availability, when the given duration after the release time has elapsed. Start or failure are determined by the setting of onInputDataTimeoutFail.</td>
</tr>
<tr class="even">
<td>onInputDataTimeoutFail</td>
<td>boolean</td>
<td>If true (the default setting) and inputDataTimeoutPeriod is set, the order will fail when the timeout period after the release time is expired and the input data is not complete; if false, the order will then be started regardless of the availability of its input data.</td>
</tr>
<tr class="odd">
<td>orderSource</td>
<td>OrderSource</td>
<td>Source application for the processing order</td>
</tr>
<tr class="even">
<td>orderState</td>
<td>OrderState</td>
<td>State of the processing order</td>
</tr>
<tr class="odd">
<td>outputFileClass</td>
<td>String</td>
<td>The file class of the generated output products (from the list of allowed file classes agreed for the mission)</td>
</tr>
<tr class="even">
<td>outputParameters</td>
<td>Parameter</td>
<td>Parameters to set for the generated products.</td>
</tr>
<tr class="odd">
<td>priority</td>
<td>Integer</td>
<td>Priority of the ProcessingOrder (lower number means lower priority; value range 1..100 is defined for the ODIP, but other values are allowed outside On-Demand Production, including negative numbers). Default value is 50.</td>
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
<td>releaseTime</td>
<td>Instant</td>
<td>Date and time at which the releasing of the ProcessingOrder was completed (used during priority calculation by the Production Planner)</td>
</tr>
<tr class="even">
<td>sliceDuration</td>
<td>Duration</td>
<td>Duration of a time slice for slicing type TIME_SLICE</td>
</tr>
<tr class="odd">
<td>sliceOverlap</td>
<td>Duration</td>
<td>Overlap between adjacent time slices, half of the overlap is added at each end of the slice time interval.</td>
</tr>
<tr class="even">
<td>slicingType</td>
<td>OrderSlicingType</td>
<td>Method for slicing the orbit time interval into jobs for product generation</td>
</tr>
<tr class="odd">
<td>startTime</td>
<td>Instant</td>
<td>The start time of the time interval to process. If a range of orbit numbers is given, this time is set to the earliest start time of the selected orbits.</td>
</tr>
<tr class="even">
<td>stateMessage</td>
<td>String</td>
<td>Explanatory message describing the reason for the latest state change ("StatusMessage" in ODPRIP ICD), mandatory for ProcessingOrders created via the ODIP</td>
</tr>
<tr class="odd">
<td>stopTime</td>
<td>Instant</td>
<td>The end time of the time interval to process. If a range of orbit numbers is given, this time is set to the latest stop time of the selected orbits.</td>
</tr>
<tr class="even">
<td>submissionTime</td>
<td>Instant</td>
<td>Date and time at which the ProcessingOrder was received (mandatory for ProcessingOrders created via the ODIP; "SubmissionDate" in ODPRIP ICD)</td>
</tr>
<tr class="odd">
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
<td>InputProductReference</td>
<td><p>Identification of the input product to use for On-Demand Production; its intention is to be unambiguous (as per ODPRIP ICD), however this is not guaranteed given the limited number of specification options (uniqueness may be guaranteed when specifying a file name, but it is not, when only specifying a sensing time range). The input product will be retrieved from some LTA, if it is not readily available in prosEO.<br />
<br />
If only the "ContentDate" is given and multiple products fulfilling the criteria are found in the LTA or in prosEO, the product with the most recent generation time will be used. In the (unlikely) case of several products having the same generation time, the product with the greatest file name (alphanumeric string comparison) will be used. Duplicate file names are not allowed on any LTA or PRIP (and hence not in prosEO).<br />
<br />
At least either the input file name or the sensing time interval must be specified.</p>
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
<td>inputFileName</td>
<td>String</td>
<td>The file name of the input product to retrieve</td>
</tr>
<tr class="even">
<td>sensingStartTime</td>
<td>Instant</td>
<td>Sensing start time of the input product</td>
</tr>
<tr class="odd">
<td>sensingStopTime</td>
<td>Instant</td>
<td>Sensing stop time of the input product</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>NotificationEndpoint</td>
<td><p>The endpoint to send order completion notifications to</p>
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
<td>password</td>
<td>String</td>
<td>The password to authenticate with (using Basic Authentication), mandatory if username is given</td>
</tr>
<tr class="even">
<td>uri</td>
<td>String</td>
<td>The URI used to notify the ProcessingOrder originator of the order completion (allowed protocols are "http:", "https:", "mailto:", "http:" only if no authentication is required)</td>
</tr>
<tr class="odd">
<td>username</td>
<td>String</td>
<td>The username to authenticate with (using Basic Authentication)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>OrderState</td>
<td><p>Possible states for a processing order; recommended state transitions:<br />
<br />
INITIAL -&gt; APPROVED: Customer approved order parameters and/or committed budget<br />
APPROVED -&gt; PLANNED: Jobs for the processing order have been generated<br />
APPROVED/PLANNED -&gt; INITIAL: Reset order to initial state, deleting all existing jobs and job steps<br />
PLANNED -&gt; RELEASED: The order is released for running as planned<br />
RELEASED -&gt; RUNNING: The first jobs have started, further jobs can be started<br />
RUNNING -&gt; SUSPENDING: Order execution halted, no further jobs will be started (started jobs will be completed, if they are not halted themselves)<br />
SUSPENDING -&gt; PLANNED: All jobs for the order are either completed or halted (after suspending the order)<br />
RUNNING -&gt; COMPLETED: All jobs have been completed successfully<br />
RUNNING -&gt; FAILED: All jobs have been completed, but at least one of them failed<br />
PLANNED -&gt; FAILED: The order was cancelled by the operator<br />
COMPLETED/FAILED -&gt;; CLOSED: Delivery/failure has been acknowledged by customer and/or order fee has been paid</p>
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
<td>PLANNING</td>
<td>ProcessingOrder planning has been started, but is not yet completed</td>
</tr>
<tr class="even">
<td>RELEASED</td>
<td>The planning result for the order has been approved by the prosEO operator</td>
</tr>
<tr class="odd">
<td>RELEASING</td>
<td>ProcessingOrder has been released, but the release process is not yet completed for all jobs and job steps</td>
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
<td><img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/OrderStateStateMachineDiagram.png" title="OrderState State Machine Diagram" style="width:4.80132in;height:5.05055in" /></td>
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
<td><p>A collection of job steps required to fulfil an order for a specific period of time (e. g. one orbit).<br />
Note: As a future extension a selection by geographical area in addition to or instead of a period of time is envisioned.</p>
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
<td>A processing priority (lower numbers indicate lower priority, higher numbers higher priority; the default value is 50 in accordance with the default for ProcessingOrder).</td>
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
<td>CLOSED</td>
<td>The owning ProcessingOrder has been closed.</td>
</tr>
<tr class="even">
<td>COMPLETED</td>
<td>All job steps of this job terminated successfully</td>
</tr>
<tr class="odd">
<td>FAILED</td>
<td>All job steps of this jobs terminated, but at least one job step failed</td>
</tr>
<tr class="even">
<td>INITIAL</td>
<td>The job has been created, but the associated order has not yet been released</td>
</tr>
<tr class="odd">
<td>ON_HOLD</td>
<td>The associated order has been suspended, and no new job steps may be started (job steps already running will finish, unless they are cancelled manually)</td>
</tr>
<tr class="even">
<td>PLANNED</td>
<td></td>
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
<td><img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/JobStateStateMachineDiagram.png" title="JobState State Machine Diagram" style="width:4.80132in;height:3.83016in" /></td>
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
<td>isFailed</td>
<td>Boolean</td>
<td>Indicates, whether the job step failed (is set, when the job step enters FAILED state and remains set in CLOSED state, is reset when a retry is issued on the job step)</td>
</tr>
<tr class="even">
<td>jobOrderFilename</td>
<td>String</td>
<td>The filename of the Job Order file in the associated processing facility</td>
</tr>
<tr class="odd">
<td>jobStepState</td>
<td>JobStepState</td>
<td>The currenet status of the job step; job steps in status INITIAL need to be released to advance to WAITING_INPUT status, job steps in status WAITING_INPUT and READY can be returned to INITIAL status. All other status transitions are automatic depending on processing progress.</td>
</tr>
<tr class="even">
<td>outputParameters</td>
<td>Parameter</td>
<td>Additional parameters to set in the output product (derived from processing order)</td>
</tr>
<tr class="odd">
<td>priority</td>
<td>Integer</td>
<td>A processing priority (lower numbers indicate lower priority, higher numbers higher priority; propagated from Job)</td>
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
<td>CLOSED</td>
<td>The owning ProcessingOrder has been closed.</td>
</tr>
<tr class="even">
<td>COMPLETED</td>
<td>The job step completed successfully</td>
</tr>
<tr class="odd">
<td>FAILED</td>
<td>The job step terminated unsuccessfully or has been cancelled</td>
</tr>
<tr class="even">
<td>PLANNED</td>
<td>The job step has been created, but the associated order has not yet been released</td>
</tr>
<tr class="odd">
<td>READY</td>
<td>The job step is ready for execution and can be forwarded to a processing facility</td>
</tr>
<tr class="even">
<td>RUNNING</td>
<td>The job step has started execution on some processing facility</td>
</tr>
<tr class="odd">
<td>WAITING_INPUT</td>
<td>The order associated with this job step has been released, but the expected input for the job step as defined by its product queries is not yet available</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td></td>
<td><img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/JobStepStateStateMachineDiagram.pngpng" title="JobStepState State Machine Diagram" style="width:4.80132in;height:3.3909in" /></td>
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
<td>inDownload</td>
<td>boolean</td>
<td>Indicates whether possible satisfying products are in download.</td>
</tr>
<tr class="odd">
<td>isSatisfied</td>
<td>boolean</td>
<td>Indicates whether this query is fully satisfied by the satisfying products.</td>
</tr>
<tr class="even">
<td>jpqlQueryCondition</td>
<td>String</td>
<td>The product query as a JPQL (Java Persistence Query Language) query condition (if set, sqlQueryCondition must not be set)</td>
</tr>
<tr class="odd">
<td>requestedProductClass</td>
<td>ProductClass</td>
<td>The product class requested by the selection rule</td>
</tr>
<tr class="even">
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
<td>externalStorageManagerUrl</td>
<td>String</td>
<td>The URL to access this facility's storage manager from an external client (via PRIP API)</td>
</tr>
<tr class="even">
<td>facilityState</td>
<td>FacilityState</td>
<td>The run state the facility currently is in</td>
</tr>
<tr class="odd">
<td>localStorageManagerUrl</td>
<td>string</td>
<td>URL of the locally accessible Storage Manager instance on a specific processing node (to be used by the Processing Engine).</td>
</tr>
<tr class="even">
<td>maxJobsPerNode</td>
<td>Integer</td>
<td>Maximum number of jobs, which may on average be scheduled per processing node on this processing facility (on a Kubernetes cluster with n worker nodes the Production Planner will never schedule more than n * maxJobsPerNode job steps).</td>
</tr>
<tr class="odd">
<td>name</td>
<td>String</td>
<td>The facility name (unique key)</td>
</tr>
<tr class="even">
<td>processingEngineToken</td>
<td>string</td>
<td>Authentication token for connecting to this facility's processing engine (Kubernetes instance)</td>
</tr>
<tr class="odd">
<td>processingEngineUrl</td>
<td>String</td>
<td>The URL to access this facility's processing engine (Kubernetes instance)</td>
</tr>
<tr class="even">
<td>storageManagerPassword</td>
<td>string</td>
<td>Password for connecting to the Storage Manager (locally and from external services)</td>
</tr>
<tr class="odd">
<td>storageManagerUrl</td>
<td>String</td>
<td>The URL to access this facility's storage manager from the control instance</td>
</tr>
<tr class="even">
<td>storageManagerUser</td>
<td>string</td>
<td>User name for connecting to the Storage Manager (locally and from external services)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>FacilityState</td>
<td><p>For the user as well as for planning and product access purposes it is important to know, whether a processing facility is operational or not. To this end the enumeration FacilityState provides the following values:<br />
DISABLED<br />
STOPPED<br />
STARTING<br />
RUNNING<br />
STOPPING<br />
Allowed state transitions are DISABLED &lt;--&gt; STOPPED --&gt; STARTING --&gt; RUNNING --&gt; STOPPING --&gt; STOPPED.<br />
Justification: Processing facilities may be taken down for maintenance, and processing facilities may be defined before they actually become available in the Cloud. Introducing a facility state prevents failing requests to unavailable facilities and creates transparency for the user.</p>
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
<td><img src="https://raw.githubusercontent.com/dlr-eoc/prosEO/master/src/images/FacilityStateStateMachineDiagram.png" title="FacilityState State Machine Diagram" style="width:4.80132in;height:2.7737in" /></td>
</tr>
</tbody>
</table>

<span id="_Toc239848971" class="anchor"></span>Table ‎3‑4: Order entry
and job generation class detail

Automatic Order Generation
--------------------------

<table>
<thead>
<tr class="header">
<th><strong>Entity (Class)</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>OrderTemplateBase</td>
<td><p>Abstract base class for classes serving as template for the generation of processing orders. This base class defines common attributes for its subclasses.</p>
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
<td>Flag indicating whether this workflow is available for use (disabled templates cannot be used for order generation)</td>
</tr>
<tr class="even">
<td>name</td>
<td>String</td>
<td>A short name for the workflow</td>
</tr>
<tr class="odd">
<td>outputFileClass</td>
<td>String</td>
<td>The file class of the generated output products (from the list of allowed file classes agreed for the mission)</td>
</tr>
<tr class="even">
<td>outputParameters</td>
<td>Parameter</td>
<td>Parameters to set for the generated products</td>
</tr>
<tr class="odd">
<td>priority</td>
<td>Integer</td>
<td>The priority to set for processing orders generated from this workflow (higher value indicates higher priority, default 50).</td>
</tr>
<tr class="even">
<td>processingMode</td>
<td>String</td>
<td>The processing mode to run the processor(s) in (one of the modes specified for the mission)</td>
</tr>
<tr class="odd">
<td>sliceDuration</td>
<td>Duration</td>
<td>Duration of a time slice for slicing type TIME_SLICE</td>
</tr>
<tr class="even">
<td>sliceOverlap</td>
<td>Duration</td>
<td>Overlap between adjacent time slices, half of the overlap is added at each end of the slice time interval</td>
</tr>
<tr class="odd">
<td>slicingType</td>
<td>OrderSlicingType</td>
<td>Method for slicing the orbit time interval into jobs for product generation (default "NONE" for automatically generated orders)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>OrderTemplate</td>
<td><p>This class aims at simplifying the generation of processing orders, either for automatic generation due to an OrderTrigger firing, or for manual generation, e. g. from the GUI or CLI. The template specifies values for various attributes to be set in a ProcessingOrder.</p>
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
<td>autoClose</td>
<td>boolean</td>
<td>If set, the order will be closed immediately after successful completion.</td>
</tr>
<tr class="even">
<td>autoGenerateSteps</td>
<td>ThreeValueBool</td>
<td>Indicates whether automatic job step derivation is done. If attribute is not set (null), the default as configured for the Production Planner will be used.</td>
</tr>
<tr class="odd">
<td>autoRelease</td>
<td>boolean</td>
<td>If set the processing order will be released automatically either immediately after planning or when its executionTime is reached, whichever comes later.</td>
</tr>
<tr class="even">
<td>dynamicProcessingParameters</td>
<td>Parameter</td>
<td>Processing option settings; these options will be passed to the data processors in the "Dynamic Processing Parameter" section of the Job Order file.</td>
</tr>
<tr class="odd">
<td>inputDataTimeoutPeriod</td>
<td>Duration</td>
<td>If set, the order will fail or will automatically be started regardless of input data availability, when the given duration after the release time has elapsed. Start or failure are determined by the setting of onInputDataTimeoutFail.</td>
</tr>
<tr class="even">
<td>onInputDataTimeoutFail</td>
<td>boolean</td>
<td>If true (the default setting) and inputDataTimeoutPeriod is set, the order will fail when the timeout period after the release time is expired and the input data is not complete; if false, the order will then be started regardless of the availability of its input data.</td>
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
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>Workflow</td>
<td><p>A Workflow is a template for a processing order. The class supports on-demand processing using ESA's ODPRIP interface. It allows to select a suitable ConfiguredProcessor based on a given input product type (and possibly also an output product type). Within a given mission, the combination of workflow name and version must be unique.<br />
<br />
This class must not be confused with the generic concept of a "workflow" in the sense of chained processing steps, since such a concept does not exist in prosEO. The class name is derived from ESA's On-Demand Production Interface Delivery Point (ODPRIP) API.</p>
<p>See section ‎3.4</p></td>
</tr>
<tr class="even">
<td>WorkflowOption</td>
<td><p>Description of possible options, which can be set as "Dynamic Processing Parameters" in Job Orders created using the embedding Workflow. The "parameterType" of the dynamic processing parameter will be derived from the workflow option's "type" parameter as follows:<br />
<br />
"string" --&gt; "STRING"<br />
"number" --&gt; if parameterValue is a valid integer then "INTEGER" else "DOUBLE"<br />
"datenumber" --&gt; "INTEGER"<br />
<br />
Note that this mapping will be reversed when creating the final Job Order file.</p>
<p>See section ‎3.4</p></td>
</tr>
<tr class="odd">
<td>OrderTrigger</td>
<td><p>Base class for all order generation triggers</p>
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
<td>Flag indicating whether this trigger can fire</td>
</tr>
<tr class="even">
<td>executionDelay</td>
<td>Duration</td>
<td>Delay between order generation time (= trigger firing time) and earliest order execution (release) time; default 0</td>
</tr>
<tr class="odd">
<td>name</td>
<td>String</td>
<td>An identifier for the trigger (unique within the mission)</td>
</tr>
<tr class="even">
<td>priority</td>
<td>Integer</td>
<td>Priority to be set for generated processing orders; if set, overrides priority of associated workflow</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>TimerOrderTrigger</td>
<td><p>Base class for triggers which fire upon reaching a certain point in time</p>
<p>No attributes.</p></td>
</tr>
<tr class="odd">
<td>TimeIntervalOrderTrigger</td>
<td><p>A trigger that fires in certain time intervals.</p>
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
<td>nextTriggerTime</td>
<td>Instant</td>
<td>The next date and time, at which the trigger is expected to fire (default setting is trigger creation time + triggerInterval)</td>
</tr>
<tr class="even">
<td>triggerInterval</td>
<td>Duration</td>
<td>The interval between two firings of the trigger</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>CalendarOrderTrigger</td>
<td><p>A cron-style trigger, which is tied to specific times of day/week/month.</p>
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
<td>cronExpression</td>
<td>String</td>
<td>A cron-style expression to schedule trigger firing</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>OrbitOrderTrigger</td>
<td><p>Trigger for the generation of processing orders per spacecraft orbit</p>
<p>No attributes; references Spacecraft and Orbit.</p></td>
</tr>
<tr class="even">
<td>DatatakeOrderTrigger</td>
<td><p>Trigger to create a processing order for an expected datatake.</p>
<p>This trigger class is not yet fully implemented (modelling of datatakes in prosEO is still missing).</p></td>
</tr>
<tr class="odd">
<td>DataDrivenOrderTrigger</td>
<td><p>A trigger that fires upon ingestion of a product fulfilling certain criteria (match of product class, file class [if set] and/or processing mode [if set]); trigger events may be sent by the Ingestor or by Monitors for non-prosEO pickup points (local or remote)</p>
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
<td>parametersToCopy</td>
<td>String</td>
<td>Set of keys for the trigger product parameters, which shall be copied to the output product(s) of the generated processing order; a single entry "*" means "copy all parameters"</td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

<span id="_Toc239848972" class="anchor"></span>Table ‎3‑5: Order
generation class detail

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
<td><p>Low-level user roles, which can be bundled for user groups.<br />
<br />
In Spring Security, the user role values are prefixed with "ROLE_" to create authority strings for the Authority and GroupAuthority classes.</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>ARCHIVE_MGR</td>
<td>Create, update and delete access to product archive endpoints</td>
</tr>
<tr class="even">
<td>ARCHIVE_READER</td>
<td>Read access to product archive endpoints</td>
</tr>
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
<tr class="even">
<td>WORKFLOW_MGR</td>
<td>Create, update and delete access to workflows</td>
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
<td>Date of last recorded download (determines calendar month, for which the "used" volume count is valid)</td>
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

<span id="_Toc239848973" class="anchor"></span>Table ‎3‑6: User
management class detail

Logging and History Recording
-----------------------------

<table>
<thead>
<tr class="header">
<th><strong>Entity (Class)</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>ProcessingOrderHistory</td>
<td><p>A history entry for logging the processing times of a production order</p>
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
<td>completionTime</td>
<td>Instant</td>
<td>Date and time at which the ProcessingOrder was completed (successfully or not)</td>
</tr>
<tr class="even">
<td>creationTime</td>
<td>Instant</td>
<td>Date and time at which the ProcessingOrder was created</td>
</tr>
<tr class="odd">
<td>deletionTime</td>
<td>Instant</td>
<td>Date and time at which the ProcessingOrder was deleted</td>
</tr>
<tr class="even">
<td>identifier</td>
<td>String</td>
<td>User-defined order identifier (unique within the mission)</td>
</tr>
<tr class="odd">
<td>missionCode</td>
<td>String</td>
<td>Mission, to which the processing order belongs</td>
</tr>
<tr class="even">
<td>orderState</td>
<td>OrderState</td>
<td>Latest state of the processing order</td>
</tr>
<tr class="odd">
<td>productTypes</td>
<td>String</td>
<td>The output product types produced</td>
</tr>
<tr class="even">
<td>releaseTime</td>
<td>Instant</td>
<td>Date and time at which the ProcessingOrder was released</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>DownloadHistory</td>
<td><p>History of product downloads; while originially bound to a ProductFile, the entry persists even after deletion of the ProductFile to give a full history of the Product downloads</p>
<p>See section ‎3.3</p></td>
</tr>
<tr class="odd">
<td>MonOrderProgress</td>
<td><p>Progress state of a processing order for a given point in time</p>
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
<td>allJobSteps</td>
<td>int</td>
<td>Count of all job steps</td>
</tr>
<tr class="even">
<td>completedJobSteps</td>
<td>int</td>
<td>Count of completed job steps</td>
</tr>
<tr class="odd">
<td>datetime</td>
<td>Instant</td>
<td>Order observation timestamp</td>
</tr>
<tr class="even">
<td>failedJobSteps</td>
<td>int</td>
<td>Count of failed job steps</td>
</tr>
<tr class="odd">
<td>finishedJobSteps</td>
<td>int</td>
<td>Count of finished job steps (failed + completed)</td>
</tr>
<tr class="even">
<td>monOrderState</td>
<td>String</td>
<td>The current order state</td>
</tr>
<tr class="odd">
<td>runningJobSteps</td>
<td>int</td>
<td>Count of running job steps</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>MonProductProduction</td>
<td><p>Abstract superclass for all entities monitoring product generation performance for a given period of time per production type (systematic/on-demand/reprocessing)</p>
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
<td>count</td>
<td>int</td>
<td>The number of products generated</td>
</tr>
<tr class="even">
<td>datetime</td>
<td>Instant</td>
<td>The observation time period</td>
</tr>
<tr class="odd">
<td>fileSize</td>
<td>long</td>
<td>The aggregated file sizes</td>
</tr>
<tr class="even">
<td>productionLatencyAvg</td>
<td>int</td>
<td>Average latency since raw data availability at ground station (in seconds)</td>
</tr>
<tr class="odd">
<td>productionLatencyMax</td>
<td>int</td>
<td>Maximum latency since raw data availability at ground station (in seconds)</td>
</tr>
<tr class="even">
<td>productionLatencyMin</td>
<td>int</td>
<td>Minimum latency since raw data availability at ground station (in seconds)</td>
</tr>
<tr class="odd">
<td>productionType</td>
<td>String</td>
<td>The production type, for which the data has been aggregated</td>
</tr>
<tr class="even">
<td>totalLatencyAvg</td>
<td>int</td>
<td>Average total latency since sensing stop time (in seconds)</td>
</tr>
<tr class="odd">
<td>totalLatencyMax</td>
<td>int</td>
<td>Maximum total latency since sensing stop time (in seconds)</td>
</tr>
<tr class="even">
<td>totalLatencyMin</td>
<td>int</td>
<td>Minimum total latency since sensing stop time (in seconds)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>MonProductProductionHour</td>
<td>Product generation performance per hour per production type (systematic/on-demand/reprocessing)</td>
</tr>
<tr class="even">
<td>MonProductProductionDay</td>
<td>Product generation performance per calendar day per production type (systematic/on-demand/reprocessing)</td>
</tr>
<tr class="odd">
<td>MonProductProductionMonth</td>
<td>Product generation performance per calendar month per production type (systematic/on-demand/reprocessing)</td>
</tr>
<tr class="even">
<td>MonService</td>
<td><p>prosEO service defined by a caption and an ID</p>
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
<td>name</td>
<td>String</td>
<td>The service caption</td>
</tr>
<tr class="even">
<td>nameId</td>
<td>String</td>
<td>The service name ID</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>MonExtServiceStateOperation</td>
<td><p>The state of an external service at a given point in time</p>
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
<td>datetime</td>
<td>Instant</td>
<td>The point in time for the state determination</td>
</tr>
<tr class="even">
<td>monServiceState</td>
<td>MonServiceState</td>
<td>The state of the service</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>MonServiceStateOperationDay</td>
<td><p>The percentage of uptime of a prosEO service for a given calendar day</p>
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
<td>datetime</td>
<td>Instant</td>
<td>The time period in question</td>
</tr>
<tr class="even">
<td>upTime</td>
<td>double</td>
<td>The service uptime (in percent)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>MonServiceStateOperationMonth</td>
<td><p>The percentage of uptime of a prosEO service for a given calendar month</p>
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
<td>datetime</td>
<td>Instant</td>
<td>The time period in question</td>
</tr>
<tr class="even">
<td>upTime</td>
<td>double</td>
<td>The service uptime (in percent)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>MonExtService</td>
<td><p>External service defined by a caption and an ID</p>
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
<td>name</td>
<td>String</td>
<td>The service caption</td>
</tr>
<tr class="even">
<td>nameId</td>
<td>String</td>
<td>The service name ID</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>MonExtServiceStateOperation</td>
<td><p>The state of an external service at a given point in time</p>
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
<td>datetime</td>
<td>Instant</td>
<td>The point in time for the state determination</td>
</tr>
<tr class="even">
<td>monServiceState</td>
<td>MonServiceState</td>
<td>The state of the service</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>MonExtServiceStateOperationDay</td>
<td><p>The percentage of uptime of an external service for a given calendar day</p>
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
<td>datetime</td>
<td>Instant</td>
<td>The time period in question</td>
</tr>
<tr class="even">
<td>upTime</td>
<td>double</td>
<td>The service uptime (in percent)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>MonExtServiceStateOperationMonth</td>
<td><p>The percentage of uptime of an external service for a given calendar month</p>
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
<td>datetime</td>
<td>Instant</td>
<td>The time period in question</td>
</tr>
<tr class="even">
<td>upTime</td>
<td>double</td>
<td>The service uptime (in percent)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>MonServiceState</td>
<td><p>A service state identified by its name (used for database-based configuration of service monitoring)</p>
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
<td>name</td>
<td>String</td>
<td>The order state name</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>ApiMetrics</td>
<td><p>Collect production metrics</p>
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
<td>count</td>
<td>long</td>
<td>Counter value at reporting timestamp (mandatory if metrictype is COUNTER)</td>
</tr>
<tr class="even">
<td>gauge</td>
<td>String</td>
<td>Gauge value at reporting timestamp (mandatory if metrictype is GAUGE)</td>
</tr>
<tr class="odd">
<td>metrictype</td>
<td>MetricType</td>
<td>Type of the metric (gauge or counter)</td>
</tr>
<tr class="even">
<td>name</td>
<td>String</td>
<td>The metric name (e.g. &lt;productionType&gt;.&lt;platformShortName&gt;.&lt;platformSerialIdentifier&gt;.size)</td>
</tr>
<tr class="odd">
<td>timestamp</td>
<td>Instant</td>
<td>Date/time of metric reporting. Time is in UTC in the format YYYY-MM-DDThh:mm:ss.sssZ<br />
For daily entries it is in the format YYYY-MM-DDT00:00:00.000Z,<br />
and for monthly entries it is in the format YYYY-MM-01T00:00:00.000Z</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>MetricType</td>
<td><p>Metric type to use for a Production Metrics</p>
<table>
<thead>
<tr class="header">
<th><em>Attribute</em></th>
<th><em>Description</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>COUNTER</td>
<td>Cumulative amount of metric</td>
</tr>
<tr class="even">
<td>GAUGE</td>
<td>String representation of metric (normally duration in seconds)</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="odd">
<td>MetricsCycleBase</td>
<td><p>This abstract class contains the base functionality to call the metrics function cyclic.</p>
<p>No attributes.</p></td>
</tr>
<tr class="even">
<td>Metrics10Minutes</td>
<td><p>This class calls the metric functions in 10 minute cycle</p>
<p>No attributes.</p></td>
</tr>
<tr class="odd">
<td>MetricsHourly</td>
<td><p>This class calls the metric functions in hourly cycle</p>
<p>No attributes.</p></td>
</tr>
<tr class="even">
<td>Metrics</td>
<td><p>This class contains the functions to calculate each metric</p>
<p>No attributes.</p></td>
</tr>
</tbody>
</table>

<span id="_Toc239848974" class="anchor"></span>Table ‎3‑7: Logging and
history recording class detail
