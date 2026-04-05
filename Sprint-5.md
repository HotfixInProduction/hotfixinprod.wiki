# Sprint 5 (Mar 9 – Mar 22)

## Sprint goal
The goal of this sprint was to enhance the campus navigation system. We focused on fully implementing indoor navigation, improving route visualization, supporting multiple transportation modes, and integrating Google Calendar for upcoming classes. We also aimed to refine the UI, map data, and overall user experience.

## Sprint summary
During this sprint, the team focused on the following:

### Indoor Navigation
- Added shortest path logic for routes within the same floor.  
- Connected indoor navigation with outdoor maps for cross-building paths.  
- Extended routing logic to support multi-floor navigation.  
- Displayed routes on floor plans with floor-by-floor visualization.  
- Updated building and floor plan data for more accurate routing.  

### Points of Interest (POI)
- Tagged POI nodes and added icons on indoor maps.  
- Displayed detailed POI information to improve usability.  

### Transportation & Route Visualization
- Added Concordia shuttle routes and other transport options.  
- Improved route visualization with color-coding by transport type.  

### Calendar Integration
- Pulled user calendars from Google Calendar.  
- Extracted classroom locations from events to support navigation.  

### UI & Map Improvements
- Updated UI mockups and interaction flows based on previous feedback.  
- Refined building polygons and floor plan data.  

### Testing & Quality
- Implemented end-to-end tests for multiple user stories.  
- Fixed SonarCloud issues and improved code quality.  
- Prepared usability testing for indoor and multi-floor navigation. 

## Sprint Stats

| Story ID | Planned USP | Status|
|----------|-------------|--------|
| 4.3        | 3         |  DONE|
| 4.4        | 8          |  DONE|
| 4.5        | 11         |  DONE|
| 4.6        | 11         |  PUSHED TO SPRINT 6|
| **Total**| **33**     |    **30**    |

For US 4.6, out of the planned USP: 
- Completed = 8
- Pushed to Sprint 6 = 3

Sprint velocity: 29

## Burndown

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/e872b9b9-5942-4f1a-9b02-a1d20a12ae4f" />


## Sprint Retrospective
<img width="1305" height="831" alt="image" src="https://github.com/user-attachments/assets/788bbc62-b74b-4137-aedd-d9fc9ef5f800" />


## What should we keep doing in the next sprint?
- Thorough and respectful code reviews
- Plan the tasks to be more spread out and done in an order rather than all towards the end (lower merge conflicts)
- Testing features locally more thoroughly before pushing
- Keeping a shared knowledge base for common solutions and fixes
- Communicate current status and updates of each user story on Discord
- Making sure that what is written for the user fully gets implemented
- Planning through Discord and doing in-line code reviews

## What should we start doing in the next sprint?
- Dedicate more time for debugging and fixing issues
- Adding a "I'm blocked" emoji system in Discord so people don't suffer in silence
- Communicate faster after PRs are created
- Work on tasks as soon as the sprint starts, especially completing feature implementation early so we have time to bugfix and hotfix
- Schedule meetings to explain what was done in a PR to the person who has to build on it
- Set deadlines for each task
- Working on wiki tasks in parallel with coding tasks
- Making sure wiki is properly documented as the task is completed rather than waiting till the end

## What should we stop doing?
- Working on features late
- Rushing PRs close to deadlines
- Working in isolation for too long
- Making large PRs that are hard to review
- Merging without proper testing
- Slow documentation updates when implementing changes
- Working on tasks at the very last minute
- Completing tasks last minute
- Arriving to meetings late and having to repeat what was said earlier. Also, no last minute changes to meeting hours

## What should we do more of?
- Communicating dependency risks early in the sprint
- Proactively @mentioning reviewers when a PR is ready on Discord
- Using your GitHub mailbox more proactively
- Collaborating (pair programming) on tricky parts
- Sharing quick demos or screenshots during the sprint to track progress
- In-line code reviews and suggesting ways to refactor code
- Feedback during code reviews that have meaning and show depth
- More discussion about specifics regarding features in certain user stories. Need to suggest more refactoring when reviewing PRs

## What should we do less of?
- Underestimating the time it takes for code reviews and QA when planning our sprint capacity
- Overloading the end of the sprint
- Leaving last-minute work to the end of the sprint


## Challenges & Adjustments 
- **Indoor Navigation:** Reorganizing building and floor plan data for multi-floor and cross-building routing was complex.  
- **Calendar Integration:** Parsing classroom locations from different event formats required regex handling.   
- **UI & Map Data:** Ensuring accurate floor plans and building shapes took extra time due to inconsistencies in previous data.  
- **Testing & Quality:** Writing end-to-end tests for multi-floor paths and fixing SonarCloud issues slowed progress, but improved system stability.  

## Product owner feedback
* Plan for refactoring dedicated efforts in sprint 6
* Focus more on review detail in the next sprint as you will have more logic to be implemented
* Make sure to cover all the USs with E2Es by the end of the next sprint
* Add mockups for outdoor POIs before the start of sprint 6
* Try switching to a usability testing framework for the application instead of figma. If not, find issues that has counterparts in the application
* Define concrete usability testing tasks
* Fine-tune nodes in indoor navigation for a more clean indoor directions
* Add indoor POIs for all of the floors
