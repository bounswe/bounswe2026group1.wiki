# 🗓️ Stakeholder Meeting with Arda Arslan

## Time
- Time: February 17th, 8:30 PM 

## Location
- Carried out online

## Participants
* Osman Talha Çolakerol
* Alaadin Eren Namlı
* Mücahit Şimşek
* Burak Altunay
* Mert Özüstün
* Yeldos Urashev
* Efe Feyzi Mantaroğlu


## Objectives - Agenda
- Elicitation questions will be asked to the stakeholder and be clarified.
## Discussion
### 1. Target Users
- Who will be the target users of this application?
  - Disabled persons, persons without disabilities, municipalities and businesses.
- Will the application be designed for people with disabilities in general, or will it focus on individuals with specific types of disabilities?
  - No disability group is prioritized for now. Currently, accessibility in general is going to be reported.
- If specific, which disability groups will be prioritized (e.g., visual, hearing, physical, cognitive)?
  - Same as last question
- Are there "volunteer" users (without disabilities) whose primary role is data collection and mapping rather than navigation?
  - ?
### 2. Scope
- What will be the geographical scope of the application?
  - The shareholder expects it to grow organically and users will scale it.
  - For example it will first start in Hisarüstü, then spread to Etiler. So no restriction for the scope.
  - However, as producers we have to validate the data, so close proximity is the scope for the initial phases.
  - But in general, the scope is the whole world.
- Will the platform operate globally, nationally (e.g., Türkiye), or be limited to a specific local area (e.g., Boğaziçi University campus)?
  - See past question
- If the initial release is limited, are there plans to expand the coverage in future phases?
  - See past question
- Will the scope differ between the MVP and the long-term vision?
  - ?

### 3. Core Tasks

- What are the top tasks users must be able to do with this application? (find accessible route, rate accessibility, report inaccessible places).
  - Routing an accesible route is the most important task that needs to be delivered.
  - Secondly people need to insert data to report inaccessibilities. 
  - These reports should be supported by media (e.g. video or a photo)
  - Example: Ramp near the New Hall entrance.
  - A scenario: I want to go out with my friends but want to stay together, so I want an accesible route so nobody falls behind
  - While early, we have to check if we can use Google's API to get an accesible route
  - In general, we are trying to create awareness through the community. 
  - While not a must, we might try to calculate slope of a ramp through an image processing pipeline. Özlem Hanım could provide insights on this task. 
  - For summary, most essential tasks are **routing**, **reporting** and creating awareness.
- Should application support "avoid stairs", "avoid steep places" as preferences options?
  - Options would be really good.
  - However we do not need to be too restrictive for now.
  - Nice to have
- Do users need step-by-step navigation or general route overview?
  - ?
  - Routes are not categorized in binary (accessible or not) but can be mixed.
- Should the application allow users to filter destinations based on specific facilities?
  - Again not the priority for now, but nice to have

### 4. Data Validation

- If a user reports a broken elevator at a subway stop or a steep ramp, how do we verify it? Is there a lower limit of the number of reporters?
  - Validation must be crowdsourced. Municapility should not change them.
  - So, no need for authority.
- Why would a non-disabled person take the time to map a curb cut? Should we use gamification (badges, leaderboards etc.)?
  - Nice to have
  - We can create central figures. Also comments by someone with a badge could affect more.
  - However this is not the priority for now.
- How do we train the crowd to measure correctly? (e.g., How does a user differentiate between a steep ramp and a standard ramp without a level tool?)
  - Image processing pipeline, however there might not be many open source options.
  - Özlem hanım could provide more insights.

Categories are nice to have for fithering and searching.

### 5. Integration with Businesses

- How do businesses claim their location to update their accessibility status (e.g., "We just installed a ramp")? How do we prevent false advertising?
  - ?
- If a business is flagged as inaccessible, is there a supportive way to notify them or provide resources on how to improve?
  - Problem spotters or problem verifiers should be notified, not everyone. Only the ones effected by the change.

### 6. Platform
- Do we need our program to be an app form or a website? Will websites be practical enough to notify suitable or non-suitable spots? Will our product be used on computers or cellular devices?
  - Web app is also needed.
  - Web app with only image uploads is acceptible since essentially mobile and web is going to use the same endpoints.

### Additional Questions Asked During Meeting

- Should the app be accessible?
  - Can be a non functional requirement.
  - Adding a metadata for everydata might allow accessibility for blind users.
  - This is a nice to have, not a definite requirement.

- Should a route provided differ for a blind person and a physically disabled person?
  - While this is a valid question, for initial steps we should focus on accessibility on general.
  - It is not recommended to ask the user for their disability
  - Therefore prediction by added reports could be utilized to provide a more specialized route.

- Which disability type is prioritized for route recommendation?
  - For now, just take the report numbers from crowdsourcing. 
  - For example: If 10 people reported that South Campus is too steep, recommend funicular for people. Even though for a blind person steepness would not be an issue.

## Action Items
| Action Item | Owner | Due Date | Link |
|------------|-------|----------|------|
|  Arrange a meeting with Özlem Hanım | Everyone  |    This weekend      | --     |

## Notes
--
