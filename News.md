# News

### 27/07/2022: A new official version (0.9.0) of prosEO has been released.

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
