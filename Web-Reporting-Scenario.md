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
* **1.1.1.2.1** Registered users shall be able to submit new accessibility reports with photos, location data, and text descriptions.
* **1.1.2.1** All users shall be able to interact with the platform by contributing crowdsourced geographic data.

**System Requirements**
* **1.2.1.1** The system shall load an interactive map centered on the current GPS location upon opening.
* **1.2.1.2** The system shall display pending, unverified reports using specific indicators (e.g., an exclamation mark pin).
* **1.2.2.1** The system shall automatically drop a location pin based on the user's exact current device GPS location when creating a new report.
* **1.2.2.2** The system shall prompt and allow users to upload media files (photos) from their local device gallery.
* **1.2.2.3** The system shall provide a text field for users to write a description of the reported issue.
* **1.2.2.4** The system shall process, log, and store report data (media, description, location) into the central crowdsourced database.
* **1.2.2.5** The system shall display a success or action confirmation popup upon successful report submission.


**Non-functional Requirements**
* **2.1.1** The system shall be available and functional as a web application.
* **2.3.1** The system shall require explicit user permission to access device location services.
* **2.3.2** The system shall require explicit user permission to access the device's local media gallery.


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
