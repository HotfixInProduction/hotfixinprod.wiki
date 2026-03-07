# Sprint 2 (Jan 25 – Feb 8)

## Sprint goal
Sprint 2 focused on implementing the initial core functional features related to campus navigation and map interaction. The team's goal was to deliver the first working version of the system that allows users to view campus maps, distinguish campus buildings, switch between campuses, and detect their current location while also establishing an initial testing process.

## Sprint summary
During this sprint the team focused on:

- Implementing campus map visualization and distinguishing Concordia buildings visually
- Adding the ability to switch between SGW and Loyola campuses
- Integrating Google Location API and handling user location permissions
- Highlighting the user’s current building on the map
- Developing the searchable building selector and improving destination selection UI/UX
- Adding UI enhancements such as animations and layout refinements
- Preparing the Release 1 presentation and documenting quality measurements
- Creating UI mockups for upcoming Sprint 3 features

## Sprint Stats


## Burndown
<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/b20da85a-8af8-426b-8bf4-aad0e764d474" />

## Sprint 2 Retrospective

### Keep Doing
- Small, focused meetings
- Separating work into clearly defined tasks
- Communicating actively about pull requests

### Start Doing
- Assigning team members directly to user stories so they can break them down into tasks
- Updating task status more consistently to reflect real progress

### Stop Doing
- Completing fewer user stories than planned without rebalancing workload

### Do More Of
- Holding short meetings toward the end of the release for finalization
- Tracking progress more closely across all active user stories

### Do Less Of
- Allowing user stories to remain underdeveloped or insufficiently detailed before implementation

## Challenges & Adjustments

- **Map visualization and building data:** Ensuring all campus building coordinates were correctly represented required careful verification and iteration, as incorrect polygon rendering caused UI inconsistencies.

- **UI/UX refinements:** Improvements to destination selection, animations, and layout positioning (such as toggle placement) required multiple iterations to achieve acceptable usability.

- **Domain model and component diagram adjustments:** Feedback from the product owner required refining our domain model and component diagram, including initial class diagrams and considering potential design patterns.  

- **Task organization with increased scope:** With more user stories implemented compared to Sprint 1, tasks needed clearer ownership and status tracking to maintain visibility of progress.  

## Product Owner Feedback

The team should ensure that everyone arrives on time for meetings to maintain productivity and coordination. There is no need to explicitly define separate tasks for writing unit or integration tests or for reviewing other tasks, as these activities should be naturally integrated into the development workflow. In the mockups, an actual map should be used so that the interface resembles the real application as closely as possible. The class diagram must also be updated to reflect the recent refactorings made to the App. Additionally, an acceptance test (AT) should be added for each user story (US) in sprints 2 and 3 so they can be reviewed and signed. The interface should include an indicator displaying the names of buildings. Pull request (PR) descriptions should maintain a consistent level of detail, and all project discussions should be aggregated within PRs rather than on Discord to ensure they remain trackable. While Copilot can assist with reviews, every PR must still be reviewed by a human reviewer. Finally, code coverage results should be uploaded and tracked in Sonar.



