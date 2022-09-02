# News

### 01/09/2022 A new version (0.9.1) of prosEO has been released.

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

### 27/07/2022: A new version (0.9.0) of prosEO has been released.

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
