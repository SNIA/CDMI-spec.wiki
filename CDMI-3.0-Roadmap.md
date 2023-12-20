The following work items are listed for discussion for CDMI 3.0:

* Problem Details
    * Follows RFC 7807
    * Generated from JSON documents describing a request schema + a state schema -> problem detail
* Formal JSON schemas for each CDMI object
    * Can be used for request filtering
    * Built from problem details
* OpenAPI specification
    * Built from problem details
    * Requires breaking changes to query parameters
* Relax object identifiers
    * Barrier to entry that limits feature adoption
* Enhanced document auto-generation
    * Generate HTTP operation text from specification