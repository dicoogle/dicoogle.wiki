This page will describe the latest web service API.

This page is currently incomplete. In order to have a more complete list of what operations can be made through Dicoogle's web services, please see the JavaScript client's API documentation [here](https://bioinformatics-ua.github.io/dicoogle-client-js/).

## User Access / Profile

#### Login:

**POST** `/accounts/login`
 - _user_
 - _pass_

#### Logout:

**POST** `/accounts/logout`

#### User accounts, create, remove, etc.

**CRUD** `/accounts/user`

## Access and Search

#### Search:

Search the DICOM metadata, perform queries on images.

**GET** `/search`
 - _keyword_  : Boolean
 - _query_    : String
 - _provider_ : String[]

Sample:
`?query=StudyDate:[20141101 TO 20141103]`  
Expression Combination:  
`?query=StudyDate:[20141101 TO 20141103]  AND Modality:CT`  

**Result - JSON**:

`{ results: {uri: string, fields: object} }`

#### Dump:

Perform a dump of a DICOM object's metadata.

**GET** `/dump`
 - _uid_ : String -- the DICOM object's identifier

**Result - JSON**: [QIDO](ftp://medical.nema.org/medical/dicom/final/sup166_ft5.pdf)

#### WADO:

Obtain the full DICOM image.

**GET** `/wado`
 - _uid_ : String -- the DICOM object's identifier

**Result - JSON**: [WADO](http://medical.nema.org/Dicom/2011/11_18pu.pdf)

#### Export:

Export the query results to a particular format.

**GET** `/export`
 - _format_ : String -- one of the formats "CSV", "TSV"
 - _query_ : String -- the query text
 - _keyword_ : Boolean -- whether the query text is keyword based
 - _provider_ : String[] -- the query source providers to consider in the query

#### Providers:

Obtain the list of providers (plugins) installed in the system.

**GET** `/providers`
 - _type_ : String -- the type of providers, one of "query", "storage", "index" or "web services" (default is "query")
 - _enable_ : Boolean -- whether to only show enabled providers (default is **true**)

Examples:
http://localhost:9000/search?query=antonio
http://localhost:9000/image?SOPInstanceUID=1.2.392.200036.9116.4.1.5055.1166.7.3007.1.131017
http://localhost:9000/dump?SOPInstanceUID=1.2.392.200036.9116.4.1.5055.1166.7.3007.1.131017