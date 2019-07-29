# Introduction
Detailed here are the specifics of our Scrum.  For a general introduction check out here: https://en.wikipedia.org/wiki/Scrum_(software_development)#Sprint

The software team operates over one Sprint cycle, combining the development of both the mibi-portal and the fcl-portal.
The cadence is set to 2,5 weeks, staring on a Friday with the Sprint Planning meeting and ending on a Wednesday two and a half weeks later with the Sprint Review and Retrospective.
A developer working full-time should therefore manage approximately 72 man-hours of work during one sprint (assuming a daily focus of 6 hours).

# Roles
|Project|Product Owner (PO)|Scrum Master (SM)|Development Team (Devs)|
|-------|-------------|------------|----------------|
|MiBi-Portal|AF|DT|AF, DT, BL, MR, IG|
|fcl-Portal|MG|DT|MG, DT, BL, MR, IG, AF|

# Events

## Grooming (Friday)
* Go through Tickets in the New Issues lane and groom. During the grooming process, the ticket details are discussed and enough information regarding the desired feature is gathered to allow for the developers to estimate the feature.
* Tickets in New Issues are then moved and prioritized by the Product owner to it's appropriate place in the Product Backlog (PB). That is the ordering of tickets in the PB is determined by the Product owner.
* Tickets in the Bug and Technical Backlog are prioritized.
* Tickets in the Product, Bug and Technical Backlog are estimated using Planning poker.
* The goal of the grooming is to have a full enough PB to cover ~2 Sprints.

## Sprint Planning (Friday)
* Once the Product Backlog is sufficiently full (~2 Sprints), tickets for one Sprint are moved into the Sprint Backlog and assigned to the developers.
* If need be, a Story ticket can be sub-divided into technical subtasks.
* Some tickets (decided during the planning) from the Bug and Technical Backlog are also moved to the Sprint Backlog and assigned to a developer.

## Daily Scrum (Daily 11am)
* Take place daily @TBD.
* What did I complete yesterday that contributed to the team meeting our sprint goal?
* What do I plan to complete today to contribute to the team meeting our sprint goal?
* Do I see any impediment that could prevent me or the team from meeting our sprint goal?

## Sprint Review and Retrospective (Wednesday)
* Each member of the dev team presents the completed User story to the rest of the team, using the QA server. 
* Sprint Retrospective: What went well during the sprint? What did not go well? What could be improved for better productivity in the next sprint?

## Board lanes

### New Issues
* Tickets: User Stories, non-technical Tasks
* Created by: Product Owner
* Grooming: 
  * Discussed, estimated, prioritized
  * Splitted in sub User Stories if necessary
  * Moved to: Product Backlog by Product Owner

### Bug Backlog
* Tickets: Bug tickets
* Created by: Product Owner, Developers
* Grooming: Discussed, estimated, prioritized
* Sprint Planning:
  * Moved to: Sprint Backlog by Developers
  * Assigned to a developer

### Technical Backlog
* Tickets: Refactoring Tickets, technical Tasks
* Created by: Developers
* Grooming: Discussed, estimated, prioritized
* Sprint Planning:
  * Moved to: Sprint Backlog by Developers
  * Splitted in sub tasks if necessary
  * Assigned to a developer

### Product Backlog
* Tickets: User Stories
* Sprint Planning:
  * Moved to: Sprint Backlog by Developers
  * Splitted in sub tasks if necessary
  * Assigned to a developer

### Sprint Backlog
* Tickets: User Stories, Bugs, Refactoring Tickets, Tasks, Sub Tasks
* Moved to: In Progress by Developers

### In Progress
* Tickets: User Stories, Bugs, Refactoring Tickets, Tasks, Sub Tasks
* Moved to: Review by Developers

### Review
* Tickets: User Stories, Bugs, Refactoring Tickets, Tasks, Sub Tasks
* Moved to:
  * User stories, Bugs to QA by Developers
  * Refactoring Tickets, Tasks to Done by Developers
  * Sub Tasks to Closed by Developers

### QA
* Tickets: User Stories, Bugs
* Moved to: Done by Testers

### Done
* Tickets: User Stories, Bugs, Tasks, Refactoring Tickets

## Open Points
* Story points or hours for estimation?
* Definition of Done needed? 
* Definition of Ready needed?
* Acceptance criteria needed?
* Releases and Release Backlog
* Lost Thursday (2 Grooming sessions: fcl & mibi? Bug Triage?)
* Should Sprint Goals be defined?
* Should we add a documentation lane for modifying or add wikis and docs?
* Should we split Sprint planning in first Part with Product Owner (Picking tickets) and second part without Product Owner (Create Sub Tasks, Assign Developers to Tickets)?