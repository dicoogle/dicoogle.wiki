# How to create a new release?

## Update the version

All these operations has to be executed in the **master** branch.

### Git

When you intend to release, you need to do a tag.

### Maven

Use versions:set from the versions-maven plugin:

Set new version
mvn versions:set -DnewVersion=2.0.0-SNAPSHOT

Revert:
mvn versions:revert
Commit:
mvn versions:commit

## Deploy the SDK to our maven server

## Create installers