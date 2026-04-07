# Milestones Roadmap

## Milestone 0: Preparation for MVP

### Planning & Documentation
* Define project requirements and set up the wiki
* Refine and create user scenarios (Verifier, Routing, Reporting, Guest User)
* Design sequence diagrams for all major user flows
* Conduct comparative analysis of mapping APIs for accessibility routing
* Establish Git conventions, PR templates, and the project logo

### Architecture & Design
* Design frontend UI/UX mockups on Figma
* Synchronize frontend and backend teams for tech stack and roadmap decisions

### Backend Foundation
* Set up the initial Spring Boot project with user and report entities
* Implement user authentication with JWT (register, login, middleware)
* Develop endpoints for report CRUD, verification, and media uploads
* Define public/protected endpoint access rules and generate Swagger documentation
* Implement the core routing algorithm

### Frontend & Mobile Foundation
* Integrate the interactive map with GPS centering and location search
* Build UI components for login/signup, report panels, and route recommendations
* Connect backend APIs for reports and routing operations
* Develop the mobile visual map, profile pages, guest user mode, and comment sections

### DevOps & Infrastructure
* Configure CI/CD pipelines for web and mobile applications
* Establish branch protection and push trigger rules
* Deploy backend and frontend environments
* Build and distribute mobile APKs
* Execute full-stack integration testing

---

## Milestone 1: Minimum Viable Product (MVP)

### Planning & Documentation
* Finalize comprehensive requirements documentation and update the project wiki
* Complete use case diagrams and detailed user scenarios
* Plan system architecture and generate class diagrams
* Map interaction models and data flows via sequence diagrams

### Core Authentication & Map Interface
* Implement user sign-up, login, and secure password validation
* Configure guest user access and basic role-based viewing permissions
* Integrate the interactive map centered on the user's current GPS location

### Reporting & Crowdsourced Validation
* Enable accessibility report submissions with manual or GPS-based pin placement
* Support media uploads (photos), text descriptions, and predefined issue tagging
* Display pending/unverified reports with specific indicators (e.g., exclamation mark)
* Build detailed issue panels featuring an integrated media player for attached photos
* Implement the community verification mechanism to confirm submitted reports

### Routing & Navigation Engine
* Execute the geospatial routing algorithm based on crowdsourced data
* Calculate ETA and total distance for generated routes
* Display color-coded paths indicating accessibility levels (Green, Yellow, Red)
* Generate and present multiple route options for user selection

### Deployment & Device Permissions
* Deploy web and mobile applications to respective stores and hosting platforms
* Prompt explicit application permission requests for device location and local media access

---

## Milestone 2: Advanced Features, Gamification & Engagement

### Report Feed & User Search Modules
* Develop a paginated report listing API supporting filtering by date, tag, and verification status
* Implement query logic to sort reports in the Feed by "Most Recent", "Closest Distance", and "Highest Voted"
* Design the UI/UX for the Feed page to present crowdsourced reports in a vertical scrolling list
* Create report card components displaying a thumbnail preview, description snippet, distance from the user, and total agreements/disagreements
* Integrate infinite scroll and pull-to-refresh functionalities into the Feed page
* Implement navigation logic to redirect users to the detailed issue panel when a report card is tapped
* Develop a User Search interface allowing registered users to find others by exact username or display name and navigate to their public profile
* Implement strict session logic to explicitly block Guest users from the Report Feed and User Search modules, presenting a login prompt instead

### Gamification & Leaderboard
* Implement the core point system (+10 points for a new report, +5 points for a validation vote)
* Automate bonus (+20) or penalty (-15) point distribution based on a report's final verified or rejected status
* Develop the global Leaderboard interface and user ranking calculation logic
* Integrate the dynamic badge system ("Trusted Reporter", "Expert Mapper", "Top 10")

### Advanced Routing & Engagement
* Implement turn-by-turn navigation featuring audio cues and high-contrast visual lines
* Enable live GPS tracking with automatic rerouting within 3 seconds if the user deviates by more than 15 meters
* Activate user capabilities to comment on reports, as well as edit or delete their own past reports and media
* Develop the in-app notification center for report status changes and new comment alerts

---

## Milestone 3: Final (Administration, Security, Offline & Performance)

### Notifications & Lifecycle Management
* Develop the in-app notification center to log and deliver alerts for report status changes ("Verified" or "Rejected") and new comments, marking them as "read" upon interaction
* Configure the system to automatically trigger an in-app notification when a new milestone badge is awarded
* Implement real-time routing push notifications (safety alerts) delivered within 2 seconds to actively navigating users
* Develop automated email notifications for administrative actions, including generic reasons for account bans
* Implement automated background jobs to permanently delete reports with "Fixed" or "Rejected" statuses after a 7-day retention period
* Configure the database to persist "Pending" and "Verified" reports indefinitely unless manually removed by an Admin

### Feed, Search & Data Optimization
* Implement image compression and caching mechanisms to ensure performant loading of high-resolution media on the Feed page
* Utilize a caching layer for frequently accessed Feed data to reduce database load and improve fetch times
* Ensure sub-2-second response times for Feed retrieval, User Search queries, and navigation calculations under a load of 10,000 concurrent users

### Admin Dashboard & Moderation
* Develop a secure Admin Panel
* Create a global moderation workflow to allow admins to filter, review, delete, or edit all reports via a dedicated moderation feed
* Implement user account management capabilities (ban/unban) and automated violation emails

### Security & Account Management
* Implement the time-limited email verification and secure password reset workflows
* Complete account deletion and data anonymization processes to ensure map integrity and privacy compliance

### Accessibility, Localization & Theming
* Implement dynamic language selection (English, Turkish, Arabic) with full Right-to-Left (RTL) layout rendering support for Arabic without requiring an application restart
* Implement toggle controls for visual themes: "Light Mode", "Dark Mode", and "System Default"
* Implement a standalone "High Contrast" visual mode designed specifically for users with visual impairments
* Develop a "Voice Command" accessibility mode enabling hands-free search, navigation, and reporting via system-supported voice recognition with audible feedback

### Offline Capabilities & Resilience
* Implement offline map caching for up to a 5 km radius and store the currently active route locally
* Trigger an automatic "Offline Mode" warning with restricted actions when the connection drops or network latency exceeds 5000ms
* Achieve the 99.9% uptime standard and finalize cross-platform Quality Assurance (QA) testing