# Scenario 1 - Verifier

**User Profile**
* **Name:** Tyrion Lannister (35)
* **Characteristics:** A resident from a wealthy family living in the Etiler neighborhood. He is a community-minded individual who is passionate about improving the quality of life and urban accessibility for everyone in his area.

**Goals**
* **Motivation:** He wants to check the accessibility status of his local neighborhood (Etiler) to ensure the community map is accurate.
* **Goal:** To monitor the interactive map for newly reported accessibility issues and validate crowdsourced data using the provided media (photos/videos) to maintain platform reliability.

**Pre-Conditions**
* The user is registered but currently browsing the application as a guest (unauthenticated).
* There is an existing, unverified crowdsourced report on the map with 4 approvals and 2 disapprovals.
* The system requires 5 total approval to verify a report.

**Main Flow**
1. **User** opens the web application, and the **System** loads the interactive map centered on his current location, Etiler.
2. **User** scans the map to check for any newly reported accessibility issues.
3. **System** displays a small "exclamation mark" pin on top of the Boğaziçi metro stop, indicating a pending, unverified user report.
4. **User** clicks on the pin.
5. **System** opens a detailed issue panel on the left side of the page.
6. **User** reads the new report stating that the elevator is broken and notices an attached video file. There is also a comment under the report.
7. **User** clicks to play the video.
8. **User** watches the video, is convinced that the elevator is indeed broken, and closes the media player.
9. **User** clicks the approve button on the left panel to confirm the report's validity.
10. **System** detects the user is unauthenticated and opens a login modal, pausing the approval action.
11. **User** enters his email and password and clicks "Log In."
12. **System** authenticates the user, closes the modal, updates the header with the user's profile picture, and automatically executes the pending "Approve" action.
13. **System** increases the approval count from 4 to 5.
14. **System** evaluates the new count against the verification threshold (5). Since the threshold is met, the system marks the report as "Verified" and updates the pin icon to red on the interactive map.
15. **User** Can also make a comment to the report if he wants.

**Criteria**

**User Requirements**

* **1.1.1.1.4** Guest users shall be able to view crowdsourced reports on the map.
* **1.1.1.1.5** Guest users shall be able to open detailed issue panels to view reports.
* **1.1.1.1.6** Guest users shall be able to play or view media (photos/videos) attached to the reports.
* **(NEW)1.1.1.1.10** Guest users shall be prompted to authenticate (log in or register) when attempting to perform actions restricted to registered users, such as approving a report.
* **(NEW)1.1.1.1.11** Guest users shall be able to view comments left by other users on crowdsourced reports.
* **1.1.1.2.2** Registered users shall be able to verify and confirm the validity of a report submitted by other users.
* **(NEW)1.1.1.2.11** Registered users shall be able to add comments on reports.

* **(NEW)1.1.5.1** The system shall pause any restricted action initiated by a guest user and present a login interface.
* **(NEW)1.1.5.2** The system shall automatically execute the paused action immediately upon successful authentication, without requiring the user to repeat the action.
* **(NEW)1.1.5.3** The system shall display the authenticated user's profile information (e.g., name and picture) in the application header upon successful login.

System Requirements

* **1.2.1.1** The system shall load an interactive map centered on the user's current GPS location upon opening.
* **1.2.1.2** The system shall display pending, unverified reports using specific indicators.
* **1.2.1.3** The system shall dynamically and instantly update the map interface when a report is verified by a user.
* **1.2.3.1** The system shall display a detailed issue panel containing the report description and attached media when an unverified pin is clicked.
* **1.2.3.2** The system shall provide an integrated media player to view or play attached media files.
* **1.2.3.3** The system shall update the central database and log the validation event when a user clicks the verify button.
* **(NEW)1.2.3.4** The system shall track and maintain a count of both approvals and disapprovals for each report.
* **(NEW)1.2.3.5** The system shall automatically change a report's status from "Unverified" to "Verified" when its approval count reaches a predefined threshold.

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
