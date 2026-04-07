# Scenario 1 - Verifier

**User Profile**
* **Name:** Tyrion Lannister (35)
* **Characteristics:** A resident from a wealthy family living in the Etiler neighborhood. He is a community-minded individual who is passionate about improving the quality of life and urban accessibility for everyone in his area.

**Goals**
* **Motivation:** He wants to check the accessibility status of his local neighborhood (Etiler) to ensure the community map is accurate.
* **Goal:** To monitor the interactive map for newly reported accessibility issues and validate crowdsourced data using the provided media (photos/videos) to maintain platform reliability.

**Pre-Conditions**
* The user is registered but currently browsing the application as a guest (unauthenticated).
* There is an existing, unverified crowdsourced report on the map with 4 agreements and 2 disagreements.
* The system requires 5 total agreements to verify a report.

**Main Flow**
1. **User** opens the web application, and the **System** loads the interactive map centered on his current location, Etiler.
2. **User** scans the map to check for any newly reported accessibility issues.
3. **System** displays a small "exclamation mark" pin on top of the Boğaziçi metro stop, indicating a pending, unverified user report.
4. **User** clicks on the pin.
5. **System** opens a detailed issue panel on the left side of the page.
6. **User** reads the new report stating that the elevator is broken and notices an attached video file. There is also a comment under the report.
7. **User** clicks to play the video.
8. **User** watches the video, is convinced that the elevator is indeed broken, and closes the media player.
9. **User** clicks the agree button on the left panel to confirm the report's validity.
10. **System** detects the user is unauthenticated and opens a login modal, pausing the agreement action.
11. **User** enters his email and password and clicks "Log In."
12. **System** authenticates the user, closes the modal, updates the header with the user's profile picture, and automatically executes the pending "Agree" action.
13. **System** increases the agree count from 4 to 5.
14. **System** evaluates the new count against the verification threshold (5). Since the threshold is met, the system marks the report as "Verified" and updates the pin icon to red on the interactive map.
15. **User** Can also make a comment to the report if he wants.

**Criteria**

**User Requirements**

* **1.1.1.1.4** Guest users shall be able to view crowdsourced reports on the map.
* **1.1.1.1.5** Guest users shall be able to open detailed issue panels to view reports.
* **1.1.1.1.6** Guest users shall be able to play or view media (photos/videos) attached to the reports.
* **1.1.1.1.10** Guest users shall be able to view comments left by other users on crowdsourced reports.
* **1.1.1.2.2** Registered users shall be able to verify and confirm the validity of a report submitted by other users.
* **1.1.1.2.11** Registered users shall be able to add comments on reports.
* **1.1.4.1** The system shall pause any restricted action initiated by a guest user and present a login interface for actions restricted to registered users, such as verifying a report.
* **1.1.4.2** The system shall automatically execute the paused action immediately upon successful authentication, without requiring the user to repeat the action.
* **1.1.4.3** The system shall display the authenticated user's profile information (e.g., name and picture) in the application header upon successful login.

System Requirements

* **1.2.1.1** The system shall load an interactive map centered on the user's current GPS location upon opening.
* **1.2.1.2** The system shall display pending, unverified reports using specific indicators.
* **1.2.1.3** The system shall dynamically update the map interface when a report is verified by a user.
* **1.2.3.1** The system shall display a detailed issue panel containing the report description and attached media when a report is clicked.
* **1.2.3.2** The system shall provide an integrated media player to view or play attached media files.
* **1.2.3.3** The system shall update the central database and log the validation event when a user clicks the verify button.
* **1.2.3.4** The system shall track and maintain a count of both agreements and disagreements for each report.
* **1.2.3.5** The system shall automatically change a report's status from "Unverified" to "Verified" when it receives a minimum of 5 total agreements and the ratio of approvals to total votes is at least 60%.

**Mock-up**
<img width="1920" height="1080" alt="1" src="https://github.com/user-attachments/assets/4a875d81-aae7-43de-bbed-8799de159aee" />
<img width="1920" height="1080" alt="2" src="https://github.com/user-attachments/assets/3bef04f6-4744-4778-a80e-a3c5edc44ca9" />
<img width="1920" height="1080" alt="3" src="https://github.com/user-attachments/assets/945b4187-e237-43c1-be85-04186528a64e" />
<img width="1920" height="1080" alt="4" src="https://github.com/user-attachments/assets/fb2fc7ff-463f-4e20-81ad-d14e06a935bb" />
<img width="1920" height="1080" alt="5" src="https://github.com/user-attachments/assets/4e9ff192-ee2b-4000-8f90-671850318afc" />
<img width="1920" height="1080" alt="6" src="https://github.com/user-attachments/assets/06b41374-9e04-4054-8b1e-068dbdf5a149" />
<img width="1920" height="1080" alt="7" src="https://github.com/user-attachments/assets/a118eb08-cee5-42fc-a891-0e7bc0a6f188" />
<img width="1920" height="1080" alt="8" src="https://github.com/user-attachments/assets/f440bef2-d56c-4bc0-9732-20e5a6e6c968" />
<img width="1920" height="1080" alt="9" src="https://github.com/user-attachments/assets/5adb835c-6722-4fd4-b8cb-9b0fef5fd89b" />
<img width="1920" height="1080" alt="10" src="https://github.com/user-attachments/assets/9a6cec8a-2f2d-4005-95ec-3bfe7ad7d9be" />
<img width="1920" height="1080" alt="11" src="https://github.com/user-attachments/assets/58a40a3e-f446-4105-8fbc-e5c8fc8c5616" />
<img width="1920" height="1080" alt="13" src="https://github.com/user-attachments/assets/8aa34d74-29d4-41fa-8ca2-31787f2f935b" />

# Scenario 2 - Mobile App Routing
**User Profile**
* **Name:** Ayşe (28)
* **Characteristics:** An active manual wheelchair user. She loves exploring the city and trying out new places.
* **Pain Points:** She frequently gets stuck or has to take long detours due to unexpected high curbs, steep hills, or broken pavements in unfamiliar neighborhoods. She strongly dislikes surprise obstacles on her path.

**Goals**
* **Motivation:** Ayşe wants to meet a friend at a newly opened cafe in a neighborhood she hasn't visited before.
* **Goal:** To find the safest, most accessible route from her current location to the cafe that matches her physical capacity. She needs to avoid stairs, steep inclines, and missing curb ramps.

**Pre-Conditions**
* User has downloaded the app, registered an account.
* Device GPS (Location Services) is enabled and accurate.
* Device has an active internet connection (though offline map caches for her city are already downloaded).
* There is already a rich database of crowdsourced accessibility data (curb cuts, sidewalk widths, surface types) available in the system for this neighborhood.

**Main Flow**
1. **User** opens the app and types the name of the destination cafe in the search bar on the home screen.
2. **System** geolocates the cafe and cross-references the geographic data with the filters that Ayşe selected.
3. **System** utilizes its geospatial routing algorithm and existing crowdsourced sidewalk conditions to calculate the best possible paths.
4. **System** displays two different accessible route options on the screen. The route cards show:
    * Total distance and estimated time of arrival (ETA).
    * A color-coded path on the map preview (e.g., Green = accessible surface, Yellow = manageable route, Red = avoid/inaccessible).
5. **User** reviews the options. Route A is shorter but contains a yellow segment. Route B is slightly longer but entirely green (flat). **User** selects Route B because it offers a more comfortable and accessible journey.
6. **User** taps the "Start Navigation" button.
7. **System** initiates turn-by-turn navigation with audio and high-contrast visual cues. Safe pedestrian crossings, dropped curbs, and smooth sidewalks are highlighted in a thick green line on the map.
8. **User** follows the guided route, successfully navigating via the pre-verified accessible crosswalks, and safely arrives at the cafe.
9. **System** ends the navigation and displays a "Trip Complete" summary showing distance traveled and elevation avoided.

**Criteria**
* **1.1.1.1.1** Guest users shall be able to search for specific destinations using the search bar.
* **1.1.1.1.2** Guest users shall be able to start turn-by-turn navigation to a selected destination.
* **1.1.1.1.3** Guest users shall be able to select and apply physical capacity filters for routing.
* **1.1.3.1** Users shall be able to set and save accessibility routing filters based on their physical capacity.
* **1.2.4.1** The system shall geolocate searched destinations and cross-reference geographic data with the user's selected accessibility filters.
* **1.2.4.2** The system shall utilize a geospatial routing algorithm and existing crowdsourced data to calculate accessible paths.
* **1.2.4.3** The system shall calculate and display the total distance and estimated time of arrival (ETA) for generated routes.
* **1.2.4.4** The system shall display a color-coded path on the map preview to indicate accessibility levels (e.g., Green = accessible, Yellow = manageable, Red = avoid).
* **1.2.4.5** The system shall offer and display multiple route options for the user to review.
* **1.2.4.6** The system shall provide turn-by-turn navigation with audio cues.
* **1.2.4.7** The system shall provide high-contrast visual cues during navigation, highlighting safe paths with distinct visual lines.
* **1.2.4.8** The system shall track the user's live location via device GPS during active navigation.
* **1.2.4.9** The system shall display a "Trip Complete" summary showing the distance traveled and elevation avoided upon reaching the destination.
* **2.3.1** The system shall display a native operating system permission dialog requesting explicit user consent before accessing the device's GPS hardware for the first time.

**Mock-up**


<img width="392" alt="1" src="https://github.com/user-attachments/assets/f3c30ba0-eb4e-4f4e-bef1-238825b31534" /> 

<img width="392" alt="2" src="https://github.com/user-attachments/assets/c0f9190d-a2c3-407c-85f1-70498b910212" /> 

<img width="392" alt="3" src="https://github.com/user-attachments/assets/f0201bf1-af47-40c8-b0db-b4f562b35aa3" />

<img width="392" alt="4" src="https://github.com/user-attachments/assets/0e611e50-efce-474a-894f-eb8edc992010" />

<img width="392" alt="5" src="https://github.com/user-attachments/assets/8ac6a1db-1cd1-48c4-ace0-f44b5803f5fa" /> 

<img width="392" alt="6" src="https://github.com/user-attachments/assets/cad0df17-1be1-45b8-becc-8eea47b57147" />


# Scenario 3 - Mobile App Reporting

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
4. **System** opens the "New Report" screen, automatically drops a moveable pin on her exact current location that can be relocated, and prompts the user to add a media file.
5. **User** taps the media upload button, selects the pre-taken photo of the obstacle from her gallery, and uploads it.
6. **User** writes down a clear description of the issue in the provided text field.
7. **User** selects the relevant predefined tag for her report. 
8. **User** taps the "Post Report" button to submit.
9. **System** processes the upload, logs the report data (photo, description, location) into the crowdsourced database.
10. **User** exits the app.

**Criteria**

This scenario satisfies the following requirements:

* **1.1.1.2.1** Registered users shall be able to submit new accessibility reports with photos, a manually selected or GPS-based location, a tag chosen from predefined categories, and text descriptions.

* **1.1.3.2** Users shall be able to grant or revoke application permissions for device location sharing and media/gallery access.

* **1.2.1.1** The system shall load an interactive map centered on the current GPS location upon opening.

* **1.2.2.1** The system shall automatically suggest the user's current GPS location as the report pin, but shall allow the user to manually reposition the pin on the map before submission.

- **1.2.2.2** The system shall allow users to upload a maximum of 5 media files (photos or videos) from their local device gallery for a single report.

- **1.2.2.3** The system shall provide a text field with a maximum character limit of 1000 for users to write a description of the reported issue.

- **1.2.2.4** The system shall process, log, and store report data (media, description, location, tag) into the central crowdsourced database.

- **2.3.1** The system shall display a native operating system permission dialog requesting explicit user consent before accessing the device's GPS hardware for the first time.

- **2.3.2** The system shall display a native operating system permission dialog requesting explicit user consent before accessing the device's local file system or media gallery for the first time.

<br>

**Mock-up** <br> <br>





<img width="420" height="662" alt="mockup 1" src="https://github.com/user-attachments/assets/b3fc24a6-2361-4f96-854d-82bcb8abc36b" /> <br>
<img width="420" height="662" alt="mockup 2" src="https://github.com/user-attachments/assets/2d1208c7-c7d8-4ffb-9dd8-7d159bed6936" /> <br>
<img width="420" height="656" alt="mockup 3" src="https://github.com/user-attachments/assets/06dbfebb-c1ff-42c6-baf7-546200ee807b" /> <br>
<img width="420" height="659" alt="mockup 4" src="https://github.com/user-attachments/assets/6e92ae65-4066-4b62-a9e8-c1f6d7f4fbbd" /> <br>

# Scenario 4 - Web Reporting

**User Profile**
* **Name:** Ceren Kaya (22)
* **Characteristics:** A university student living in the Beşiktaş neighborhood. She is highly observant during her commute and has a strong awareness of accessibility issues. She wants to report obstacles she spots on campus and the surrounding streets for her friends who use wheelchairs.
* **Pain Points:** She dislikes typing long texts on her phone while walking. Instead, she prefers taking a quick photo of the obstacle and reporting it in detail via the web platform when she sits down at her computer in the evening.

**Goals**
* **Motivation:** She wants to ensure the sidewalks around Hisarüstü and Beşiktaş are accurately mapped for accessibility.
* **Goal:** To submit a new accessibility report via the web platform while at her computer, using a previously taken photo and providing a detailed description.

**Pre-Conditions**
* User is registered and logged into the web application.
* User has a photo of an accessibility issue saved on her local computer.
* The system has permission to access the device's location services (or the user can manually select a location).

**Main Flow**
1. **User** opens the web application, and the **System** loads the interactive map centered on her current location (Beşiktaş).
2. **User** clicks the button to create a new accessibility report.
3. **System** automatically drops a location pin based on the user's exact current device GPS location (or the manually marked location).
4. **System** prompts the user to upload media files and provide a text description.
5. **User** uploads a photo of "construction debris blocking the sidewalk" from her computer.
6. **User** writes "The sidewalk is completely blocked by construction waste, making wheelchair passage impossible." in the text field.
7. **User** clicks the submit button.
8. **System** processes, logs, and stores the report data (media, description, location) into the central crowdsourced database.
9. **System** displays a success confirmation popup to the user.
10. **System** updates the map to display the new pending, unverified report using a specific indicator (e.g., an exclamation mark pin).

**Criteria**

**User Requirements**
* **1.1.1.2.1** Registered users shall be able to submit new accessibility reports with photos, a manually selected or GPS-based location, a tag chosen from predefined categories, and text descriptions.
* **1.1.1.2.9** Registered users shall be able to manually select or adjust the report location on the map instead of relying solely on their current GPS position.
* **1.1.3.2** Users shall be able to grant or revoke application permissions for device location sharing and media/gallery access.

**System Requirements**
* **1.2.1.1** The system shall load an interactive map centered on the current GPS location upon opening.
* **1.2.1.2** The system shall display pending, unverified reports using specific indicators (e.g., an exclamation mark pin).
* **1.2.2.1** The system shall automatically suggest the user's current GPS location as the report pin, but shall allow the user to manually reposition the pin on the map before submission.
* **1.2.2.2** The system shall allow users to upload a maximum of 5 media files (photos or videos) from their local device gallery for a single report.
* **1.2.2.3** The system shall provide a text field with a maximum character limit of 1000 for users to write a description of the reported issue.
* **1.2.2.4** The system shall process, log, and store report data (media, description, location, tag) into the central crowdsourced database.
* **1.2.2.5** The system shall display a success or action confirmation popup upon successful report submission.


**Non-functional Requirements**
* **2.3.1** The system shall display a native operating system permission dialog requesting explicit user consent before accessing the device's GPS hardware for the first time.
* **2.3.2** The system shall display a native operating system permission dialog requesting explicit user consent before accessing the device's local file system or media gallery for the first time.
* **2.5.1** The system's web application shall be fully functional, responsive, and render correctly on the latest two major versions of Google Chrome, Apple Safari, Mozilla Firefox, and Microsoft Edge.
* **2.6.1** The system shall strictly reject any individual media (photo/video) file upload that exceeds 15.0 MB in size.


**Mock-up**

![unnamed](https://github.com/user-attachments/assets/9c82c1ad-727e-4984-950c-a30af01e0416)

## Alternative & Edge Flows

- **A1: Location Services Denied:** If the user denies browser location permissions, the system prompts the user to manually enter an address or drop a pin on the map to define the report location.
- **A2: Media Upload Failure:** If the uploaded file exceeds the size limit or is an unsupported format, the system halts submission and displays an error message prompting the user to retry with a valid file.
- **A3: No Reports in Area:** If the user applies filters and no reports exist in the current map viewport, the system displays a "No accessibility issues reported in this area" message.
- **A4: Submission Failure:** If the system fails to process the report due to a connection error, the system notifies the user and preserves the filled form so the user does not lose their input.
- **A5: User Repositions Pin:** If the reported issue is not at the user's current location, the user manually drags the pin to the correct location on the map before submitting.

---

## Postconditions
- A new report is logged as "unverified" in the central crowdsourced database.
- The report is instantly visible to all connected clients as a pending exclamation mark pin on the map.
- The user returns to the default map view.

# Scenario 5 - Guest User

**User Profile**
* **Name:** Kemal Yılmaz (60)
* **Characteristics:** A retired citizen visiting relatives in Istanbul for a short time. He recently had knee surgery, so he struggles with stairs and steep inclines.
* **Pain Points:** He doesn't want to deal with the hassle of signing up for a new app, filling out forms, or remembering passwords just to find his way around a city he's only visiting for a few days.

**Goals**
* **Motivation:** He wants to find a safe, flat path down to the Kadıköy coast without straining his knee.
* **Goal:** To search for a destination, apply physical capacity filters (e.g., no stairs), and use voice navigation without creating an account or logging in.

**Pre-Conditions**
* User has opened the application but is not logged in (Guest state).
* User has granted the application permission to access device location services.

**Main Flow**
1. **User** opens the application, and the **System** loads the interactive map centered on his current GPS location.
2. **User** uses the search bar to search for a specific destination ("Moda Coast").
3. **System** geolocates the searched destination.
4. **User** selects and applies physical capacity filters to exclude stairs and steep inclines from the route.
5. **System** cross-references the geographic data with the selected filters and utilizes its geospatial routing algorithm and existing crowdsourced data to calculate accessible paths.
6. **System** calculates and offers multiple route options, displaying color-coded paths (e.g., Green = accessible) along with the estimated time of arrival (ETA) and total distance.
7. **User** selects the most suitable "Green" route and taps to start navigation.
8. **System** tracks the user's live location via device GPS during active navigation.
9. **System** provides turn-by-turn navigation with audio cues and high-contrast visual cues highlighting the safe path.
10. **User** reaches the destination, and the **System** displays a "Trip Complete" summary showing the distance traveled and elevation avoided.

**Criteria**

**User Requirements**
* **1.1.1.1.1** Guest users shall be able to search for specific destinations using the search bar.
* **1.1.1.1.2** Guest users shall be able to start turn-by-turn navigation to a selected destination.
* **1.1.1.1.3** Guest users shall be able to select and apply physical capacity filters for routing (e.g., wheelchair accessible, no stairs).

**System Requirements**
* **1.2.1.1** The system shall load an interactive map centered on the current GPS location upon opening.
* **1.2.4.1** The system shall geolocate searched destinations and cross-reference geographic data with the user's selected accessibility filters.
* **1.2.4.2** The system shall utilize a geospatial routing algorithm and existing crowdsourced data to calculate accessible paths
* **1.2.4.3** The system shall calculate and display the total distance and estimated time of arrival (ETA) for generated routes.
* **1.2.4.4** The system shall display a color-coded path on the map preview to indicate accessibility levels.
* **1.2.4.5** The system shall offer and display multiple route options for the user to review.
* **1.2.4.6** The system shall provide turn-by-turn navigation with audio cues.
* **1.2.4.7** The system shall provide high-contrast visual cues during navigation, highlighting safe paths with distinct visual lines.
* **1.2.4.8** The system shall track the user's live location via device GPS during active navigation.
* **1.2.4.9** The system shall display a "Trip Complete" summary showing the distance traveled and elevation avoided upon reaching the destination.
* **1.2.4.10** The system's routing algorithm shall prioritize cross-referencing against verified crowdsourced data over unverified data to ensure user safety.

**Non-functional Requirements**
* **2.2.3** The routing engine shall calculate and return a route (including distance, ETA, and accessibility filters) within 2 seconds for distances under 50 km.
* **2.3.1** The system shall display a native operating system permission dialog requesting explicit user consent before accessing the device's GPS hardware for the first time.
* **2.5.2** The system's mobile application shall be fully functional and installable on Apple devices running iOS 15.0 or later, and Android devices running Android 10.0 (API level 29) or later.

**Mock-up**

<img width="617" height="1024" alt="image" src="https://github.com/user-attachments/assets/71a79eac-44a3-4489-87a7-f09e9f9611f6" />


## Alternative & Edge Flows

- **A1: Location Services Denied:** If the user denies location permissions, the system prompts the user to manually search for or select a starting location on the map. Route calculation proceeds based on the manually selected point.
- **A2: No Accessible Route Found:** If no accessible route exists matching the selected filters, the system notifies the user that no suitable route could be calculated and suggests relaxing the filters.
- **A3: Guest Attempts to Submit a Report:** If the guest user clicks "Create Report", the system blocks the action and prompts the user to log in or register.
- **A4: Guest Attempts to Verify a Report:** If the guest user attempts to verify a report in the issue panel, the system blocks the action and prompts the user to log in or register.
- **A5: No Reports in Area:** If the user browses an area with no reports, the system displays a "No accessibility issues reported in this area" message.
- **A6: Offline Mode:** If the internet connection is lost during navigation, the system falls back to cached map data and notifies the user that live data may not be available.

---

## Postconditions
- No data is written to the database — guest users are read-only and navigation-only.
- The user's route history and filters are not saved.
- The user may be prompted to register or log in at any point they attempt a restricted action.



