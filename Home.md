Welcome to the dicoogle wiki!

# Development workflow conventions

**Main Branches**

| Name | Category | Description |
|----------|--------------|------------------------------------------------------------------------|
| master | Release's Branch | Dedicated to stable and tested releases |
| dev | Development Branch | Dedicated to tested functionality and bug fixes |
| other branches |  | Dedicated to the remaining development stages |

**Add your contribution to a separate branch**
* Fork your contributions direcly from dev branch
* Allways follow our branch naming conventions
* Allways check for pre-existing branches that might be suitable to hold your constributions

**Do not merge your contribution direcly to /dev or /master**
* Allways create a pull request, other peer will test and merge your contributions
* Pull requests should allways target /dev

# Branch naming conventions

Each branch name is composed of the following:

**category**/_name_

The possible categories are listed below.

| Category | Description |
|----------|--------------------------------------------------------------------------------------|
| bug | Bug fixing |
| imp | Improvement on already existing features |
| new | New features being added |
| wip | Works in progress - Big features that take long to implement and will probably hang there |
| junk| Throwaway branch created to experimentation|

The name should be concise, and directly represent what the branch solves.

Some examples:

bug/issue234

bug/fixeditdb

new/statistics

junk/tryingboostrap3