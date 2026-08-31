# News

## 2026-08-31 prosEO 2.2.0 released

The main focus of this release was "under the hood" with updating the base libraries to Spring Boot 4 and the unit tests to JUnit 6.

This release incorporates the following new features from the prosEO product backlog:
- Cleanup of product metadata for products without product files (Github #223)
- Prevention of lower-level job step generation per processing order (Github #232)
- Migrate vom JUnit 4 to JUnit 5/6 (Github #259)
- Update Spring Boot to version 4.1.0 including upgrades to Jackson 3 and Hibernate 7 (Github #269)
- Data Model: Restrict source product class in selection rules to "leaf" classes (Github #274)
- GUI: Improve Visibility of Kubernetes Pod Errors in Processing Orders (S4L2 issue #177)

Apart from these, a number of smaller enhancements and fixes is included:
- CLI: Show help text for allowed commands only (Github #103)
- CLI: Add option to "order show" to filter by order state (Github #104)
- GUI/CLI: Add conspicuous indicator identifying the connected prosEO instance (Github #164)
- Planner: clarify order status messages (Github #276)
- GUI: Make order status message visible in order overview (Github #278)
- Kubernetes Dashboard (discontinued) replaced by Headlamp in single-node deployment
- GUI: Some message and field labels improved
- Kubernetes API updated to version 27.0.0 (removing legacy dependency)

While the CLI for prosEO 2.1.0 will still work, some corrections and enhancements have been provided, so it is worthwile to upgrade to prosEO CLI 2.2.0 for installations using prosEO 2.2.0.


## 2026-05-19 prosEO 2.1.1 released

This release introduces two new features from the prosEO product backlog:
- Github issue #266 implemented: Download of files from the GUI:
  - Individual product files
  - Auxiliary files for products (where stored with the product)
  - Job Order Files for job steps (after releasing)
- Inclusion of processor/wrapper logs in the log monitoring

Furthermore, the base libraries were updated to Spring Boot 3.5.14 to address possible security vulnerabilities.

No new CLI client is needed, since the new features are not available in the CLI.

## 2026-04-27 prosEO 2.1.0 released

This release introduces a new automated order generation service, alongside bulk order management, enhanced planning and monitoring capabilities and security improvements. Includes dependency upgrades, numerous bug fixes, and general stability and usability enhancements across prosEO components.

Order Generator
- An order generator service was developed, introducing capabilities for automated order generation based on different types of time- and data-driven triggers.
- In-detail information is available in the prosEO Wiki at https://github.com/dlr-eoc/prosEO/wiki/Creating-Orders-Automatically-(Systematic-Production).
- Changes were made to the data model, to the new service itself, to the GUI and CLI, as well as across different prosEO services.

Version Updates
- AUXIP-Monitor updated to HTTP client 5

Additional Features
- Bulk order management introduced to the GUI.
- Planner capability introduced to detect overlapping job steps (more than one job step producing the same product).
- Log scraping automated to deliver e-mail notifications in case of errors.
- OWASP dependency check added for increased security.
- #178 Paging implemented for all record types.
- #187: Execution time shown in GUI order view.
- #193: Command alias release for job and job step implemented.

Minor Changes and Fixes
- #182 Output product class filtering improved.
- #184: Transaction handling of CleanupProductThread changed.
- #185: Order execution time now honoured.
- #230: Selection rule handling restored.
- #231: CLI output error fixed.
- #236: Retry added to ingestProductFile() method.
- #250: CLI number formatting changed.
- #257: Inconsistent setting of order status message resolved.
- #263: Standard sort changed to newest orders first.
- #264: CLI deletion of configured processors repaired.
- Base Monitor: Success of follow-on action now mandatory. History entry for a product will only be written, if product transfer AND follow-on action succeed.
- ProcessorMgr: Workflow slicing parameters now modified correctly.
- Model: Some query condition annotations updated.
- Some tests corrected/updated.
- Storage Manager: Download from POSIX backend fixed.
- Planner: Handling of dynamic processing parameters fixed.
- GUI: Minor style improvements.

Documentation Updates
- Order generator service documented.
- Several minor changes to README files.

CLI Client
- A new CLI client has also been provided, which should be used with all prosEO instances using prosEO 2.1.0.

## 2025-12-17 prosEO 2.0.0 released

This release brings major base library upgrades (justifying the major version number change), as well as improved usability, and enhanced documentation.

Library Upgrades
- Updated to Java 21
- Upgraded to Spring Boot 3.5.4
- Upgraded to Hibernate 6.6
- Updated various Maven modules to newer versions
- Upgraded Bootstrap to version 5.3.8
- Migration from javax to jakarta
- Introduction of HttpClient 5

Additional Features
- Support for microsecond-level time ranges extended to all REST API endpoints

Minor Fixes
- #251 fixed: selection rules can be updated again (CLI)
- #253 fixed: archives now deleted correctly (CLI)
- #254 fixed: products displayed correctly (CLI)
- #255 fixed: PRIP more robust regarding characters in product file names
- Bug in selection rule handling corrected
- Several retry loops improved
- NullPointerExceptions in the ingestor fixed

Documentation Updates
- Monitoring documentation completed
- GUI documentation enhanced with images

CLI Client
- A new CLI client has also been provided, which should be used with all prosEO instances using prosEO 2.0.0. 



## 2025-08-07 prosEO version 1.2.0 released

This version introduces significant improvements to the GUI, including enhanced paging, sorting, filtering, and usability features such as mouse-over help and persistent view parameters.

### New / Changed Functionality in the GUI
- Disabled processing facilities are no longer shown when planning an order.
- Paging in lists reworked:
  - Page number is remembered.
  - Element count is displayed.
- Selection fields now:
  - Remember content.
  - Start from the first page after a new selection (since the list size may change).
- Paging improvements applied to all views except the Mission and Facility views.
- References to a single object (e.g., Product, Product Class, etc.) now open a view showing only that object.
- Page and selection parameters are preserved in the URI to support page refreshes and proper use of previous/next page.
- Empty result handling: An empty list is returned with a total count of 0 elements if no matches are found.
- User role explanations are now shown as mouse-over tooltips.
- Search in Workflow/Product Archive by name now:
  - Uses the `*` pattern.
  - Is case-insensitive.

#### Sorting Enhancements in List Views
Sorting buttons have been added to column headers where appropriate. Standard sort columns or selectable sort columns are provided as follows:
- Dashboard: Job step completion time, descending (no change)
- Orders: ID, Name, State (default: ID ascending, no change)
- Order Detail (Jobs, Job Steps): ID ascending (same order as sensing start time; no change)
- Product: ID, Product Class Name, Sensing Start Time, Generation Time
- Product Class: Fixed by Product Type
- Processor: Fixed by Processor Name and Version
- Processor Class: Fixed by Processor Class Name
- Configuration: Fixed by Processor Class and Version
- Configured Processor: Name, Processor Name, Processor Version, Configuration, Activity State
- Workflow: Name, Version, Input Product Class, Output Product Class
- Mission: No sorting (only one mission shown due to login context)
- Facility: Fixed by Name
- Product Archive: Fixed by Code

#### Ordering Improvements
- Order product types alphabetically by name:
  - In the output product class list
  - In the input product class stop list
  - In the input product class filter
  - In the output product class parameters
- Configured Processors: Ordered by identifier
- Parameter lists: Parameters ordered by key (unless impractical due to dynamic additions)

#### Changes to Product List View
- Column order changed: Sensing times now appear before generation time

#### Selection Fields per View
- Dashboard: None
- Orders: No change
- Order Detail: No change
- Product: Existing filters + “Only show products with product files”
- Processor: ID, Name, Version
- Processor Class: ID, Name, Product Class(es) (filtered by selected items)
- Configuration: ID, Processor Class, Configuration Version, Processing Mode, Product Quality
- Configured Processor: ID, Name, Processor Name, Processor Version, Configuration, Enabled
- Workflow: No change
- Product Archive: No change
- Mission & Facility: No selection options (no change)

#### Order Detail View Enhancements
- Input products now color-coded by status:
  - Black: Optional input product does not exist
  - Green: Optional input product exists
  - Red: Mandatory input product does not exist
  - Blue: Mandatory input product exists
- Only existing input products are linked.

#### Help / Info Additions
- Mouse-overs added for action icons and order menu entries
- Help button (question mark) added to top-right corner of each page, linking to the appropriate Wiki entry

#### Additional Features
- Grafana Dashboard link added (target is defined in `application.yml` of the GUI)
- Facility selection for order planning is now possible directly via the menu (e.g., 'Plan on facilityA', 'Plan on facilityB', ...)

### Minor Fixes
- Storage Manager: Improved exception handling when retrieving a file

### Documentation Updates
- New Wiki page describing the Product Archive GUI page

### CLI Client
- No new CLI client provided; the client for prosEO 1.1.0 remains current.


## 2025-01-29: prosEO version 1.1.0 released

The new prosEO release 1.1.0 brings a lot of small improvements in functionality and many bug fixes, but the main change is under the hood
with an update of the base libraries to Spring Boot 2.7.18 (from 2.1.6).

Changes relative to version 1.0.1 are:

### New functionality
- GUI:
  - Processing Order list now remembers sort, page and selection properties after actions
  - Display function for Product Archives added
- Production Planner:
  - Product queries of orders with deferred execution time are re-evaluated before start (issue #229)
- Storage Manager:
  - Now forcing path style access to objects when using the AWS V2 SDK client to support simpler object storage implementations
  - Backend storage re-organized based on upload date and time
- AUXIP Monitor:
  - Lenient parsing of time stamps to handle product metadata not compliant with AIP/PRIP/AUXIP ICDs
- AIP Client:
  - Lenient parsing of time stamps to handle product metadata not compliant with AIP/PRIP/AUXIP ICDs
  - Product attribute completeness check relaxed
  - Extendable JAR and extension hooks for mission-specific extensions added (and mission-specific code for Sentinel-1 removed)
  - Ignore (sometimes scrambled) sensing stop times in product metadata from archive when checking local files for duplicates
- Order Manager and Production Planner:
  - Log Processing Order history
- ODIP:
  - Production metrics added

### Library updates
- Spring Boot dependency updated from version 2.1.6 to 2.7.18 including dependency updates for Hibernate and other libraries
- Replaced RestEasy by Apache HTTP Client 5 in BaseWrapper

### Data model changes
- Processing Order History added
- API Metrics for collection of production metrics added

### Performance
- Obsolete use of semaphores between Ingestor and Production Planner removed (issue #208)
- AIP Client:
  - Skip order generation and wait if product is online
- GUI:
  - Use Order Manager instead of Production Planner to delete orders

### Bug fixes
- GUI:
  - Several fixes in Processing Order detail view
  - Disabled processing facilities not shown in order planning menu (issues #196, #218)
  - Dashboard also shows closed job steps as completed
  - Processing Order deletion fixed
  - Fixed some cases where lookup of objects by database ID would not work
- AUXIP Monitor:
  - Basic authentication fixed
- CLI:
  - Fixed handling of Workflow attributes (issue #202)
- Logging:
  - Several typos corrected and messages clarified
  - Banner added to Monitor log
- Deployment:
  - application.yml files updated
  - Test orders in single-node deployment corrected
- ODIP:
  - Input product selection by product class and time range fixed
- Production Planner:
  - Transaction handling fixed in several places
- Storage Manager:
  - Handling of parallel access to cache files fixed

### Documentation
- Data model description updated (new document version 1.7)
- Java and REST API reference updated
- Clarifications and corrections in CLI syntax documentation/help text (issues #219, #226)
- Java API docs for Processing Order History added

## 2024-03-18: A new version (1.0.1) of prosEO has been released

This release includes changes to the Storage Manager not yet tested in a full load scenario, therefore it is considered intermediary and may not be fully ready for production use. A full load test is scheduled for late April/early May 2024.

This version includes the following changes (compared to the previous version 1.0.0):

- New functionality:
  - No changes

- Data model changes:
  - No changes

- Security fixes:
  - No changes

- Performance:
  - Storage Manager: Improved cache handling for uploads and downloads to external clients

- Minor fixes:
  - ODIP: Retrieval of workflows without workflow options fixed (Github issue #203)
  - Storage Manager: Concurrency issue on cached files fixed
  - Ingestor, Production Planner: Obsolete code for semaphore handling removed
  - All services: Superfluous property "module.version" removed from all pom.xml's
  - Product Planner: Unit tests added

- Documentation:
  - No changes

No new CLI client has been provided, the client for prosEO 1.0.0 is still current. 


## 2024-03-07: We finally made it to prosEO 1.0.0, the first official release!

This version includes the following changes (compared to the previous version 0.9.5):
 
- New functionality:
  - Production Planner: The ordering strategy for job steps is configurable (either by sensing start time or by order submission time, Github issue #210)
  - AIP Client: The number of parallel product download orders is now configurable

- Data model changes:
  - No changes

- Security fixes:
  - No changes

- Performance:
  - No changes
 
- Minor fixes:
  - ODIP: UUID now mandatory for order creation (Github issues #205, #206)
  - ODIP: When retrieving workflows the "enabled" flag is now respected (Github issue #209)
  - Ingestor: Ingestion now works for existing products without product file
  - Ingestor: Transaction handling for Planner notifications fixed
  - GUI: URLs for core services are now properly escaped (Github issue #159)
  - Logging: Line breaks in prosEO messages now replaced by blanks (Github issue #200)
  - Order Manager: Deletion of a mission now works even if spacecrafts and orbits exist
  - AIP Client: Failure notification through Notification service fixed
  - AIP Client: "Download all by time" method fixed (now checks delta between locally and remotely available files and downloads missing files)
  - AIP Client: Now leaves generation of product UUIDs to Ingestor to avoid duplicates
  - Several log messages corrected

- Documentation:
  - [prosEO Wiki in Github](https://github.com/dlr-eoc/prosEO/wiki) completed
  - Several improvements/corrections in internal documentation and README files
  - Test data generation updated
  - Copyright notice in GUI updated for 2024

A new CLI client has also been provided, which should be used with all prosEO instances using prosEO 0.9.5 or prosEO 1.0.0. It can be found at the [prosEO artifact repository](https://proseo-registry.eoc.dlr.de/artifactory/prosEO/proseo-ui-cli-1.0.0.jar).


## 2023-12-12: A new version (0.9.5) of prosEO has been released.

This version includes the following changes:
- New functionality:
  - ODIP Service added for On-demand processing API
  - AIP Client Service added for data retrieval from Long-term Archives
  - Archive Manager added for LTA endpoints
  - Workflow Manager added for new Workflow entity
  - Notification Service added for alerting
  - CADIP Monitor: Endpoint status check added, download efficiency improved
  - Selection policies: LargestOverlap and LargestOverlap85 implemented

- Data model changes:
  - Product: File class optional
  - Workflow entity added
  - ProductArchive entity added

- Security fixes:
  - ClamAV cron job updated in bastion host deployments
  - Prevent rkhunter warning for missing SSH protocol entry
  - Unsafe JPQL generation fixed in Group Manager
  - Hide passwords in facility commands in CLI

- Performance:
  - Remove semaphores from Production Planner
  - Retries added for DB transactions failing due to isolation Repeatable Read
  - Handling of database transactions reworked

- Minor fixes:
  - Missing error codes corrected
  - Documentation corrected and updated
  - Log and help messages improved
  - General code cleanup and in-code documentation update
  - Increase of database connection limit in PostgreSQL image
  - Selection policies: ClosestStart/StopValidity corrected
  - ProductQueryService: Unwanted query updated fixed
  - GUI: Retrieval of order state fixed
  - PRIP API: GeoFootprint as LineString for invalid polygons
  - AUXIP Monitor: Change HTTP client library
  - Storage Manager: AWS SDK dependencies updated, code of first implementation disabled

A new CLI client has also been provided, which must be used with all prosEO instances using prosEO 0.9.5.

## 2023-03-16: A new version (0.9.4) of prosEO has been released.

This version has the following changes:
- GUI Usability:
  - Order of menu items in order menu changed,
  - Grafana dashboards added for monitoring (at endpoint ".../proseo/grafana", requires separate authentication for now),
- Performance and technical improvements:
  - Database model updated (entity naming improved, Github #134),
  - Order cleanup split in separate transactions per order (Github #183),
  - HTTP connection timeout in BaseWrapper implemented (Github #153),
  - Production Planner offers choice between synchronous and asynchronous planning,
  - Separate database transactions for facility information in Production Planner,
  - Performance in order closing improved in Production Planner,
- Functionality:
  - New implementation for Storage Manager,
  - More checks for mandatory fields and "null" values for lists in REST APIs (Github #129, #174),
  - GeoFootprint field added to PRIP API (PRIP ICD issue 1.9),
- Bug fixes:
  - Mission deletion function corrected,
  - Publication time truncated to milliseconds in Ingestor (PDGSANOM-9794),
  - Fixed error in GUI, which led to the suppression of selection rules valid for all configured processors
  - Ingestor now skips synchronization with Production Planner, if no Planner is configured,
  - Fixed error in BaseWrapper, which led to a wrong Job Order file being handed over to the processor CFI,
  - Some messages fixed
- Documentation:
  - Updates to deployment READMEs (not a functional change).

A new CLI client has also been provided, which must be used with all prosEO instances using prosEO 0.9.4.

## 2022-11-14: A new version (0.9.3) of prosEO has been released.

This version has the following changes:
- GUI Usability:
  - Filter for "COMPLETED" jobs now also includes "CLOSED" jobs,
  - Column headers for start and stop times differentiated between sensing start/stop times (at job level) and processing start/stop times (at job step level),
  - Retrieve log files from running jobs faster by getting them directly from Kubernetes without database access,
  - Display of selection rules by mode and configured processor,
- Performance and technical improvements:
  - Performance improvements in Production Planner by using native queries with scalar results instead of retrieving complete objects,
  - Performance improvement in Production Planner (expected) when closing processing orders,
  - Use of AWS S3 Transfer Manager (V1 API) for multi-threaded product download in Storage Manager,
  - Logging unified with centralized repository for messages,
- Functionality:
  - Value type for product attributes corrected in PRIP API,
- Bug fixes:
  - Synchronize product metadata updates in Ingestor with Production Planner (addresses concurrent database update issue in VDAFOP wrapper),
- Documentation:
  - Updates to deployment READMEs (not a functional change).

A new CLI client has also been provided (unchanged w.r.t. CLI version 0.9.2 except for the logging, but should be used if on CLI version 0.9.1 or earlier).

## 2022-09-08: A new version (0.9.2) of prosEO has been released.

- GUI Usability:
  - Job state selection changed to menu style,
- Performance improvements:
  - Keep the dispatch cycle in the Production Planner from checking job steps while the finishing of job steps runs,
- Bug fixes:
  - Bug in jump from dashboard to job step in order fixed in GUI,
  - Behaviour for order closing corrected in CLI.


## 2022-09-01: A new version (0.9.1) of prosEO has been released.

This version has mostly fixes for bugs and performance in the backend services and a few functional changes. The most notable are:
- Functionality:
  - Filtering of jobs by completion state added to GUI.
  - Display current prosEO (GUI) version in the footer.
- Usability:
  - Job steps within jobs are now planned and released in ascending order of database ID for a more predictable planning/releasing progress.
  - Job steps can be grouped in blocks for handling in the same database transaction during order planning and release.
  - When refreshing an order detail page, the currently selected page stays selected.
- Performance improvements:
  - Speed improvements for order releasing in the Production Planner.
  - Dispatcher cycle does not run concurrently to order releasing in Production Planner.
  - Improved retry functionality when accessing an S3 backend storage from the Storage Manager.
- Bug fixes:
  - Improved handling of semaphores in Production Planner.
  - Cache clean-up now relies on cached file sizes instead of (inaccurate) current operating system info in Storage Manager.

## 2022-07-27: A new version (0.9.0) of prosEO has been released.

This version has some functional enhancements and some bug fixes in the backend services. The most notable are:
- Functionality:
  - Footprints and "IN" operator added to PRIP API.
- Usability:
  - Jobs are now planned and released in ascending order of sensing start time for a more predictable planning/releasing progress.
  - Job step logs can now be downloaded directly to the local workstation (and are not transmitted for all job steps on each display of a processing order).
  - Messages for CFI wrappers improved.
- Performance improvements:
  - Closing a processing order removes all links to input products, reducing the amount of links between products and the job steps that require them as input.
  - Avoid locks in Production Planner caused by concurring planning and releasing threads.
  - Some of the automatic prosEO-internal triggers are now configurable and can be switched off.
- Bug fixes:
  - Several bug fixes in the PRIP API, which surfaced during tests for Sentinel-1B and for Sentinel-5P.
  - Showing jobs by state in the CLI now works.
  - Processing orders can now be generated for orbit sequences spanning the 9999/10000 border.
  - Boundary case error in ValIntersect/LatestValIntersect selection policies fixed.
  - Developer documentation updates: During several new installations the README files (especially for single-node deployment) were clarified and enhanced.
  - Automatically generated documentation of the CLI syntax added on Github (https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html).
