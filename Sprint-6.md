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

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/ea155305-6a62-4e0b-9bd8-dcf863e0d4f1" />


## Sprint Retrospective
<img width="1018" height="666" alt="image" src="https://github.com/user-attachments/assets/1f308e8e-2cd5-4522-b17f-04ea94868fdc" />

### What should we keep doing in the next sprint?
- Keep working earlier on tasks and feature implementation and continue reviewing each others work. It increases quality.
- In line code reviews as we caught alot of refactoring oppurtunities due to them
- communicating progress regularly on the team's discord
- Continue reviewing bugs and review the app and wiki
- More bug fixes regarding the usability testing results
- Ask for help sooner instead of being stuck too long
- Keep PR summaries detailed so it's easier to review

### What should we start doing in the next sprint?
- Start enforcing a rule where you cannot start coding a new ticket if you currently have a PR waiting for review. Go review someone else's code instead.
- closing small unfinished tasks earlier before the sprint ends.
- Catching edge cases early in development
- Adding more logging for easier debugging
- Split bigger tasks into smaller chunks before starting
- Try to review at least one PR each day

### What should we stop doing?
- Letting PRs sit too long without review
- Doing last-minute fixes right before deadline
- Adding more people to review PRs and adding small comments in some issues for better comprehension
- change weekly meetings time sporadically. A little more heads up would be better
- Working in isolation for too long
- communicating later than earlier when blocked
- Jumping into implementation without thinking through the approach
- Making small changes without documenting them

### What should we do more of?
- Quick review on PR's
- Recap with the whole team on the status of the project, so everyone is on the same level.
- More reviewers on some PR and more discussion as well
- writing unit tests before actually implementing the features
- Add more screenshots in the summary of PRs. It gives an idea of where in the code to look at for the reviewer.
- checks before merging PRs.
- Linking PRs to their GitHub issue
- Work together on harder tickets instead of doing everything solo
- Give quick updates during the sprint when progress is made

### What should we do less of?
- Multitasking across too many tickets
- Last-minute reviews
- Letting PR's unreviewed for too long
- switching between unfinished tasks.
- Waiting until the end of the sprint to close finished tasks
- Procrastination
- Delaying tasks until later in the sprint
- Leaving minor issues unfixed for too long


## Challenges & Adjustments 
- **Indoor Navigation:** Handling cross-building and multi-floor routing required careful coordination between indoor and outdoor systems.  
- **UI/UX Consistency:** Parsing classroom locations from different event formats required regex handling.   
- **UI & Map Data:** Ensuring smooth interaction between map layers, overlays, and navigation flows introduced multiple edge cases.  
- **POI Integration:** Integrating POIs into both filtering and routing systems required restructuring parts of the directions logic.  

## Product owner feedback
- Add mockups for settings view (outdoor POIs slider)
- Provide explanation (and screenshots) on how you have translated the usability testing results to issues
