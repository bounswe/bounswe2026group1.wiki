# Scenario 1 - Verifier

**User Profile**
* **Name:** Tyrion Lannister (35)
* **Characteristics:** A resident from a wealthy family living in the Etiler neighborhood. He is a community-minded individual who is passionate about improving the quality of life and urban accessibility for everyone in his area.
* **Pain Points:** He wants a reliable way to contribute without needing to be on the streets 24/7.

**Goals**
* **Motivation:** He wants to proactively check the accessibility status of his local neighborhood (Etiler) to ensure the community map is accurate.
* **Goal:** To monitor the interactive map for newly reported accessibility issues and validate crowdsourced data using the provided media (photos/videos) to maintain platform reliability.

**Pre-Conditions**
* User is already registered and to the website.
* There is an existing, unverified crowdsourced report (an issue with attached media) on the map.
* The system's real-time crowdsourced data validation module is active.

**Main Flow**
1. **User** opens the web application, and the **System** loads the interactive map centered on his saved home region, Etiler.
2. **User** scans the map to check for any newly reported accessibility issues.
3. **System** displays a small "exclamation mark" pin on top of the Boğaziçi metro stop, indicating a pending, unverified user report.
4. **User** clicks on the metro icon.
5. **System** opens a detailed issue panel on the left side of the page.
6. **User** reads the new report stating that the elevator is broken and notices an attached video file.
7. **User** clicks to play the video.
9. **User** watches the video, is convinced that the elevator is indeed broken, and closes the media player.
10. **User** clicks the verify button on the left panel to confirm the report's validity.
11. **System** logs the validation, updates the central database, and closes the left panel.
12. **System** instantly updates the map interface, changing the Boğaziçi metro icon to a red color, meaning the station is now marked as "inaccessible" for routing.

**Criteria**

**User Requirements**

* 1.1.1.1.5 Users shall be able to view unverified crowdsourced reports on the map.
* 1.1.1.1.6 Users shall be able to open detailed issue panels to review pending reports.
* 1.1.1.1.7 Users shall be able to play or view media (photos/videos) attached to the reports.
* 1.1.1.1.8 Users shall be able to verify and confirm the validity of a report submitted by other users.
* 1.1.2.2 Users shall be able to review and validate the reports submitted by others to ensure community map reliability.
* 1.1.3.1 Users shall be required to register an account and log in to access the application.

System Requirements

* 1.2.1.1 The system shall load an interactive map centered on the user's saved home region or current GPS location upon opening.
* 1.2.1.2 The system shall display pending, unverified reports using specific indicators.
* 1.2.1.3 The system shall dynamically and instantly update the map interface when a report is verified by a user.
* 1.2.3.1 The system shall display a detailed issue panel containing the report description and attached media when an unverified pin is clicked.
* 1.2.3.2 The system shall provide an integrated media player to view or play attached media files.
* 1.2.3.3 The system shall update the central database and log the validation event when a user clicks the verify button.

**Mock-up**


<img width="1062" height="606" alt="1" src="https://github.com/user-attachments/assets/22717ccc-d8cf-40d1-8b56-e796e543bb9d" />
<img width="1066" height="601" alt="2" src="https://github.com/user-attachments/assets/524c384a-4a69-449d-81bb-3c27e04d361a" />
<img width="1066" height="605" alt="3" src="https://github.com/user-attachments/assets/33c713c9-7f5d-48bd-8b2d-9da5d25ef521" />
<img width="1065" height="608" alt="4" src="https://github.com/user-attachments/assets/911e82c1-514d-4d18-86b6-ddc62643e555" />
<img width="1067" height="603" alt="5" src="https://github.com/user-attachments/assets/521296e6-22c7-4308-a3f8-a29eb48e5da3" />
<img width="1068" height="605" alt="6" src="https://github.com/user-attachments/assets/fcc1dcf5-a8ed-4d3f-8469-70311bbcb866" />
<img width="1067" height="610" alt="7" src="https://github.com/user-attachments/assets/882cd554-67f7-4945-9ee6-bd42e68eca66" />
<img width="1071" height="611" alt="8" src="https://github.com/user-attachments/assets/62ef6052-e7d1-4e00-88d2-7596383ee9a7" />
