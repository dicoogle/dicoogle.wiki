This page will describe the latest web service API, and is currently a work in progress. 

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

**GET** `/search`
 - _keyword_  : Boolean
 - _query_    : String
 - _provider_ : String[]

Search the DICOM metadata, perform queries on images.

Sample:  
`?advq=StudyDate:[20141101 TO 20141103]`  
Expression Combination:  
`?advq=StudyDate:[20141101 TO 20141103]  AND Modality:CT`  

**Result - JSON**: [QIDO](ftp://medical.nema.org/medical/dicom/final/sup166_ft5.pdf)