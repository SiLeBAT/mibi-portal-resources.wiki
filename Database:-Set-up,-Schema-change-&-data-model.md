# Database set-up from scratch
To create a DB containing all the master-data from scratch please run the
migration scripts in sequence, starting with the `initialImport.sh` script and the
master-data tag v0.1.0 & then continuing on with successive `migrate.sh` scripts
(as indicated by the incrementing directory names) and appropriate master-data
(tag found in the comments of the `migrate.sh` scripts)
e.g.
1) Run initial/initialImport.sh with master-data tag 0.1.0
2) Run to1.0.0/migrate.sh with master-data tag 1.0.0
3) ...

# Database Schema change 
Whenever new master-data is added to the DB or the schema of an model changes
from one version of the MiBi-portal server to the next, a database migration
script needs to be supplied.
The shell script, named `migrate.sh` should be placed in a sub-directory of the
`admin-util/migration` directory and named: `to{$newVersionNumber}`, where the
variable `{$newVersionNumber}` is the SemVer number of the new version.
The `migrate.sh` script should contain a comment informing the user what version
of the master-data the script should be run with.  Any additional helper scripts
should also be placed into this directory and executed programmatically from
the `migrate.sh` shell script.
When executing the `migrate.sh` script, the appropriate `NODE_ENV` variable should be set, e.g.
`````
>NODE_ENV=qa ./migrate.sh
`````
The appropriate commit in the master-data should be tagged as part of the release cycle.

Please note that there are Jenkins Jobs that will perform the DB migration automatically:
1. mibi-portal db migration QA
2. mibi-portal db migration PRODUCTION


## The Mibi-Portal data model - version 0.1
![ERD.v.0.1](https://github.com/SiLeBAT/mibi-portal-resources/blob/master/ERD.0.1.png)