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

