# Demo Preparation Report: Accessibility Mapping & Routing System (MVP)

## 1. Demo Structure and User Scenarios

**Overview:** We will demonstrate the core crowdsourced routing and reporting capabilities of our MVP across web and mobile environments, highlighting how community-verified reports instantly generate color-coded re-routing.

**User Scenarios:**
* **Web Scenario 1 (Initial Route):** A registered user (Alice) generates a route to the South Campus Library via the web application. The system provides route options, displaying ETA, total distance, and a Green (accessible) path through the main square.
* **Mobile Scenario (Reporting):** Another registered user (Bob) spots an obstacle (stairs) at the main square. He uses the mobile app to submit a report with a manually adjusted GPS pin, a photo, a text description, and the "Missing Ramp" tag.
* **Live Validation & Web Scenario 2 (Dynamic Re-routing):** The team on stage provides 4 live verifications via personal phones. The 5th verification is done on the web dashboard. Once verified, Alice recalculates her route. The system generates a new path, marking the old path as Red (Avoid) and showing a new Green detour with updated ETA/distance.

---

## 2. Script

- **0:00 - 1:15 (Ali):** Introduction. Start the presentation by outlining the MVP scope. Introduce the Boğaziçi University North Campus context and explain the overarching goal of crowdsourced accessibility routing.
- **1:15 - 2:45 (Sarah):** Initial Routing. Start the demo already authenticated on the Web App as 'Alice'. Search for "North Campus Library" and generate a route. Highlight the multiple route options, ETA, and total distance. Emphasize the primary Green (accessible) route going directly through the main square.
- **2:45 - 4:15 (Tom):** Mobile Reporting. Switch screen share to the Mobile App, authenticated as 'Bob', located near the main square. Open the reporting module. Manually adjust the GPS pin, upload a pre-saved photo of Boğaziçi stairs from the gallery, add a text description, select the "Missing Ramp" tag, and submit. Show the unverified (exclamation mark) pin appear on the map.
- **4:15 - 5:45 (Emily & Team):** Live Validation. Emily narrates the 5-approval threshold logic. While she speaks, Ali, David, Tom, and Emily use their physical phones on stage to submit 4 verifications. Sarah clicks the unverified pin on the Web App, opens the detailed issue panel (showing the media player), and clicks "Agree" for the 5th approval. Show the pin instantly change to a verified obstacle indicator.
- **5:45 - 7:15 (David & Sarah):** Dynamic Re-routing. While David narrates the geospatial routing algorithm's background process, Sarah clears the old route on the Web App and searches for the Library again. Highlight the newly generated route options: show that the previous path is now color-coded Red (Avoid) and a new Green detour is displayed with recalculated ETA and distance.
- **7:15 - 8:00 (Ali):** Wrap-up. Summarize the core MVP features successfully demonstrated (authentication, reporting, community verification, dynamic routing). Open the floor for Q&A.

---

## 3. Demo-Data Strategy

* **Real-World Location Data:** We have pre-populated our database with real geographic data from the Boğaziçi University South Campus to ensure accurate ETA, distance, and realistic pathing.
* **User Roles:** We will use a registered web user account ('Alice'), a mobile reporter account ('Bob'), and 4 additional registered accounts logged into the presenters' personal mobile phones for live verification.
* **Pre-populated State & Media:** The map is initially configured to consider the main square path as fully accessible. We have saved a clear, recognizable photo of the North Campus stairs in the mobile device's local gallery to quickly demonstrate the media upload requirement without delay.

---

# Roles

- Burak Altunay - Timer
- Mert Özüstün - Instructor Note Taker
- Yeldos Urashev - Instructor Note Taker
- Mustafa Aytekin - Note Taker
- Osman Talha Çolakerol - Presenter #1
- Efe Feyzi Mantaroğlu - Presenter #2
- Alaaddin Eren Namlı - Presenter #3
- Mücahit Şimşek - Prensenter #4

## 5. Rehearsal Notes

* **Live Verification Coordination:** The synchronized verification at the 4:15 mark is the highest-risk point. Ali, David, Tom, and Emily must have the mobile app open and ready to hit "Agree" exactly when Tom submits the report, ensuring Sarah isn't waiting on stage.
* **Screen Transitions:** Ensure the switch between Sarah's Web display and Tom's Mobile display is seamless. We will use a secondary monitor setup to avoid seeing desktop backgrounds during the switch.
* **Focus on MVP:** Presenters must strictly avoid mentioning future features (like turn-by-turn live navigation or capacity filters) and only highlight the MVP features present on screen (ETA, distance, color-coded lines, media player, tagging).