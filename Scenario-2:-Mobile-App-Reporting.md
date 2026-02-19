**User Profile**
* **Name:** Eftelya Seçkin (24)
* **Characteristics:** A graduate student and an active, independent wheelchair user. She frequently navigates urban environments for daily activities such as commuting to university, meeting friends, and running errands. She is highly comfortable using mobile applications and relies on technology to improve her daily accessibility.
* **Pain Points:** Encounters hazardous routes and physical obstacles that hinder her independence. She wants a quick and efficient way to warn the community about these sudden barriers.

**Goals**
* **Motivation:** She just encountered a hazardous obstacle on her route and took a picture of it. She wants to ensure other users are aware of this danger so they can avoid it.
* **Goal:** To upload the pre-taken photo to the system, pinpoint its exact location, write a description of the issue, and successfully submit the report to the community platform.

**Pre-Conditions**
* User is already registered and logged into the mobile application.
* User has granted the app permissions for location sharing and media/gallery access.
* The photo of the obstacle has already been taken and is saved on the user's device.

**Main Flow**
1. **User** opens the mobile application.
2. **System** loads and displays the main dashboard and map view.
3. **User** navigates to the "Reports" section from the menu and selects "New Report".
4. **System** opens the "New Report" screen, automatically drops a pin on her exact current location, and prompts the user to add a media file.
5. **User** taps the media upload button, selects the pre-taken photo of the obstacle from her gallery, and uploads it.
6. **User** writes down a clear description of the issue (e.g., "Deep pothole blocking the curb ramp") in the provided text field.
7. **User** taps the "Post Report" button to submit.
8. **System** processes the upload, logs the report data (photo, description, location) into the crowdsourced database, and displays a Success / Action Confirmation popup.
9. **User** dismisses the popup and exits the reporting section, returning to her route.

**Criteria**
* **FR-1.1** The user shall be able to view the map.
* **FR-4.1** The user shall be able to create an account. *(Addressed in pre-conditions)*
* **FR-4.2** The user shall be able to log into the system. *(Addressed in pre-conditions)*
* **FR-4.3** Authorized users shall be able to create and edit map data (e.g., submitting new hazard reports).
* **FR-5.1** The system shall include a leaderboard. *(Reports contribute to this)*
* **FR-5.2** Users shall be ranked based on contribution or activity (e.g., number of verified reports submitted).
* **NFR-1.1** The system shall support multiple concurrent users (handling simultaneous report uploads from different users).

**Mock-up**
* 
* 
*