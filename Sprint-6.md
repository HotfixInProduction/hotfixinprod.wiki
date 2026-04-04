# Sprint 6 (Mar 23 – Apr 5)

## Sprint goal
The goal of this sprint was to complete indoor navigation across buildings, introduce outdoor Points of Interest (POIs) and routing, improve overall usability of the application, and improve testing and code quality. We also focused on making the UI/UX more user-friendly, fixed major bugs, and validating the system through usability testing.

## Sprint summary
During this sprint, the team focused on the following:

### Indoor Navigation
- Completed room-to-room navigation including directions between buildings. 
- Implemented automatic map view switching between indoor and outdoor segments.
- Displayed route instructions segmented by navigation type: indoor or outdoor.
- Improved indoor navigation flow and selection process.
- Fixed issues with floor plans, indoor paths, and room parsing.

### Outdoor Points of Interest (POI)
- Implemented filtering and display of nearby outdoor POIs.
- Added POI information panels with relevant details.
- Integrated POIs into the directions system as valid destinations.
- Extended routing to support navigation to outdoor POIs.

### Directions and Routing Improvements
- Added directions from current location to classroom and room-to-room navigation.
- Improved route consistency and reduced incorrect/multiple route rendering.
- Fixed issues where routes bypassed the intended navigation flow.
- Enhanced interaction between map selection and directions system.

### UI and UX Enhancements
- Reworked Start/Destination Picker UI for better usability.
- Improved bottom navigation bar design.
- Fixed UI issues such as overlapping paths, missing buttons, and blocked interactions.
- Resolved accessibility toggle visibility issues.

### Testing and Quality
- Implemented end-to-end tests for user stories.
- Conducted full-scale usability testing.
- Created usability test reports and updated documentation.
- Updated code quality and security reports.
- Fixed multiple bugs affecting navigation, UI behavior, and state handling.


## Sprint Stats

| Story ID | Planned USP | Status|
|----------|-------------|--------|
| 3.5        | 4         |  DONE|
| 4.6        | 4          |  DONE|
| 5.1        | 4         |  DONE|
| 5.2        | 3         |  DONE|
| **Total**| **15**     |    **15**    |

Sprint velocity: 15

## Burndown



## Sprint Retrospective
<img width="1588" height="650" alt="image" src="https://github.com/user-attachments/assets/d6b7657c-7d64-4aa0-a0f0-5a3e72a80d5d" />


### What should we keep doing in the next sprint?
- Thorough and respectful code reviews
- Plan the tasks to be more spread out and done in an order rather than all towards the end (lower merge conflicts)
- Testing features locally more thoroughly before pushing
- **Keeping a shared knowledge base for common solutions and fixes**

### What should we start doing in the next sprint?
- Dedicate more time for debugging and fixing issues.
- Adding a "I'm blocked" emoji system in Discord so people don't suffer in silence.
- Communicate faster after PR are created
- Work on Task as soon as the Sprint starts, especially completing feature implementation early so we have time to bugfix and HOTFIX
- **Scheduling mid-sprint check-ins to catch issues early**

### What should we stop doing?
- Working on features late
- Rushing PRs close to deadlines
- Working in isolation for too long
- Making large PRs that are hard to review
- Merging without proper testing
- **Skipping documentation updates when implementing changes**

### What should we do more of?
- Communicating dependency risks early in the sprint
- Proactively @mentioning reviewers when a PR is ready on Discord
- Use your github mail box more proactively
- Collaborating (pair programming) on tricky parts
- **Sharing quick demos or screenshots during the sprint to track progress**

### What should we do less of?
- Underestimating the time it takes for code reviews and QA when planning our sprint capacity
- Overloading the end of the sprint
- **Postponing discussions about design decisions until late in the sprint**


## Challenges & Adjustments 
- **Indoor Navigation:** Handling cross-building and multi-floor routing required careful coordination between indoor and outdoor systems.  
- **UI/UX Consistency:** Parsing classroom locations from different event formats required regex handling.   
- **UI & Map Data:** Ensuring smooth interaction between map layers, overlays, and navigation flows introduced multiple edge cases.  
- **POI Integration:** Integrating POIs into both filtering and routing systems required restructuring parts of the directions logic.  

## Product owner feedback

