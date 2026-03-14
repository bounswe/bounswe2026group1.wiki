# Milestones Roadmap (Tentative)

## Milestone 1: Minimum Viable Product (MVP)

### Planning & Documentation
* Comprehensive requirements documentation and up-to-date project wiki
* Finalized versions of use case diagrams and detailed user scenarios
* System architecture planning including class diagrams
* Interaction modeling and flow mapping via sequence diagrams

### Core Authentication & Map Interface
* User sign-up, login, and secure password validation
* Guest user access and basic role-based viewing permissions
* Interactive map integration centered on the user's current GPS location

### Reporting & Crowdsourced Validation
* Accessibility report submission with manual or GPS-based pin placement
* Media upload (photos), text descriptions, and predefined issue tagging
* Display of pending/unverified reports with specific indicators (e.g., exclamation mark)
* Detailed issue panels featuring an integrated media player for attached photos
* Community verification mechanism to confirm the validity of submitted reports

### Routing & Navigation Engine
* Geospatial routing algorithm based on crowdsourced data
* Calculation of ETA and total distance for generated routes
* Color-coded path display indicating accessibility levels (Green, Yellow, Red)
* Generation and display of multiple route options for user selection

### Deployment & Device Permissions
* Web and Mobile application deployment to respective stores/hosting
* Explicit application permission requests for device location and local media access
---

## Milestone 2: Final

### Advanced Navigation & Routing
* User profile preferences for setting and saving physical capacity routing filters
* Geospatial routing algorithm cross-referencing selected accessibility filters
* Turn-by-turn navigation featuring live GPS location tracking
* Navigation enhancements with audio cues and high-contrast visual lines
* "Trip Complete" summary showing total distance traveled and elevation avoided

### Advanced User Features & Moderation
* Time-limited email verification workflow for new user sign-ups
* Registered user profiles with the ability to view, edit descriptions, delete, or update media of their own past reports
* Guest user ability to view user profiles and filter reports by status (verified/unverified) or date
* Admin dashboard for comprehensive moderation (delete/edit any report, hide verifications/comments)
* Admin controls for user account management (ban/unban user status)

### Performance & Resilience
* The system shall update map statuses in at most 30 seconds upon data validation across all connected clients.
* Offline map caching mechanism to support limited functionality during internet loss