# Product Query and Download Guide (PRIP API Reference)

This page introduces the Production Interface Delivery Point (PRIP) API and shows, how it can be used to query products and to download them. For a full description of this API see the ESA document "Production Interface Delivery Point Specification" (ESA-EOPG-EOPGC-IF-3). The sections below provide an abridged summary of this document.

- [Introduction](#introduction)
- [Entity Description](#entity-description)
- [PRIP Request Examples](#prip-request-examples)
  - [Query Products Catalogue](#query-products-catalogue)
  - [Query Products Response](#query-products-response)
  - [Product Download](#product-download)


## Introduction

PRIPs are the first point of retrieval for newly published Sentinel data products and, as such, they are co-located
with the production service. They make new products available in the agreed packaged unit, with the products only being published
once the product package is fully available. The API and standard use scenario allow authorised users to discover, with a simple set of filters, the list of products which need to be retrieved in batches, for example since the last check, and then to perform the
downloads.

The nominal use scenario for discovery and download of products from a PRIP consists of the following steps:
- In the first step, the PRIP user uses the API to request a list of products currently available for download
  from the PRIP by sending a _GET Products List Query._ As PRIP users are in general systematic
  downloaders of all or a subset of Sentinel data products, these requests are sent regularly to ensure that
  a complete picture of all relevant published products is maintained at user-level. The query can include
  a filter by the content of the product name, and by publication time.
- In response, the PRIP uses the _GET Products List Response_ to provide the user with the requested list
  of products. For each product on the list, a limited set of product property metadata is provided.
- Following receipt of the query response, the PRIP user can optionally check if any of the
  products reported in the list have already been retrieved. Then, Product Download Requests are sent
  to the PRIP via the API for the required products. Products will be downloaded in the pre-defined
  packages for the particular mission and product type.
Please note that requests may be limited by a quota mechanism, e.g. limiting the user a maximum number of connections
in parallel or a maximum download volume per time unit (not yet implemented in prosEO).


## Entity Description

The `Product` and `Attributes` entities used in the PRIP API represents a combination of the information found in prosEO's `Product`, `ProductParameter` and `ProductFile` classes. All parameters of a product will be given as attributes in the Product List Response, but some properties of the `Product` class will also be provided as attributes in the response body.

The PRIP `Product` entity contains the following properties:
- `Id`: A universally unique identifier (UUID). The Id is a **local** identifier for the product instance
  within the PRIP, assigned by the Production system.
- `Name`: The name of the data file
- `ContentType`: The MIME type of the product (always `application/octet-stream` in prosEO, since prosEO does not differentiate the
  MIME types of data files)
- `ContentLength`: Actual size in bytes (B) of the downloadable file
- `OriginDate`: Timestamp recording when the entire downlinked raw data for the downlink session containing the data take is available
  at the acquisition interface point
- `PublicationDate`: Publication date and time of the data file (time at which the file becomes visible to the user)
- `EvictionDate`: Date when the data file will be removed from the rolling archive
- `Checksum`: List of the known checksums for the product’s physical date, each consisting of:
  - `(Algorithm`: The checksum algorithm (at least an MD5 checksum will be given)
  - `Value`: The checksum value (may use uppercase or lowercase characters in hexadecimal values!)
  - `ChecksumDate`: The date and time when the checksum was computed
- `ContentDate`: The sensing range period, consisting of:
  - `Start`: Sensing start time
  - `End`: Sensing stop time
- `ProductionType`: Type of production, which produced the product,
  one of `systematic_production`, `on-demand default` or `on-demand non-default`
- `Footprint` (deprecated): Geographical product footprint as OData LineString or Polygon in string format
- `GeoFootprint`: Geographical product footprint as structured object
- `Attributes`: Additional product attributes (including all prosEO product parameters), each consisting of:
  - `Name`: Name of the attribute
  - `ValueType`: Attribute data type
  - `Value`: Attribute value

## PRIP Request Examples

TODO

### Query Products Catalogue

TODO


### Query Products Response

TODO


### Product Download

TODO
