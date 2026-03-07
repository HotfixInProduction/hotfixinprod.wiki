# Sprint 1 (Jan 12 – Jan 25)

## Sprint goal
Sprint 1 focused primarily on project setup, planning, and foundational design work required for efficient development in later sprints. The team established the technical and organizational infrastructure, defined the system architecture and domain concepts, and prepared detailed documentation and planning artifacts for Sprint 2.

## Sprint summary
During this sprint the team focused on:

- Setting up CI pipelines and development workflows  
- Setting up GitHub Projects for sprint planning, organizing the GitHub Wiki, and documenting sprint activities and meeting logs
- Defining the domain model, component diagram, and personas  
- Planning epics, user stories, and Sprint 2 tasks  

## Sprint Stats


## Challenges & Adjustments

- **Task definition and estimation:** Some tasks initially lacked sub-task breakdowns and story point estimates, which made it difficult to measure velocity accurately. Adjustments were made by defining independent tasks and sub-tasks, and estimating them for better planning.  

- **Persona refinement:** Original personas were too generic. We spent additional time giving them names, ages, and proficiency levels to better inform feature design decisions.  

- **Mockups and feature coverage:** Creating mobile-view mockups that covered all upcoming features and annotating each component with links to user stories required iterative refinements. This added some overhead to the planning process.  

- **Domain model and component diagram adjustments:** Feedback from the product owner required refining our domain model and component diagram, including initial class diagrams and considering potential design patterns.  

- **Library evaluation:** Comparative analysis of external libraries (pros/cons and selection rationale) took additional time to ensure informed decisions for implementation.  



## Burndown
<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/63b3c52d-9e92-4d24-9963-6785570dbb29" />

## Sprint 1 Retrospective

### Keep Doing
- Daily scrum meetings  
- Clear documentation of decisions  
- Collaborative design discussions  

### Start Doing
- Time-boxing meetings more strictly 

### Stop Doing
- Waiting for full team consensus on minor decisions before taking action
- Overcomplicating solutions instead of using simpler approaches

### Do More Of
- Updating GitHub Project board in real-time  
- Writing concise documentation  
- Cross-checking acceptance criteria  

### Do Less Of
- Over-planning minor technical details  
- Long unstructured meetings  

## Product owner feedback

### Backlog Feedback
- Define sub-tasks of each user story and estimate their story points and plan sub-tasks accordingly  
- Identify tasks not directly related to a user story, define them independently, and estimate/plan them like sub-tasks  
- Ensure all work that consumes a team member’s time is defined and planned to measure team velocity  
- Give personas more life and personality (name, age, level of proficiency)  
- Focus on characteristics of personas that may affect feature design  

### Mockup Feedback
- Use mobile view for mockups  
- Cover all features that will be implemented in the next sprint  
- Annotate mockups with explanations for each component  
- Link mockup components to corresponding user stories  

### Action Items
- Refine domain model and component diagram based on feedback  
- Add an initial class diagram and consider potential design patterns in the wiki; update them as the project progresses  
- Evaluate external libraries with pros/cons and provide rationale for choosing one over others  
- Send results of Sprint 2 planning session  
- Send results of retrospective session  



# Sprint 2 (Jan 26 – Feb 8)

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


## Challenges & Adjustments

- **Map visualization and building data:** Ensuring all campus building coordinates were correctly represented required careful verification and iteration, as incorrect polygon rendering caused UI inconsistencies.

- **UI/UX refinements:** Improvements to destination selection, animations, and layout positioning (such as toggle placement) required multiple iterations to achieve acceptable usability.

- **Domain model and component diagram adjustments:** Feedback from the product owner required refining our domain model and component diagram, including initial class diagrams and considering potential design patterns.  

- **Task organization with increased scope:** With more user stories implemented compared to Sprint 1, tasks needed clearer ownership and status tracking to maintain visibility of progress.  