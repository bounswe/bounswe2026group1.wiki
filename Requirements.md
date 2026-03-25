# Glossary

* **Report:** A user-submitted record of an accessibility issue or obstacle, containing geographic location, description, and attached media.
* **Route:** A calculated path from a starting location to a destination, specifically tailored and filtered for accessibility.
* **User:** A registered ~individual who can navigate routes, report new accessibility issues, and validate existing crowdsourced data.~
* **User:** An individual interacting with the system. Permissions of the user can be found in **1.1 User Requirements**.
* **Pin/Marker:** A visual element on the interactive map indicating an unverified report, a verified obstacle, or a point of interest.
* **Tag:** A predefined category label attached to a report to describe the type of accessibility issue (e.g., Missing Ramp, Broken Elevator, Narrow Passage, Wet Floor, Construction, Other).

---

# Requirements

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 User Types
There are 3 types of users: Guest User, Registered User and Admin User


**1.1.1.1 Guest Users**
* **1.1.1.1.1** Guest users shall be able to search for specific destinations using the search bar.
* **1.1.1.1.2** Guest users shall be able to start turn-by-turn navigation to a selected destination.
* **1.1.1.1.3** Guest users shall be able to select and apply physical capacity filters for routing.
* **1.1.1.1.4** Guest users shall be able to view crowdsourced reports on the map.
* **1.1.1.1.5** Guest users shall be able to open detailed issue panels to view reports.
* **1.1.1.1.6** Guest users shall be able to play or view media (photos/videos) attached to the reports.
* **1.1.1.1.7** Guest users shall be able to filter reports by criteria such as status (verified/unverified) or date.
* **1.1.1.1.8** Guest users shall be able to view profile pages of registered users by interacting with submitted reports.
* **(NEW)1.1.1.1.9** Guest users shall be able to sign-up to create an account.
* **(NEW)1.1.1.1.10** Guest users shall be prompted to authenticate (log in or register) when attempting to perform actions restricted to registered users, such as verifying a report.
* **(NEW)1.1.1.1.11** Guest users shall be able to view comments left by other users on crowdsourced reports.

**1.1.1.2 Registered Users**
* **1.1.1.2.1** Registered users shall be able to submit new accessibility reports with photos, a manually selected or GPS-based location, a tag chosen from predefined categories, and text descriptions.
* **1.1.1.2.2** Registered users shall be able to verify and confirm the validity of a report submitted by other users.
* **1.1.1.2.3** Registered users shall be able to perform the same actions as guest users except sign-up.
* **1.1.1.2.4** Registered users shall be able to view a list of their previously created reports.
* **1.1.1.2.5** Registered users shall be able to edit the description of their own previously submitted reports.
* **1.1.1.2.6** Registered users shall be able to remove their own previously submitted reports.
* **1.1.1.2.7** Registered users shall be able to replace or update the media attached to their own previously submitted reports.
* **1.1.1.2.8** Registered users shall be able to view their own profile, displaying their account information.
* **1.1.1.2.9** Registered users shall be able to manually select or adjust the report location on the map instead of relying solely on their current GPS position.
* **1.1.1.2.10** Registered users shall be able to assign a tag to their report by selecting from a predefined set of accessibility issue categories.
* **1.1.1.2.11** Registered users shall be able to add comments on reports.


**1.1.1.3 Admin Users**
* **1.1.1.3.1** Admin users can change another user's status to banned or unbanned.
* **1.1.1.3.2** Admin users can delete any report.
* **1.1.1.3.3** Admin users can edit any report by hiding/removing verifications/unverifications or hiding/removing comments.

#### 1.1.2 User Interactions
* ~**1.1.2.1** All users shall be able to interact with the platform by contributing crowdsourced geographic data.~
* **1.1.2.1** Registered users shall be able to interact with the platform by contributing crowdsourced geographic data.
* **1.1.2.2** Registered users shall be able to review and validate the reports submitted by others to ensure community map reliability.

#### 1.1.3 Sign up & Login
* **1.1.3.1** Users shall provide their real names, e-mail addresses, and passwords to sign up.
* **1.1.3.2** E-mail addresses shall be unique.
* **1.1.3.3** User passwords shall meet safety criteria
  * **1.1.3.3.1** A safe password must be at least 8 characters long.
  * **1.1.3.3.2** A safe password must contain at least 1 uppercase letter and 1 lowercase letter.
  * **1.1.3.3.3** A safe password must contain at least 1 special character (e.g., !,@,_,-).
* **1.1.3.4** E-mail addresses shall be confirmed via clicking a time-limited verification link sent to the corresponding adress.

#### 1.1.4 Profile Preferences
* **1.1.4.1** Users shall be able to set and save accessibility routing filters based on their physical capacity.
* **1.1.4.2** Users shall be able to grant or revoke application permissions for device location sharing and media/gallery access.

#### (NEW) 1.1.5 Session Management
* **1.1.5.1** The system shall pause any restricted action initiated by a guest user and present a login interface.
* **1.1.5.2** The system shall automatically execute the paused action immediately upon successful authentication, without requiring the user to repeat the action.
* **1.1.5.3** The system shall display the authenticated user's profile information (e.g., name and picture) in the application header upon successful login.
---

### 1.2 System Requirements

#### 1.2.1 Map Interface
* **1.2.1.1** The system shall load an interactive map centered on the current GPS location upon opening.
* **1.2.1.2** The system shall display pending, unverified reports using specific indicators (e.g., an exclamation mark pin).
* **1.2.1.3** The system shall dynamically ~and instantly~ update the map interface when a report is verified by a user (e.g., changing pin color to red for an inaccessible route).

#### 1.2.2 Reporting Module
* **1.2.2.1** The system shall automatically suggest the user's current GPS location as the report pin, but shall allow the user to manually reposition the pin on the map before submission.
* **1.2.2.2** The system shall prompt and allow users to upload media files (photos or videos) ~(photos)~ from their local device gallery.
* **1.2.2.3** The system shall provide a text field for users to write a description of the reported issue.
* **1.2.2.4** The system shall process, log, and store report data (media, description, location, tag) into the central crowdsourced database.
* **1.2.2.5** The system shall display a success or action confirmation popup upon successful report submission.
* **1.2.2.6** The system shall provide a tag selection interface presenting a predefined, fixed set of accessibility issue categories (e.g., Missing Ramp, Broken Elevator, Narrow Passage, Wet Floor, Construction, Other) for the user to choose from when creating a report.
* **1.2.2.7** The system shall store the selected tag alongside the report's media, description, and location data in the central database.

#### 1.2.3 Validation Module
* **1.2.3.1** The system shall display a detailed issue panel containing the report description and attached media when a report is clicked.
* **1.2.3.2** The system shall provide an integrated media player to view or play attached media files.
* **1.2.3.3** The system shall update the central database and log the validation event when a user clicks the verify button.
* **(NEW)1.2.3.4** The system shall track and maintain a count of both approvals and disapprovals for each report.
* **(NEW)-(We should look onto this) 1.2.3.5** The system shall automatically change a report's status from "Unverified" to "Verified" when its approval count reaches a predefined threshold (e.g., 5 total approvals).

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
* **2.1.3** The system shall run, although limited, from offline cache when the internet connection is lost.

### 2.2 Performance
* **2.2.1** The system shall update map statuses in at most 30 seconds upon data validation across all connected clients.

### 2.3 Privacy
* **2.3.1** The system shall require explicit user permission to access device location services.
* **2.3.2** The system shall require explicit user permission to access the device's local media gallery.

### 2.4 Reliability
* **2.4.1** The system's routing algorithm shall prioritize cross-referencing against verified crowdsourced data over unverified data to ensure user safety.