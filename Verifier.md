**User Profile**
* https://www.canva.com/design/DAHBwiXq15Y/3bMYhf0llhtyTA4u6FoXiA/edit?utm_content=DAHBwiXq15Y&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton
* **Name:** Tyrion Lannister (35)
* **Characteristics:** A resident from a wealthy family living in the Etiler neighborhood. He is a community-minded individual who is passionate about improving the quality of life and urban accessibility for everyone in his area.
* **Pain Points:** He knows that unverified or outdated map data can leave people with mobility challenges stranded. He wants a reliable way to contribute without needing to be on the streets 24/7.

**Goals**
* **Motivation:** He wants to proactively check the accessibility status of his local neighborhood (Etiler) to ensure the community map is accurate.
* **Goal:** To monitor the interactive map for newly reported accessibility issues and validate crowdsourced data using the provided media (photos/videos) to maintain platform reliability.

**Pre-Conditions**
* User is already registered and logged into the web application.
* There is an existing, unverified crowdsourced report (an issue with attached media) on the map.
* The system's real-time crowdsourced data validation module is active.

**Main Flow**
1. **User** opens the web application, and the **System** loads the interactive map centered on his saved home region, Etiler.
2. **User** scans the map to check for any newly reported accessibility issues.
3. **System** displays a small "exclamation mark" pin on top of the Boğaziçi metro stop, indicating a pending, unverified user report.
4. **User** clicks on the exclamation mark icon.
5. **System** opens a detailed issue panel on the left side of the page.
6. **User** reads the new report stating, "The main elevator for the metro is broken," and notices an attached video file.
7. **User** clicks to play the video.
8. **System** plays the video, clearly showing an "Out of Order" sign taped to the metro elevator doors.
9. **User** watches the video, is convinced that the elevator is indeed broken, and closes the media player.
10. **User** clicks the "Verify Issue" button on the left panel to confirm the report's validity.
11. **System** logs the validation, updates the central database, and closes the left panel.
12. **System** instantly updates the map interface, changing the Boğaziçi metro icon to a red color, meaning the station is now marked as "inaccessible" for wheelchair routing.

**Criteria**
* **1.1.1** The system shall display a web-based interactive map with distinct pins for unverified accessibility reports.
* **1.1.2** The system shall provide a dynamic side panel UI to display detailed information and playback media (video/images) of crowdsourced reports.
* **1.2.1** The system shall allow registered community members to review and validate pending crowdsourced reports.
* **1.3.1** The system shall update the map node status in real-time (e.g., color-coding to red) upon successful verification of an obstacle.
* **1.3.2** The system shall immediately flag the verified inaccessible node (e.g., broken elevator) to be avoided by the geospatial routing algorithm for users with mobility constraints.

**Mock-up**
* 
* 
*