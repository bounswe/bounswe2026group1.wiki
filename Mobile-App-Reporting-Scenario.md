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
