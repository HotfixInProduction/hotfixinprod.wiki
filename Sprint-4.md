# Sprint 4 (Feb 22 – Mar 08)

## Sprint goal
The goal of Sprint 4 was to improve the campus navigation system by adding indoor navigation features and making route visualization clearer and easier to follow. During this sprint, we also improved the calendar feature by connecting it to the user’s Google Calendar so their upcoming events could be retrieved and the next class could be displayed in the app. Another focus was supporting additional transportation options, such as the Concordia shuttle service, while refining map data and route information to make navigation across campus more accurate and user-friendly.

## Sprint summary
During this sprint, the team focused on:

- implementing the shortest path logic for indoor navigation within the same floor of a building  
- integrating indoor path visualization so routes can be displayed directly on floor plans  
- refactoring the indoor map structure and floor plan data to better support indoor routing  
- adding the Concordia shuttle service as another transportation option in the navigation system  
- improving route visualization by using different colors and updating how routes are drawn depending on the transportation mode  
- improving the Google Calendar feature by retrieving the user’s calendars, allowing them to select which calendars to use, and preparing event data that includes classroom locations  
- improving building map data and polygon information to make the campus map more accurate  
- refining route direction information and making improvements to the map UI  
- updating UI mockups based on feedback from the previous sprint

## Sprint Stats

| Story ID | Planned USP | Status |
|----------|------------|--------|
| 2.6        | 5          |  DONE|
| 3.3        | 5          |  DONE|
| 3.4        | 5          |  DONE|
| 4.2        | 18          |  DONE|
| **Total**| **33**     |    **33**    |

Sprint velocity: 33

## Burndown

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/9a7b2a92-cda4-4f95-8be3-3a51dc293b23" />


Will be updated March 09 2026, software needs a day's delay to calculate properly

## Sprint Retrospective
<img width="1620" height="765" alt="image" src="https://github.com/user-attachments/assets/213f420b-d44e-42bb-abac-3cfcbe0dbf0a" />

### Keep Doing
 

### Start Doing


### Stop Doing


### Do More Of
 

### Do Less Of


## Challenges & Adjustments 

- **Indoor navigation implementation:** Implementing the shortest path logic for indoor navigation and connecting it with the floor plans required reorganizing how building and map data were structured in the system.

- **Calendar event parsing:** Extracting classroom locations from Google Calendar events required creating and testing regular expressions (regex) to correctly identify course codes and room locations from different event titles and formats.

- **Transportation integration:** Adding support for the Concordia shuttle and multiple transportation modes required updating the route rendering logic and adjusting how routes are displayed on the map.

## Product owner feedback

