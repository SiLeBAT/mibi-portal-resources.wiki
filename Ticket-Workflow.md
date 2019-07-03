## Ticket types
|Label|Description|Colour|
|-----|-----------|------|
|Breaking Change| Ticket breaks the API & therefore requires new Major version|#ff00ff|
|Bug|A bug.  Is allowed to go straight to the top of the Product Backlog. Tickets of this type require a new Patch version|#ee0701|
|DB update| This Ticket requires an update to the db (usually includes a migration script entry)|#bfdadc|
|Devops|This is a devops & infrastructure related ticket|#92efeb|
|Discarded|This ticket has been discarded|#5319e7|
|Duplicate|This ticket is a duplicate. It should be closed and the duplicate should be linked in a comment|#cccccc|
|Epic|A grouping of related tickets|#3E4B9E|
|production|This ticket affects the PRODUCTION system & therefore master branch|#0eba17|
|Refactoring|This ticket is for developers only||
|Regression|A regression bug - this feature used to work|#ff2f5f|
|release-XXX|This ticket affects the release branch with the version number XXX|different depending on release version number|
|Story|This is a User story describing a feature request.  Tickets of this type require a new Minor version|#e5982b|
|Task|This is a (mostly) technical task which is neither a bug nor a feature (e.g. urgent refactoring). Ticket of this type should be kept to a minimum - most refactoring should be done within Bug or Story tickets|#1d76db|
|Twin|This is a ticket affecting both the client and the server repositories|#e99695|
|Future-proof| This ticket describes an idea or innovation that might be of interest |#f7e68f|


## Ticket states
- New Issue
- Icebox
- Refactoring
- Product Backlog
- In Progress
- Code Review
- Review/QA
- Done
- Closed

## Ticket state transitions
* **New Issue -> Product Backlog**  
Grooming of the 'New Issue' Tickets by product owner and involved developers.  
Order in the Product Backlog shows the priority of a ticket and is defined by the product owner
* **New Issue -> Icebox**  
If the outcome of the grooming results in a 'nice to have' feature but unclear if it will be implemented
* **Refactoring -> In Progress**  
Entered and administrated by developers according to their needs. Only one Refactoring Ticket at a time is allowed in In Progress
* **Product Backlog -> In Progress**  
Done by each Developer
* **In Progress -> Code Review**  
Done by each Developer after implementing a ticket, [our Git Workflow](https://github.com/SiLeBAT/mibi-portal-resources/wiki/Git-Workflow)
* **Code Review -> Review/QA**  
Done by each Developer after the Code Review accepts the implementation of the feature
* **Review/QA -> Done**  
Product Owner tests the implemented feature and moves the ticket to 'Done' if the feature is accepted.