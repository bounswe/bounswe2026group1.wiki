# Glossary

* **Report:** A user-submitted record of an accessibility issue or obstacle, containing geographic location, description, and attached media.
* **Route:** A calculated path from a starting location to a destination, specifically tailored and filtered for wheelchair accessibility.
* **Validator:** A registered user who actively monitors and verifies crowdsourced reports to maintain map accuracy and reliability.
* **Navigator:** A registered user who utilizes the system's search and routing engine to find safe, accessible paths.
* **Reporter:** A registered user who submits new obstacles or accessibility data from the field to the system.
* **Pin/Marker:** A visual element on the interactive map indicating an unverified report, a verified obstacle, or a point of interest.

---

# Requirements

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 User Types
There should be 3 types of users: **guests**, **registered users** (reporters & navigators), and **validators**.

**1.1.1.1 Guests**
* **1.1.1.1.1** Guests shall be able to view the base interactive map.
* **1.1.1.1.2** Guests shall be able to sign-up to become registered users.

**1.1.1.2 Registered Users**
* **1.1.1.2.1** Registered users shall be able to search for specific destinations using the search bar.
* **1.1.1.2.2** Registered users shall be able to start turn-by-turn navigation to a selected destination.
* **1.1.1.2.3** Registered users shall be able to submit new accessibility reports with photos, location data, and text descriptions.
* **1.1.1.2.4** Registered users shall be able to select and apply physical capacity filters for routing.
* **1.1.1.2.5** Registered users shall be able to download and utilize offline map caches for their cities.
* **1.1.1.2.6** Registered users shall be able to perform the same actions as guests except sign-up.

**1.1.1.3 Validators**
* **1.1.1.3.1** Validators shall be able to view unverified crowdsourced reports on the map.
* **1.1.1.3.2** Validators shall be able to open detailed issue panels to review pending reports.
* **1.1.1.3.3** Validators shall be able to play or view media (photos/videos) attached to the reports.
* **1.1.1.3.4** Validators shall be able to verify and confirm the validity of a report.
* **1.1.1.3.5** Validators shall be able to perform the same actions as registered users.

#### 1.1.2 User Interactions
* **1.1.2.1** Users shall be able to interact with the platform by contributing crowdsourced geographic data.
* **1.1.2.2** Validators shall be able to review and validate the reports submitted by other users to ensure community reliability.

#### 1.1.3 Sign up & Login
* **1.1.3.1** Users shall be required to register an account and log in to submit reports or use advanced routing features.
* **1.1.3.2** Users must be logged into the web application to perform validation tasks.

#### 1.1.4 Profile Preferences
* **1.1.4.1** Users shall be able to save specific geographic regions (e.g., home region) to their profiles.
* **1.1.4.2** Users shall be able to set and save accessibility routing filters based on their physical capacity.
* **1.1.4.3** Users shall be able to grant or revoke application permissions for device location sharing and media/gallery access.

---

### 1.2 System Requirements

#### 1.2.1 Map Interface
* **1.2.1.1** The system shall load an interactive map centered on the user's saved home region or current GPS location upon opening.
* **1.2.1.2** The system shall display pending, unverified reports using specific indicators (e.g., an exclamation mark pin).
* **1.2.1.3** The system shall dynamically and instantly update the map interface when a report is verified (e.g., changing pin color to red for an inaccessible route).

#### 1.2.2 Reporting Module
* **1.2.2.1** The system shall automatically drop a location pin based on the user's exact current device GPS location when creating a new report.
* **1.2.2.2** The system shall prompt and allow users to upload media files (photos) from their local device gallery.
* **1.2.2.3** The system shall provide a text field for users to write a description of the reported issue.
* **1.2.2.4** The system shall process, log, and store report data (media, description, location) into the central crowdsourced database.
* **1.2.2.5** The system shall display a success or action confirmation popup upon successful report submission.

#### 1.2.3 Validation Module
* **1.2.3.1** The system shall display a detailed issue panel containing the report description and attached media when an unverified pin is clicked.
* **1.2.3.2** The system shall provide an integrated media player to view or play attached media files.
* **1.2.3.3** The system shall update the central database and log the validation event when a validator clicks the verify button.
* **1.2.3.4** The system shall automatically close the detailed issue panel after a successful verification.

#### 1.2.4 Routing & Navigation Engine
* **1.2.4.1** The system shall geolocate searched destinations and cross-reference geographic data with the user's selected accessibility filters.
* **1.2.4.2** The system shall utilize a geospatial routing algorithm and existing crowdsourced data to calculate accessible paths.
* **1.2.4.3** The system shall calculate and display the total distance and estimated time of arrival (ETA) for generated routes.
* **1.2.4.4** The system shall display a color-coded path on the map preview to indicate accessibility levels (e.g., **Green** = accessible, **Yellow** = manageable, **Red** = avoid).
* **1.2.4.5** The system shall offer and display multiple route options for the user to review.
* **1.2.4.6** The system shall provide turn-by-turn navigation with audio cues.
* **1.2.4.7** The system shall provide high-contrast visual cues during navigation, highlighting safe paths with distinct visual lines.
* **1.2.4.8** The system shall track the user's live location via device GPS during active navigation.
* **1.2.4.9** The system shall display a "Trip Complete" summary showing the distance traveled and elevation avoided upon reaching the destination.

---

## 2. Non-functional Requirements

### 2.1 Availability
* **2.1.1** The system shall be available and functional as a web application.
* **2.1.2** The system shall be available and functional as a mobile application.
* **2.1.3** The mobile system shall support offline map caches for continuous operation without an active internet connection.

### 2.2 Performance
* **2.2.1** The system shall update map statuses instantly upon data validation across all connected clients.

### 2.3 Privacy
* **2.3.1** The system shall require explicit user permission to access device location services.
* **2.3.2** The system shall require explicit user permission to access the device's local media gallery.

### 2.4 Reliability
* **2.4.1** The system's routing algorithm shall prioritize cross-referencing against verified crowdsourced data over unverified data to ensure user safety.