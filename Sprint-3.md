# Sprint 3 (Feb 9 – Feb 22)

## Sprint goal
The goal of Sprint 3 was to advance the campus navigation system by enhancing map interactivity, and improving user experience for route selection and calendar integration. The team aimed to deliver reliable and testable features, ensuring the system is ready for broader user acceptance testing.

## Sprint summary
During this sprint the team focused on:

- the building information display, including showing the current building and additional building details 
- improving route selection features, including start/destination selection and map directions
- handling location permissions and setting current building as the start location
- updating the weekly calendar UI for classes and connecting to Google Calendar
- enhancing map features, such as auto-zoom to route and building code label visibility
- supporting multiple transportation modes
- refining UI/UX elements, ensuring consistent labeling, route display, and building selection workflows

## Sprint Stats

| Story ID | Planned USP | Status |
|----------|------------|--------|
| 2.2      | 5          |   Done |
| 2.3      | 8          |   Done |
| 2.4      | 2          |   Done |
| 2.5      | 5          |   Done |
| 3.1      | 8          |   Done |
| 3.6      | 2          |   Done |
| 4.1      | 11          |   Done |
| **Total**| **41**     |    **41**    |

Sprint Velocity: 41 USPs

## Burndown
<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/0c011a57-2062-4991-b0dc-38c020c1d45b" />

## Sprint 3 Retrospective
<img width="1196" height="840" alt="image" src="https://github.com/user-attachments/assets/2f419ebd-a49f-493c-84b7-fd4640c4192b" />

## Keep doing:

- Maintain codebase and ensure that it runs smoothly.
- Successfully implement the planned functionality.
- Pull requests were more detailed, and team members exchanged information efficiently, so we continue working and communicating in this way.

---

## Start doing

- Our team communication increased participation and fast responses in the previous sprint, we need to start involving all members more to achieve more efficient results.
- There were frequent merge conflicts while implementing the Directions API changes, we need to communicate who is working on what and what PRs are under review better.
- Increase communication between user stories to better align development efforts.
- Plan task chronology more carefully (define what should be done first and what should follow).

---

## Stop doing

- Many tasks were sequential and dependent on one another, which created time constraints, we need to stop planning features that are not well connected to each other to prevent team members from straying from the main goals of the sprint.
- Some tasks lacked clarity, particularly regarding delivery estimates and dependencies, requiring additional clarification, this needs to be changed.


---

## Do more of
- Assign a tentative schedule so dependent tasks can begin and finish on time.
- Review task estimates and dependencies more thoroughly during sprint planning.

---

## Do less of
- Leaving tasks unclear or without enough clarification regarding delivery details.

## Challenges & Adjustments

- **Map visualization accuracy:** Ensuring route directions, building labels, and auto-zoom functionality worked consistently across campuses required iterative debugging.

- **Permissions handling:** Handeling user data with their consent.

- **Calendar integration:** Synchronizing with Google Calendar and displaying weekly schedules involved resolving API connection and UI issues. 

## Product Owner Feedback

Well done team, here are some notes for adjustments:

* Enrich and finalize class diagram 
* Prepare all the ATs for all the USs that (use the same naming as US)
* You can eliminate the dev branch to let sonar track your main
* Define some tasks for refactoring dedicated efforts. make sure to consider refactoring opportunities during PR review
* Increase the level of detail in PR review
* Sync mockups with the application (ideal to firstly design and then implement them)
* Find some bugs in main branch and add some tasks for them. You can report PR comments related to bugs too.
* Find a framework for usability testing
* Write your retro results in the documentation template format (5 columns)
* During the retro session, come up with solutions for the problems as actions for the next sprint