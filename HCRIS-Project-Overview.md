# Purpose
The purpose of this project is to provide an easy-to-use Python package that creates extracts of public CMS data.

# Project Phases
1. This is an item.
1. This is another.
1. Publish Python package.


# Package Structure

## hcris.check_update
This function finds which CMS files have been updated (re-released) since the last MySQL database load.

Inputs: {database location, login credentials} -or- already open database connection
Output: list of out-of-date files

### Pseudo Code
 - fetch list of revisions
 - pull data on last updates from CMS
 - compare lists
 - create list of mismatches

## hcris.load
## hcris.extract
## HCRISDatabase
## Supporting Functions