Discussion related to https://github.com/SNIA/CDMI-spec/issues/265.

Use cases
---------

* Users of CDMI frequently list the contents of containers, then have to get additional data for each child. For example, when displaying a "directory"-style listing.
* Users have also requested the ability to filter the contents of listings based on characteristics of children (contents of various fields)

This has overlap with exports and with query. Our response to this request in the past was to direct users and implementers to the "query" functionality in CDMI. However, since only a subset of CDMI implementations support query, this hasn't been a satisfactory answer for many end users.

The downsides to using exports are as follows:
1. The user has to create a new object
2. The user gets everything (all fields, always recursive)

The downsides of using query are as follows:
1. Query is a fairly heavyweight set of functionality, and is expensive for servers to implement and perform in its full generality
2. Query is built around long-running operations with persistent storage of results. This is partially addressed by the immediate query CDMI extension. 

Example of a request from a customer
------------------------------------

    > GET /cdmi/2.0.0/MyContainer/?parentURI&children=[objectName,objectID,metadata/cdmi_size] HTTP/1.1
    ­­> Host: cloud.example.com
    
    > Accept: application/cdmi­container
    <­­ HTTP/1.1 200 OK
    <­­ Content­Type: application/cdmi­container
    <­­
    <­­ {
    <­­     "parentURI" : "/",
    <­­     "children" : [
    <­­         ["red", "<id>", "8393894"],
    <­­         ["green", "<id>", "433253253"],
    <­­         ["yellow", "<id>", "113253"],
    <­­         ["orange/", "<id>", null],
    <­­         ["purple/" "<id>", null],
    <­­     ]
    <­­ }


This approach requires several changes to the CDMI specification:

1. A CDMI server has to support capabilities for extended container listing
2. A CDMI server has to detect the difference between a range and an array of requested field names in the children query parameter
3. A CDMI server has to handle both a children=<range> and/or children=<field list>
4. A CDMI server has to validate the provided children field list
5. A CDMI server has to return an array including the requested fields, in the order specified, for each child returned in the children field in the response body
6. A CDMI server has to return "null" if a requested field is not found for a given child
7. A CDMI server has to handle fields within JSON objects, specifically metadata - We need to specify the syntax for this, and if this results in new reserved characters for field names (which SNIA defines).

Discussion
----------

We should do a survey of what other cloud storage interfaces have done, and compare them with other standards in REST APIs.

Gary will put some notes together on this, and put them up on github in the wiki page: https://github.com/SNIA/CDMI-spec/wiki/Container-Deep-Enumeration-Extension.

Discussion about concerns of "one-off" use cases. What about the next one?
* This is why we didn't implement this specific approach the last time. Rather, we requested they use query for this feature.




