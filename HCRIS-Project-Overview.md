# Purpose
The purpose of this project is to provide an easy-to-use Python package that creates extracts of public CMS data.

# Project Phases
1. Update database build functions (load, HCRISDatabase, and supporting) given downloaded data.
1. Update extract function and supporting.
1. Add check_update ability.
1. Add data download functionality.
1. Incorporate selective database overwrite into load.
1. Publish Python package.


# Package Structure

## hcris.check_update
This function finds which CMS files have been updated (re-released) since the last MySQL database load.

### Inputs
 - {database location, login credentials} -or- already open database connection

### Output
 - list of out-of-date files

### Pseudo Code
 - fetch list of revisions
 - pull data on last updates from CMS
 - compare lists
 - create list of mismatches

## hcris.load
This function loads data downloaded from CMS website into MySQL database(s).

### Inputs
 - {database location, login credentials} -or- already open database connection

### Output
 - Updated MySQL database(s)

### Pseudo Code
<pre><code>if database not exists:  
    create database (optional name input)  
files = hcris.check_update(connection)
for each file in files:
    data = hcris.helper.download(file)
    hcris.helper.load_file(data)</code></pre>

## hcris.extract
This function extracts data from an existing MySQL database of public CMS data into a rectangular CSV file based on a user-input variable lists.

### Inputs
 - list of extract variables: [varname, wksht, row, col]
 - path for CSV output

### Output
 - CSV with extract data

### Pseudo Code
 - check for MySQL server
 - check if database exists
    - if no throw error with setup instructions
 - check if data is up to date (maybe optional if not fast)
    - if no give option to do so --> hcris.load
    - if choose no give option to abort
 - select data (MySQL command)
 - save to CSV (MySQL command)



## HCRISDatabase
## Supporting Functions