# D6. MVP Milestone Review

## D6.1 Project Status

#### Summary and decisions
For the MVP milestone of the Mapcess project, our primary objective was to deliver a fully functional core platform that allows users to view the interactive accessibility map, register for accounts, and contribute accessibility data (e.g., wheelchair ramps, elevators, or physical obstacles). We have successfully implemented the core frontend interfaces for both Web and Mobile, and stabilized the underlying backend API.

During this milestone phase, the team made several key strategic decisions:

* **Map and Routing Engine Selection:** We opted to use Open Route Service (ORS) because it is free, highly reliable, and performs exceptionally well for our core mapping and routing needs.
* **Positive Reporting System:** Since ORS lacks certain detailed accessibility data (such as specific ramps or accessible paths), we introduced "positive reports." Users can report these accessibility-enabling features, and our routing algorithm actively takes these positive reports into consideration to calculate genuinely accessible routes.
* **Scope Adjustment:** We decided to postpone active turn-by-turn navigation to future iterations. This allowed us to focus strictly on perfecting the core routing logic, crowdsourced data collection, and map visualization for the MVP.
* **Authentication:** To reduce friction for new users wanting to contribute to the map quickly, we opted for a streamlined registration process that does not require email verification at this stage.
* **Infrastructure and Cloud Services:** We chose Digital Ocean Droplets for server hosting and AWS S3 for scalable data storage. These services were selected to balance high performance and reliability with cost-effectiveness, specifically leveraging student benefits to maintain a sustainable development environment.
* **Inclusivity and Global Scope:** Our target audience is not limited strictly to individuals with disabilities; we designed Mapcess for everyone and the entire world. By not restricting the application to specific regions or user types, we have enabled global routing and reporting support, ensuring that any user, anywhere, can contribute to and benefit from the map.
* **Routing Mode Prioritization:** To ensure the highest quality in core logic, we focused exclusively on pedestrian mode for the MVP. Routing for cars or public transportation was intentionally excluded from this stage to perfect the walking-based accessibility algorithms.
---
#### Summary of feedback and reflections
The overall reception of our MVP application and the demo presentation was highly positive. As a team, we are proud of the progress we have made so far and are highly motivated to build upon this foundation using the valuable feedback we received.

**Key Strengths Highlighted During the Demo:**
* **Performance and Real-time Synchronization:** One of the most praised features was the speed of our routing calculations and the real-time visibility of newly added reports. Stakeholders appreciated the efficient frontend-backend communication, which allows all active users to instantly see new data on the map without delays.
* **Positive Reporting Mechanism:** The innovative approach of allowing "positive reports" was recognized as a major strength. Stakeholders commended this feature for effectively filling the gaps in existing map databases and significantly enhancing the real-world reliability of our accessible routing.

**Constructive Feedback and Future Action Items:**
* **Personalized Routing & Diverse Reports:** Stakeholders suggested expanding the variety of report types available. Additionally, there is a strong demand for personalized routing, where calculations are dynamically adjusted based on specific accessibility filters chosen by the user.
* **User Education and Accessibility Standards (Tutorials):** To ensure high-quality and accurate data crowdsourcing, feedback indicated the need for an in-app tutorial. This feature will educate users on official accessibility standards (e.g., explaining the maximum acceptable incline angle for a functional wheelchair ramp), guiding them on exactly what scientifically and practically qualifies as "accessible" or "inaccessible."
* **Gamification:** To incentivize continuous user engagement and active reporting, gamification is necessary. This strongly aligns with our existing roadmap, which already includes plans to implement leaderboards, a point system, badges, and community events.
* **Report Resolution Mechanism:** Currently, there is no workflow to mark a negative report as "fixed" (e.g., if a municipality repairs a broken sidewalk). We recognize this gap and have already opened the necessary issues in our backlog to implement a resolution feature.
* **Dedicated Report Feed:** A centralized feed page where users and authorities (like municipalities) can view, filter, and analyze reports in specific locations was highly recommended to facilitate real-world action. The implementation of this dashboard was already part of our future planning.
* **Notification System:** Users need to be informed about the status of their reports (e.g., when a report gets verified) and any interactions, such as comments. Developing a robust notification system is currently in our pipeline and will be implemented in the upcoming phases.

## D6.2 Deliverables

| Deliverable                          | Status | Link and Description                                                                                                                                                                                     |
|--------------------------------------|---|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| API Documentation with Swagger | ✅ | [api.mapcess.live](https://api.mapcess.live/swagger-ui/index.html)                                                                                                                                             |
| Deployed Application             | ✅ | [www.mapcess.live](https://www.mapcess.live)                                                                                                                                             |
| MVP Release                          | ✅ | The first integrated [release](https://github.com/bounswe/bounswe2026group1/releases/tag/mvp-milestone) of the Mapcess platform, encompassing core features for early users and testing. |
| Test Plan                            | ✅ | [Test Plan wiki](https://github.com/bounswe/bounswe2026group1/wiki/Test-Plan)                                                                                                            |
| Communication Plan                   | ✅ | [Communication Plan wiki](https://github.com/bounswe/bounswe2026group1/wiki/Communication-Plan)                                                                                          |
| Requirements document                | ✅ | [Requirements wiki](https://github.com/bounswe/bounswe2026group1/wiki/Requirements)                                                                                                      |
| Scenarios                            | ✅ | All five [scenarios](https://github.com/bounswe/bounswe2026group1/wiki/Verifier) pass end-to-end on web and mobile.                                                                      |
| Projet Plan                          | ✅ | [Project Plan](https://github.com/bounswe/bounswe2026group1/wiki/Project-Plan)                                                                                                           |
| Responsibility Assignment Matrix     | ✅ | [RAM](https://github.com/bounswe/bounswe2026group1/wiki/RAM)                                                                                                                             |
| Use Case Diagram                     | ✅ | [Use Case Diagram](https://github.com/bounswe/bounswe2026group1/wiki/Use-Case-Diagram-(Final))                                                                                           |
| Class Diagram                        | ✅ | [Class Diagram](https://github.com/bounswe/bounswe2026group1/wiki/Class-Diagram-(Final))                                                                                                                                                                        |
| Sequence Diagram                     | ✅ | [Sequence Diagram](https://github.com/bounswe/bounswe2026group1/wiki/Sequence-Diagram-(Final))                                                                                                                                                                       |
| Git & Workflow Conventions           | ✅ | [Git & Workflow Conventions](https://github.com/bounswe/bounswe2026group1/wiki/Git-&-Workflow-Conventions)                                                                                                                                                                        |
| Milestone Review                  | ✅ | Milestone review report was written                                                                                                                                                      |
| Individual Contribution Reports   | ✅ | One per team member, contribution reports were written                                                                                                                                   |

### Reflection
The delivery of this milestone represents a significant step forward, as all core architectural components—Backend, Web, and Mobile—are now fully synchronized and operational. The most critical achievement was the successful implementation of our crowdsourced data ecosystem, which seamlessly blends third-party ORS data with our user-generated reports. This system robustly handles both positive reports (e.g., functional ramps, accessible paths) to uncover new accessible routes, and negative reports (e.g., physical obstacles, broken pavements) to help users avoid hazards.

With the MVP successfully released and the core technical requirements met, our focus now shifts to refining the platform. Based on the valuable feedback gathered during our MVP demo, our primary goal leading up to the final milestone is to implement the features outlined in our action items. We are strongly committed to enhancing the overall usability and user experience (UX) of both the Mobile and Web applications to make them more intuitive for all users. The solid, modular infrastructure we established in this phase will smoothly facilitate the integration of these upcoming improvements—such as user education tutorials, personalized routing, gamification, report resolution mechanisms, and notification systems—ensuring a highly polished and impactful final product.

## D6.3 Requirements

The following tables outline the functional and non-functional requirements that have been successfully implemented and addressed until the MVP milestone.

### 1. Functional Requirements

| ID | Module / Category | Requirement Description |
| :--- | :--- | :--- |
| **1.1.1.1.1** | Guest Users | Guest users shall be able to search for specific destinations using the search bar. |
| **1.1.1.1.2** | Guest Users | Guest users shall be able to start turn-by-turn navigation to a selected destination. |
| **1.1.1.1.4** | Guest Users | Guest users shall be able to view crowdsourced reports on the map. |
| **1.1.1.1.5** | Guest Users | Guest users shall be able to open detailed issue panels to view reports. |
| **1.1.1.1.6** | Guest Users | Guest users shall be able to play or view media (photos/videos) attached to the reports. |
| **1.1.1.1.9** | Guest Users | Guest users shall be able to sign-up to create an account. |
| **1.1.1.1.10**| Guest Users | Guest users shall be able to view comments left by other users on crowdsourced reports. |
| **1.1.1.2.1** | Registered Users | Registered users shall be able to submit new accessibility reports with photos, a manually selected or GPS-based location, a tag chosen from predefined categories, and text descriptions. |
| **1.1.1.2.2** | Registered Users | Registered users shall be able to verify and confirm the validity of a report submitted by other users. |
| **1.1.1.2.3** | Registered Users | Registered users shall be able to perform the same actions as guest users except sign-up. |
| **1.1.1.2.9** | Registered Users | Registered users shall be able to manually select or adjust the report location on the map instead of relying solely on their current GPS position. |
| **1.1.1.2.10**| Registered Users | Registered users shall be able to assign a tag to their report by selecting from a predefined set of accessibility issue categories. |
| **1.1.1.2.11**| Registered Users | Registered users shall be able to add comments on reports. |
| **1.1.2.1** | Sign up & Login | Users shall provide their real names, e-mail addresses, and passwords to sign up. |
| **1.1.2.2** | Sign up & Login | E-mail addresses shall be unique. |
| **1.1.2.3** | Sign up & Login | User passwords shall be at least 8 characters long and contain a minimum of 1 uppercase letter, 1 lowercase letter, and 1 special character (e.g., !,@,_,-). |
| **1.1.3.2** | Profile Preferences | Users shall be able to grant or revoke application permissions for device location sharing and media/gallery access. |
| **1.1.4.1** | Session Management | The system shall pause any restricted action initiated by a guest user and present a login interface for actions restricted to registered users, such as verifying a report. |
| **1.2.1.1** | Map Interface | The system shall load an interactive map centered on the current GPS location upon opening. |
| **1.2.1.2** | Map Interface | The system shall display pending, unverified reports using specific indicators (e.g., an exclamation mark pin). |
| **1.2.1.3** | Map Interface | The system shall dynamically update the map interface when a report is verified by a user (e.g., changing pin color to red for an inaccessible route). |
| **1.2.2.1** | Reporting Module | The system shall automatically suggest the user's current GPS location as the report pin, but shall allow the user to manually reposition the pin on the map before submission. |
| **1.2.2.2** | Reporting Module | The system shall allow users to upload a maximum of 5 media files (photos or videos) from their local device gallery for a single report. |
| **1.2.2.3** | Reporting Module | The system shall provide a text field with a maximum character limit of 1000 for users to write a description of the reported issue. |
| **1.2.2.4** | Reporting Module | The system shall process, log, and store report data (media, description, location, tag) into the central crowdsourced database. |
| **1.2.2.5** | Reporting Module | The system shall display a success or action confirmation popup upon successful report submission. |
| **1.2.2.6** | Reporting Module | The system shall provide a tag selection interface presenting a predefined, fixed set of accessibility issue categories (e.g., Missing Ramp, Broken Elevator, Narrow Passage, Wet Floor, Construction, Other) for the user to choose from when creating a report. |
| **1.2.2.7** | Reporting Module | The system shall store the selected tag alongside the report's media, description, and location data in the central database. |
| **1.2.2.8** | Reporting Module | The system shall display a real-time character count indicator (e.g., "950/1000") within the description text field and prevent further input once the 1000-character limit is reached. |
| **1.2.3.1** | Validation Module | The system shall display a detailed issue panel containing the report description and attached media when a report is clicked. |
| **1.2.3.2** | Validation Module | The system shall provide an integrated media player to view or play attached media files. |
| **1.2.3.3** | Validation Module | The system shall update the central database and log the validation event when a user clicks the verify button. |
| **1.2.3.4** | Validation Module | The system shall track and maintain a count of both agreements and disagreements for each report. |
| **1.2.3.6** | Validation Module | The system shall assign the status Pending to newly created reports until they meet the defined verification or rejection thresholds based on agree and disagree votes (both count and ratio). |
| **1.2.3.7** | Validation Module | The system shall automatically change a report's status from "Pending" to "Verified" when it receives a minimum of 5 total agreements and the ratio of agreements to total votes is at least 60%. |
| **1.2.3.8** | Validation Module | The system shall automatically change a report's status from "Verified" to "Unverified" when its ratio of agreements to total votes falls below 60% and it has received a minimum of 5 total disagreements. |
| **1.2.3.11**| Validation Module | The system shall allow registered users to modify (change from agree to disagree, or vice versa) or completely withdraw their previously cast validation vote on an "Unverified" report. |
| **1.2.4.1** | Routing Engine | The system shall geolocate searched destinations and cross-reference geographic data with the user's selected accessibility filters. |
| **1.2.4.2** | Routing Engine | The system shall utilize a geospatial routing algorithm and existing crowdsourced data to calculate accessible paths. |
| **1.2.4.3** | Routing Engine | The system shall calculate and display the total distance and estimated time of arrival (ETA) for generated routes. |
| **1.2.4.4** | Routing Engine | The system shall display a color-coded path on the map preview to indicate accessibility levels (e.g., Green = accessible, Yellow = manageable, Red = avoid). |
| **1.2.4.5** | Routing Engine | The system shall offer and display multiple route options for the user to review. |

### 2. Non-functional Requirements

| ID | Category | Requirement Description |
| :--- | :--- | :--- |
| **2.2.1** | Performance | The system shall reflect validated report status updates (e.g., changing a pin from unverified to verified) on the map interface across all active client sessions within exactly 30 seconds of the database update. |
| **2.2.2** | Performance | The system shall load the initial map interface and render the user's current GPS location within 5 seconds on a standard 4G network or equivalent broadband connection. |
| **2.2.3** | Performance | The routing engine shall calculate and return a route (including distance, ETA, and accessibility filters) within 2 seconds for distances under 50 km. |
| **2.3.1** | Privacy & Security | The system shall display a native operating system permission dialog requesting explicit user consent before accessing the device's GPS hardware for the first time. |
| **2.3.2** | Privacy & Security | The system shall display a native operating system permission dialog requesting explicit user consent before accessing the device's local file system or media gallery for the first time. |
| **2.3.3** | Privacy & Security | The system shall encrypt all user passwords and sensitive personal data at rest using AES-256 encryption and in transit using TLS 1.3 protocols to ensure data security. |
| **2.5.1** | Portability & Compatibility| The system's web application shall be fully functional, responsive, and render correctly on the latest two major versions of Google Chrome, Apple Safari, Mozilla Firefox, and Microsoft Edge. |
| **2.5.2** | Portability & Compatibility| The system's mobile application shall be fully functional and installable on Apple devices running iOS 15.0 or later, and Android devices running Android 10.0 (API level 29) or later. |
| **2.6.1** | Capacity & Scalability | The system shall strictly reject any individual media (photo/video) file upload that exceeds 15.0 MB in size. |

## D6.4 Testing

### D6.4.1 Test Plan & Strategy
#### Overview

Mapcess follows a multi-layered testing strategy covering all three application components — **Backend API** (Spring Boot/Java), **Web App** (React/Vite), and **Mobile App** (Flutter/Dart). Each layer applies test techniques appropriate to its technology stack, with an emphasis on unit and integration testing of business-critical paths.

---

#### Backend API (Spring Boot)

**Framework:** JUnit 5 + Mockito + Spring MockMvc (`maven-surefire-plugin`)

**Test layers:**

| Layer | Annotation / Technique | Purpose |
|---|---|---|
| Controller | `@WebMvcTest` + `MockMvc` | Validates HTTP request routing, status codes, and response bodies without starting a full server |
| Service | `@ExtendWith(MockitoExtension.class)` | Pure unit tests with mocked dependencies; covers business logic in isolation |
| Repository | `@DataJpaTest` | Validates JPA queries against an in-memory database |
| Integration | `RouteServiceLiveOrsIntegrationTest` | Live ORS API smoke test; skipped in CI unless `ORS_API_KEY` env var is set |

**Scope of coverage:**

- `AuthController` — registration (success, validation failure, duplicate email, weak password), login (success, validation failure, bad credentials)
- `MediaController` — file upload (valid JPEG, correct URL, links to report, unsupported type, empty file, report not found, S3 failure)
- `ReportService` — report CRUD, voting, flagging, ramp-assisted routing logic (17 cases)
- `RegisteredUserService` — user registration and login flows (6 cases)
- `S3MediaService` — S3 upload, presigned URL generation, error propagation (9 cases)
- `OrsRoutingClient` — routing request construction and response parsing (7 cases)
- `PublicSseService` — SSE subscription limits and rate-limiting (3 cases)
- `RouteRepository` — route persistence query (1 case)

**Test execution:** `mvn test` generates a Surefire HTML report at `backend/target/reports/surefire.html`.

---


#### Web App (React + Vite)

**Framework:** Vitest + React Testing Library + jsdom

**Test strategy:** Component and unit tests colocated with source files (`*.test.js` / `*.test.jsx`). Tests run in a jsdom browser simulation; network calls are mocked via `vi.fn()` / `vi.mock()`.

**Scope of coverage:**

| Test file | What is tested |
|---|---|
| `Login.test.jsx` | Rendering, password visibility toggle, form input behaviour |
| `Signup.test.jsx` | Rendering, form inputs, validation (empty fields, weak password, terms not accepted) |
| `Home.test.jsx` | Location search bar — suggestions, debounce threshold, error states, keyboard shortcuts (Escape) |
| `ReportPanel.test.jsx` | Report detail rendering, agree/disagree voting, follow toggle, comment deletion |
| `CreateReportPanel.test.jsx` | Rendering, category selection, form validation (no location / no category / no description), cancel callback |
| `AuthContext.test.jsx` | Initial auth state from localStorage, `login()` / `logout()` state and persistence |
| `authService.test.js` | `loginUser` and `registerUser` — API call construction, response mapping, error propagation |
| `sseClient.test.js` | EventSource creation, connection lifecycle, all SSE event types (report-updated, media-added, report-created, report-deleted) |
| `useSseSync.test.js` | `applyReportUpdatedToCache` — field updates, status mapping, no-op on non-matching IDs |

**Test execution:** `npm test` (or `npx vitest run`) generates a JUnit XML and a self-contained HTML report at `frontend/test-results/report.html`.

---

#### Mobile App (Flutter)

**Framework:** `flutter_test` (Dart VM + widget test runner)

**Test strategy:** Unit tests for model/parsing logic (`sse_event_test.dart`) and widget tests for UI component behaviour (`widget_test.dart`). Shared preferences are mocked via `SharedPreferences.setMockInitialValues({})`.

**Scope of coverage:**

| Test file | What is tested |
|---|---|
| `sse_event_test.dart` | `SseEvent.tryParse` — all event types (REPORT_UPDATED, MEDIA_ADDED, REPORT_CREATED, REPORT_DELETED), malformed JSON returns null, missing optional fields, `toString` output |
| `widget_test.dart` | App smoke test (widget tree renders), `ApiException` message mapping (401, 409, 500, backend message precedence), Login/Register validation (empty fields, password requirements, terms not accepted) |

**Test execution:** `flutter test --reporter=json` produces JUnit XML and the HTML report at `mobile/test-results/report.html`.


### D6.4.2 Test Execution Reports

- **Backend API:** [index.html](https://github.com/user-attachments/files/26646017/index.html) | [junit.xml](https://github.com/user-attachments/files/26646019/junit.xml)
   - Clean HTML Format: [index.html](https://github.com/user-attachments/files/26646227/index.html)

- **Web App:** [index.html](https://github.com/user-attachments/files/26645981/index.html) | [junit.xml](https://github.com/user-attachments/files/26645985/junit.xml)
- **Mobile App:** [index.html](https://github.com/user-attachments/files/26646015/index.html) | [junit.xml](https://github.com/user-attachments/files/26646016/junit.xml)

### D6.4.3 Impact Analysis

- **Coverage:** The backend test suite covers all active controllers and major service classes across four packages: `controller` 14/14 (100%), `service` 42/43 (97.7%), `repository` 1/1 (100%), and root context load 1/1 (100%). The one skipped service test (`RouteServiceLiveOrsIntegrationTest`) is an optional live integration test that requires a real ORS API key and does not represent a gap in functional coverage. On the web, 92 unit and component tests pass across all 9 active test files; the 4 `system-err` entries are jsdom environment artefacts and do not represent test logic failures. All 16 mobile tests pass, covering the SSE event parsing model and core authentication UI widgets.

- **Bug Detection:**
  1. **[#157](https://github.com/bounswe/bounswe2026group1/issues/157)** (`BackendApplicationTests`) — CI test context failed because `application-test.properties` lacked stub AWS property values. Fixed by adding dummy values.
  2. **[#133](https://github.com/bounswe/bounswe2026group1/issues/133)** (`SocialAuthButtons.test.jsx`, `Login.test.jsx`, `Signup.test.jsx`) — Five tests failed after Google/Apple auth buttons were removed without cleaning up the assertions. Stale tests were commented out.
  3. **[#244](https://github.com/bounswe/bounswe2026group1/issues/244)** (`OrsRoutingClientTest`) — ORS routing client hard-coded `encodedpolyline` format but ORS returns GeoJSON by default. Seven tests were added covering both geometry response shapes.
  4. **[#352](https://github.com/bounswe/bounswe2026group1/issues/352)** (`CreateReportPanel.test.jsx`, `ReportServiceTest`) — Ramp reports posted to the wrong endpoint, making them invisible to the routing system. Tests updated to assert new error messaging and the 400 response path.
  5. **[#338](https://github.com/bounswe/bounswe2026group1/issues/338)** (`ReportPanel.test.jsx`) — Agree/disagree vote state not syncing across report cards. `onVoteChange` tests updated alongside the fix to assert correct state transitions.

- **Readiness:** All three components build and their test suites pass in CI with no open failures blocking the current release candidate. The one skipped test (`RouteServiceLiveOrsIntegrationTest`) requires a live ORS API key and is tracked for manual verification before final deployment; `SocialAuthButtons` component tests are deferred until OAuth endpoints are provisioned.


## D6.5 Planning and Team Process

**1. Description of Team Organization and Management**
Our team organized the project by dividing into functional sub-teams (Frontend, Backend, Mobile, and DevOps), with members taking on both primary and secondary roles to balance the workload and prevent bottlenecks. We managed the project by breaking the overall scope into distinct phases: Milestone 0 (Pre-Release), MVP Milestone, Milestone 2, and the Final Milestone. 

Workload distribution was managed using a Work Breakdown Structure (WBS), where major deliverables (like the Map Routing System or the Report feed) were broken down into smaller, manageable tasks and mapped directly to GitHub Issues. We held regular online meetings to review progress, finalize technical strategies, and generate clear Action Items with assigned owners and due dates. Core logic, such as the report validation system, was discussed during these meetings to ensure better performance and catch logical leakages early.

Before transitioning into the coding phases for our milestones, we utilized Use Case, Sequence, and Class diagrams to visualize our system architecture. This design phase was crucial for aligning the Frontend and Backend teams on data structures and API interactions before implementation began. Also, we created extra scenarios for possible interactions and this ensures better planning in the early phase of the project. 

**2. Evaluation of Processes**

* **2.1 Team Meetings:** We held weekly online meetings to synchronize our progress across the sub-teams. During these meetings, we discussed architectural roadblocks (e.g., opting to use our own user reports for obstacle avoidance rather than self-hosting a 100GB+ OSM graph dataset) and distributed unassigned tasks. Every meeting was documented with formal meeting notes and a tabular "Action Items" list with explicit owners and deadlines.
* **2.2 Issue Creation and Pull Requests:** We managed our workload using GitHub Issues. Each issue was tagged with specific labels (backend, frontend, bug, enhancement) and tied directly to a milestone.
  * *Process Change:* Early in the project, review requests were sometimes delayed, or PRs were merged with performance flaws. We implemented a strict PR review policy. This proved highly effective when peer reviews successfully caught and patched critical performance-related issues before they were merged into the main branch.
* **2.3 Environment and DevOps Standardization:**
  * *Process Change:* Mid-sprint, local development environments broke for several team members due to missing API keys. We recognized a flaw in our DevOps process and established a strict policy requiring the `.env.example` file to be updated and synchronized whenever a new environment variable was introduced.

**3. Evaluation of Tools**

* **GitHub (Issues, Projects, and PRs):** GitHub served as our central source of truth. We utilized Project Boards to track the flow of tasks from "Backlog" to "Done." By strictly tagging issues and tying every Pull Request to a specific Milestone, we maintained high traceability. Each PR being tied to an issue prevented feature creep and kept the team focused on core acceptance criteria.
* **Docker & Spring Boot Integrations:** Utilizing Docker to run PostgreSQL locally was a major success. To ensure all developers were testing against the same data states, we utilized Spring Boot's schema generation alongside a `data.sql` seed script. This eliminated "it works on my machine" discrepancies.
* **Postman & Swagger:** Postman was initially utilized to bridge the gap between the Backend and Frontend/Mobile teams. By maintaining and sharing a common Postman Collection, frontend developers could test and integrate endpoints without needing to manually inspect backend Java code. Postman was used successfully until we transitioned to using Swagger for live, automated API documentation.
* **WhatsApp:** WhatsApp was used for instant communication and urgent matters. For example, we used it to inform members in case they missed a meeting or might not have seen an urgent issue on GitHub. Additionally, we used it to coordinate task hand-offs, checking in with teammates on completion times when tasks were blocking other assignments.

* **Lucidchart and Plant UML (UML Diagramming)**: We utilized Lucidchart and Plant UML to collaboratively design and iterate on our UML diagrams. Having a shared, visual representation of our Sequence and Class diagrams allowed us to resolve architectural ambiguities early. It served as a vital reference point when structuring our database models and planning the complex routing logic between the user interface and the backend.

**4. Links and Documentation**

* **Detailed Project Plan & GitHub Project Board:** (https://github.com/orgs/bounswe/projects/144)
* **Meeting Reports Archive:** (https://github.com/bounswe/bounswe2026group1/wiki#-weekly-meetings)

**Appendix (Screenshots):**
*<img width="1918" height="814" alt="Ekran görüntüsü 2026-04-11 201324" src="https://github.com/user-attachments/assets/ebbff54a-9a92-4802-b976-8f37228573c6" />
*<img width="1901" height="745" alt="image" src="https://github.com/user-attachments/assets/02b46fc0-6b21-4f74-aff1-dde6d69cc017" />

*<img width="1904" height="746" alt="image" src="https://github.com/user-attachments/assets/afb135ab-80fb-4846-a58f-e2fc771ec6bb" />

*<img width="1903" height="751" alt="image" src="https://github.com/user-attachments/assets/c205a351-2689-45d6-b5cf-7424b741e1ab" />

*<img width="1899" height="717" alt="image" src="https://github.com/user-attachments/assets/ee3b70ec-51be-4dd1-b910-4de73df5c904" />

*<img width="1905" height="751" alt="image" src="https://github.com/user-attachments/assets/94f4339f-2135-459d-beb9-56b914ddbf09" />

*<img width="1902" height="754" alt="image" src="https://github.com/user-attachments/assets/c742e906-d30e-4b86-8b5c-37fa936b3720" />

*<img width="1903" height="751" alt="image" src="https://github.com/user-attachments/assets/e6f4c8d4-bb75-410d-beb8-01eb5ff6acf6" />

---

# D7. Individual Contributions

## Efe Feyzi Mantaroğlu (Backend)

1. **Responsibilities:**
    - Creating the spring-boot initialization
    - Negative routing (Escaping from polygons), positive routing (Using ramps)
    - Building the database
    - Communication with frontend, documenting and messaging the changes on the API
    - Reviewing the PR's and ensuring whole system works by testing manually.
2. **Main Contributions:**
    - Modified the routing algorithm and added positive report following.
    - Built the search bar for the web
    - Built the routing actions on the web
    - Deployed the app on DigitalOcean and did the necessary nginx configuration
    - Tested the mobile app and frontend thoroughly on every iteration, ensuring it works
    - Among 123 PR's I authored 45 of them and reviewed 34 of them.
    - Implemented SSE for instant frontend updates.
   
3. **Significant Issues (Top 3 per category):**
    - **Code-Related:**
        - [Issue #186](https://github.com/bounswe/bounswe2026group1/issues/186): Deploying the API on the web. This included creating a DigitalOcean droplet, using Docker image, writing the necessary nginx configs and .env variables. It also involved getting a domain and adding it to the DNS.
        - [Issue #251](https://github.com/bounswe/bounswe2026group1/issues/251): Implementing the SSE stream for real-time updates. This involved creating a new service to manage client subscriptions, modifying the report creation and verification logic to broadcast events, and updating the frontend to listen for these events and update the map accordingly.
        - [Issue #152](https://github.com/bounswe/bounswe2026group1/issues/152): Adds the RAMP report so users can add ramps that are non-existent on OSM data.
    - **Non-Code-Related:**
        - [Issue #123](https://github.com/bounswe/bounswe2026group1/issues/123): Suggested disabling direct pushed to main.
        - [Issue #28](https://github.com/bounswe/bounswe2026group1/issues/28): Finalized the use case diagram for the MVP features, ensuring that all user interactions and system functionalities are accurately represented.
        - [Issue #14](https://github.com/bounswe/bounswe2026group1/issues/14): Created a scenario and a wiki page for the report verification feature in web app, detailing the user journey from clicking on a report to verifying it, and ensuring that the scenario covers all relevant edge cases and user interactions.

4. **Pull Requests:**
    - [PR #155](https://github.com/bounswe/bounswe2026group1/pull/155): [Backend] Add Positive Report Type: Ramp - Introduced the positive-routing pipeline.
        - Live integration test hitting the real ORS service to verify wheelchair + ramp-assisted routing end-to-end - [RouteServiceLiveOrsIntegrationTest.java](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/service/RouteServiceLiveOrsIntegrationTest.java)
    - [PR #256](https://github.com/bounswe/bounswe2026group1/pull/256): [Backend] Implement SSE stream for report and media updates - built the Server-Sent Events pipeline broadcasting report create/delete/verify and media upload events to all connected clients in real time.
        - Unit tests for the public SSE emitter service (subscription lifecycle, broadcast fan-out) - [PublicSseServiceTest.java](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/service/PublicSseServiceTest.java)
    - [PR #242](https://github.com/bounswe/bounswe2026group1/pull/242): [Web] Add location search bar to center the map - implemented the Nominatim-backed location search bar that recenters the Leaflet map on the selected result.
        - Component tests covering the search bar input, result rendering, and map-recentering behavior - [Home.test.jsx](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/pages/Home.test.jsx)
    - [PR #357](https://github.com/bounswe/bounswe2026group1/pull/357): [Backend] Return shortest route between wheelchair and ramp-assisted routes
        - Tested manually on the app. Also updated the CreateReportPanel failure-path assertion to match the new "server error" toast copy - [CreateReportPanel.test.jsx](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/components/CreateReportPanel.test.jsx)
    - [PR #353](https://github.com/bounswe/bounswe2026group1/pull/353): [Bug] Ramp reports created via generic /api/reports endpoint instead of /api/reports/ramp
        - Tested manually on the app
    - [PR #351](https://github.com/bounswe/bounswe2026group1/pull/351): [Backend] Add Adminer for remote database management
        - Tested locally
    - [PR #345](https://github.com/bounswe/bounswe2026group1/pull/345): [Web] Fix broken ReportPanel tests from bad merge
        - Updated vote mock payloads to include `userVote` and removed stale `onVoteChange` cases that no longer matched the component's new vote-state flow - [ReportPanel.test.jsx](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/components/ReportPanel.test.jsx)
    - [PR #328](https://github.com/bounswe/bounswe2026group1/pull/328): [Backend] Edit seed data and logic for MVP backend features
        - Tested locally
    - [PR #274](https://github.com/bounswe/bounswe2026group1/pull/274): [Backend] Fix SSE broadcast race condition in report create and delete
        - Tested locally
    - [PR #271](https://github.com/bounswe/bounswe2026group1/pull/271): [Backend] Add SSE broadcasts for report creation and deletion
        - Extended ReportService tests to verify that `broadcastReportCreated` and `broadcastReportDeleted` are invoked on the PublicSseService during create/delete flows - [ReportServiceTest.java](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/service/ReportServiceTest.java)
    - [PR #246](https://github.com/bounswe/bounswe2026group1/pull/246): [Backend] Handle GeoJSON Geometry In ORS Routing Client And Fix Seed Data Ramp Tag
        - No tests
    - [PR #245](https://github.com/bounswe/bounswe2026group1/pull/245): [Web] Add route recommendation UI with origin/destination selection
        - Tested locally
    - [PR #238](https://github.com/bounswe/bounswe2026group1/pull/238): [Web] Fix failing tests after expired JWT logout changes
        - Updated ReportPanel vote-while-logged-out assertion to expect navigation to /login instead of an error message - [ReportPanel.test.jsx](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/components/ReportPanel.test.jsx), [CreateReportPanel.test.jsx](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/components/CreateReportPanel.test.jsx)
    - [PR #236](https://github.com/bounswe/bounswe2026group1/pull/236): [Backend] Fix wheelchair route missing due to geometry_format not set in ORS request
        - No tests
    - [PR #234](https://github.com/bounswe/bounswe2026group1/pull/234): [Web] Fix 403 on report submission due to expired JWT not being detected
        - Tested locally
    - [PR #227](https://github.com/bounswe/bounswe2026group1/pull/227): [DevOps] Auto-assign Start Date, Target Date, Size, and Estimate for Project Issues
        - No tests required
    - [PR #225](https://github.com/bounswe/bounswe2026group1/pull/225): [DevOps] Fix Deploy Script to Force-Sync With main Branch
        - Tested manually on the remote machine
    - [PR #223](https://github.com/bounswe/bounswe2026group1/pull/223): [Web] Fix API Header Merge to Preserve Auth and API Key Headers
        - Tested locally
    - [PR #212](https://github.com/bounswe/bounswe2026group1/pull/212): [DevOps/Backend] Fix deploy git pull and configurable CORS origins
        - Tested locally
    - [PR #210](https://github.com/bounswe/bounswe2026group1/pull/210): [Backend] Fix APP_SERVER_URL docker-compose variable syntax
        - No tests
    - [PR #209](https://github.com/bounswe/bounswe2026group1/pull/209): [Backend] Fix Swagger HTTPS server URL
        - Tested manually on the remote machine
    - [PR #207](https://github.com/bounswe/bounswe2026group1/pull/207): [DevOps] Build backend Docker image on CI and deploy pre-built image to droplet
        - Verified via successful CI run
    - [PR #205](https://github.com/bounswe/bounswe2026group1/pull/205): [Backend] Disable API Key For the MVP
        - Tested locally
    - [PR #202](https://github.com/bounswe/bounswe2026group1/pull/202): [Backend] Expose userVote in report API responses
        - Added `getAll_withAuthenticatedUser_returnsUserVote` service test verifying that `ReportResponse.userVote` is populated from the current user's vote tuples - [ReportServiceTest.java](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/service/ReportServiceTest.java)
    - [PR #193](https://github.com/bounswe/bounswe2026group1/pull/193): [DevOps][Backend] Fix Swagger UI HTTPS Request URLs Behind Nginx Reverse Proxy
        - Tested manually on the remote machine
    - [PR #191](https://github.com/bounswe/bounswe2026group1/pull/191): [DevOps] Set Up CI/CD Auto-Deploy on Merge to Main
        - Verified by successful CI run
    - [PR #189](https://github.com/bounswe/bounswe2026group1/pull/189): [DevOps] Deploy Backend API
        - Tested manually on the remote machine
    - [PR #184](https://github.com/bounswe/bounswe2026group1/pull/184): [Mobile] Embed API Key In Mobile App Requests
        - Tested locally
    - [PR #183](https://github.com/bounswe/bounswe2026group1/pull/183): [Web] Embed API Key In Web App Requests
        - Tested locally
    - [PR #173](https://github.com/bounswe/bounswe2026group1/pull/173): [Backend] Increase Obstacle Path Buffer From 5m to 10m
        - No tests required
    - [PR #171](https://github.com/bounswe/bounswe2026group1/pull/171): [Web] Ask and Render Routes From Backend with Right-Click
        - Added a full CreateReportPanel component test suite covering rendering, category selection, form validation (missing location/category/description), close/cancel handlers, and successful submission - [CreateReportPanel.test.jsx](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/components/CreateReportPanel.test.jsx), [ReportPanel.test.jsx](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/components/ReportPanel.test.jsx)
    - [PR #169](https://github.com/bounswe/bounswe2026group1/pull/169): [Web] Center map on user's GPS location on load
    - [PR #158](https://github.com/bounswe/bounswe2026group1/pull/158): [DevOps][Bug] Fix BackendApplicationTests Fails
    - [PR #124](https://github.com/bounswe/bounswe2026group1/pull/124): [Backend] Add Swagger API Documentation to Backend
        - No tests required
    - [PR #122](https://github.com/bounswe/bounswe2026group1/pull/122): [Backend] Add Request and Response Logging to Controllers
        - Tested locally
    - [PR #114](https://github.com/bounswe/bounswe2026group1/pull/114): [Backend] Add CORS Configuration to Allow Frontend and Mobile Web Requests
        - Tested locally
    - [PR #110](https://github.com/bounswe/bounswe2026group1/pull/110): [Backend] Configure public and protected endpoint access rules
        - Tested locally
    - [PR #104](https://github.com/bounswe/bounswe2026group1/pull/104): [Backend] Add seed data script for local development
        - No tests required
    - [PR #85](https://github.com/bounswe/bounswe2026group1/pull/85): [Backend] Set Up Postman Collection
        - No tests required
    - [PR #82](https://github.com/bounswe/bounswe2026group1/pull/82): Add CRUD implementation for Reports
        - Added the initial ReportService unit test suite covering getAll, getById (found/not-found), create (valid/invalid user), update, and delete (existing/non-existing) - [ReportServiceTest.java](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/service/ReportServiceTest.java)
    - [PR #61](https://github.com/bounswe/bounswe2026group1/pull/61): Add Initial Files for Spring Backend
        - Created the initial `contextLoads` smoke test verifying the Spring application context boots cleanly - [BackendApplicationTests.java](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/BackendApplicationTests.java)

5. **Additional Information**
    - Wrote the automation that auto-assigns Start Date / Target Date / Size / Estimate for project issues ([#227](https://github.com/bounswe/bounswe2026group1/pull/227)), reducing manual project-board overhead for the whole team.
    - Presenter for intro and outro of our demo
    - Also worked to ensure everybody could run the code by checking maven or build errors.


---
## Burak Altunay (Backend)

1. **Responsibilities:**
   - Designing and implementing the backend routing feature, including the Route data model, external API integration, and REST endpoint for accessibility-aware route options.
   - Conducting research on mapping and routing service providers to determine the best fit for accessibility-related requirements.
   - Evaluating third-party routing APIs (Google Maps, Mapbox, HERE, OpenRouteService) for accessibility data quality, cost, and scalability.
   - Implementing accessibility-aware route scoring logic by integrating community-reported obstacle and waypoint data into route computation.
   - Exposing and documenting RESTful endpoints for route options, ensuring correct persistence and error handling across the routing service layer.

2. **Main Contributions:**
   - Integrated OpenRouteService (ORS) to compute route geometry and turn-by-turn navigation, returning multiple route options (normal walking, wheelchair, community-waypoint-enhanced).
   - Exposed a REST endpoint accepting start/end coordinates and accessibility preferences, returning ranked route options.
   - Researched and compared mapping APIs (Google Maps, Mapbox, HERE, OpenStreetMap/ORS) for accessibility data quality, routing capabilities, cost, and scalability.
   - Contributed to use case documentation for Web Reporting and Guest User scenarios on the project Wiki.
   - Contributed to the sequence diagram documenting the Delete/Modify Report flow for system architecture documentation.

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [#93](https://github.com/bounswe/bounswe2026group1/issues/93): Created the `Route` entity and supporting data model representing navigable paths between two locations as the foundational routing data layer.
     - [#94](https://github.com/bounswe/bounswe2026group1/issues/94): Integrated OpenRouteService (ORS) to handle external path computation between geographic coordinates.
     - [#96](https://github.com/bounswe/bounswe2026group1/issues/96): Exposed a REST endpoint accepting start/end positions and accessibility preferences, returning multiple ranked route options.
   - **Non-Code-Related:**
     - [#56](https://github.com/bounswe/bounswe2026group1/issues/56): Conducted comparative analysis of major mapping/routing APIs (Google Maps, Mapbox, HERE, OSM) evaluating accessibility data depth, routing capabilities, cost, and scalability.
     - [#27](https://github.com/bounswe/bounswe2026group1/issues/27): Expanded use case repository by adding detailed scenarios for the Web Reporting feature and Guest User experience to the project Wiki.
     - [#34](https://github.com/bounswe/bounswe2026group1/issues/34): Created a sequence diagram visualizing the Delete/Modify Report scenario flow to document frontend-backend-database interactions.

4. **Pull Requests:**
   - [#115](https://github.com/bounswe/bounswe2026group1/pull/115): **[Backend] Add Route Entity And Data Layer** — Added `Route` entity with `travelMode` enum and `RouteRepository` to establish the foundational data layer for map routing. Includes a database table creation SQL script and a `DataJpaTest` to verify correct persistence.
     - `RouteRepositoryTest` — Verifies correct persistence of `Route` entities via Spring Data JPA. ([Test file](https://github.com/bounswe/bounswe2026group1/pull/115/files))
   - [#139](https://github.com/bounswe/bounswe2026group1/pull/139): **[Backend] Integrate OpenRouteService & Multimodal Accessibility Routing** — Backend calls ORS for route geometry, turn-by-turn steps, and wheelchair options. Returns multiple route options: normal walking, wheelchair (crowd-aware avoid polygons), and wheelchair with optional community waypoints when positive reports exist along the corridor. Conflict resolution: resolved merge conflicts in `SecurityConfig` (CORS/Swagger vs. local routing changes), removed redundant JWT ignore paths, and added `GlobalExceptionHandler` for `RoutingException` returning clean 400/503 error responses.
     - `AccessibilityFilterServiceTest` — Unit tests verifying accessibility scoring logic against mocked report data. ([Test file](https://github.com/bounswe/bounswe2026group1/pull/139/files))

5. **Additional Information**
   - Authored the mapping API comparative research that directly informed the team's decision to adopt OpenRouteService, enabling accessible wheelchair routing with avoid-polygon support — a critical architectural choice for the MVP demo.
   - Attended all weekly team meetings and took notes during sessions to ensure accurate records of decisions and action items.
   - Served as the timekeeper during the MVP demo.
   - Helped organize weekly meeting agendas and facilitated team discussions throughout the milestone.
   - Contributed to non-code project artifacts including use case scenarios, sequence diagrams, and Wiki documentation.

---
## Alaaddin Eren Namlı (Backend & DevOps)

1. **Responsibilities:**
    - Implementation of the user registration, authentication and authorization system
    - Setting up the CI/CD pipelines for both backend and frontend applications
    - Setting up the release workflow and creating the necessary configurations for it.
    - Dockerizing the backend application and creating docker-compose configurations for local development.
    - Communication with frontend, documenting and messaging the changes on the API
    - Reviewing the PR's and ensuring whole system works by testing manually.
    - Planing for the final milestone and creating the necessary tasks and timelines.
    - Reviewing the requirements and project plan and updating it according to the current progress and future plans.
2. **Main Contributions:**
    - Implemented the user registration, authentication and authorization system using JWT, ensuring secure access to the API endpoints and user data.
    - Set Up Continuous Integration and Continuous Deployment (CI/CD) pipelines using GitHub Actions, automating the testing and deployment processes for both backend and frontend applications.
    - Dockerized the backend application, creating a Dockerfile and configuring the necessary environment for seamless deployment on DigitalOcean.
    - Created docker-compose configurations to manage multi-container applications, including the backend API, database, and frontend application for local development environment.
    - Created README documentation for the application, detailing the setup and usage instructions.
    - Opened issues for Milestone 3 and Final Milestone
    - Tested the mobile app and frontend thoroughly on every iteration, ensuring it works
    - Among 123 PR's I authored 9 of them and reviewed 22 of them.
3. **Significant Issues (Top 3 per category):**
    - **Code-Related:**
        - [Issue #58](https://github.com/bounswe/bounswe2026group1/issues/58): Implementing the user registration, authentication and authorization system using JWT, ensuring secure access to the API endpoints and user data. This involved designing the registration and authentication flow, creating the registered user entity, and implementing the logic for token generation and validation.
        - [Issue #332](https://github.com/bounswe/bounswe2026group1/issues/332): Dockerizing the whole application and setting up the necessary configurations for local development and production deployment. This included creating Dockerfiles, configuring docker-compose for multi-container management, and ensuring that the application runs smoothly in both environments.
        - [Issue #97](https://github.com/bounswe/bounswe2026group1/issues/97): Setting up CI/CD pipelines using GitHub Actions to automate the testing and deployment processes for both backend and frontend applications. This involved creating workflow files, defining the necessary steps for building, testing, and deploying the applications, and ensuring that the pipelines run successfully on every push to the repository.
    - **Non-Code-Related:**
        - [Issue #33](https://github.com/bounswe/bounswe2026group1/issues/33): Created a sequence diagram to illustrate the report creation flow
        - [Issue #28](https://github.com/bounswe/bounswe2026group1/issues/28): Finalized the use case diagram for the MVP features, ensuring that all user interactions and system functionalities are accurately represented.
        - [Issue #16](https://github.com/bounswe/bounswe2026group1/issues/16): Created a scenario and a wiki page for the routing feature in mobile app, detailing the user journey from entering a destination to receiving an accessible route, and ensuring that the scenario covers all relevant edge cases and user interactions.

4. **Pull Requests:**
   - [PR #98](https://github.com/bounswe/bounswe2026group1/pull/98): [Backend] Implement Registration and JWT Authentication
       - Unit tests for the authentication service (registration, login, token validation) - [Test File](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/controller/AuthControllerTest.java)
       - Unit tests for the registered user service (user creation, retrieval) - [Test File](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/service/RegisteredUserServiceTest.java)
   - [PR #330](https://github.com/bounswe/bounswe2026group1/pull/330): [DevOps] Docker Setup for Local Development
       - Tested manually
   - [PR #254](https://github.com/bounswe/bounswe2026group1/pull/254): [DevOps] Add Workflow To Build And Release APK
       - A test release was deployed prior to the final MVP launch - [Test Release](https://github.com/bounswe/bounswe2026group1/releases/tag/test-milestone)
   - [PR #331](https://github.com/bounswe/bounswe2026group1/pull/331): [DevOps] Update Workflows For Automated APK Releases
       - A test release was deployed prior to the final MVP launch - [Test Release](https://github.com/bounswe/bounswe2026group1/releases/tag/test-milestone)
   - [PR #180](https://github.com/bounswe/bounswe2026group1/pull/180): [Backend] Deployment Setup and API Key Implementation
       - Updated the unit tests for the authentication service - [Test File](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/controller/AuthControllerTest.java)
   - [PR #177](https://github.com/bounswe/bounswe2026group1/pull/177): [Docs] Update .env.example
       - N/A
   - [PR #162](https://github.com/bounswe/bounswe2026group1/pull/162): [DevOps] Update Github Actions to Trigger Pushes on Main Branch
       - Verified that the GitHub Action workflow runs successfully without errors - [A successful run of the workflow](https://github.com/bounswe/bounswe2026group1/actions/runs/24097173509)
   - [PR #101](https://github.com/bounswe/bounswe2026group1/pull/101): [DevOps] Add Github Action For Pull Requests To Check Backend Build And Tests
       - Verified that the GitHub Action workflow runs successfully without errors - [A successful run of the workflow](https://github.com/bounswe/bounswe2026group1/actions/runs/24097173509)

5. **Additional Information**
   - I proposed the idea of performing a live report verification as a team during our presentation. Executing this collaboratively was a strategic decision to showcase the system's real-time capabilities and the immediate synchronization between the mobile app and the web dashboard, which significantly enhanced the credibility and impact of our demo.
   - I attended all the other teams' demos and took comprehensive notes, which I subsequently shared with my team. This observation process allowed us to refine our own demo by learning from best practices, avoid common pitfalls, and benchmark our project's progress and features against other teams in the cohort.
   - I have been taking an active role in facilitating internal team communication and managing the distribution of tasks. By ensuring a clear workflow and maintaining alignment between different sub-teams (Backend, Web, and Mobile), I helped the team stay focused and meet all milestone objectives efficiently.

--- 
## Mücahit Şimşek (Backend)

1. **Responsibilities:**
    - Designing and implementing the core backend database entities (Report, Media, Location) that serve as the foundation for the application.
    - Leading the research, architecture, and implementation of the media storage and upload services.
    - Developing the community consensus mechanism by building the Verify/Unverify logic for accessibility reports.
    - Maintaining clean, optimized Java/Spring Boot code for all assigned backend tasks.
    - Reviewing the PR's and ensuring system works as intended by testing manually.
2. **Main Contributions:**
    - Built the foundational Report, Media, and Location models, mapping them correctly to the PostgreSQL database and establishing the necessary foreign key relationships.
    - Successfully implemented the complete Media Upload Service, allowing users to attach real-world visual evidence to their accessibility reports.
    - Developed the backend verification engine, writing the logic that tallies user votes (agrees/disagrees) to determine if a report is verified, pending, or rejected by the community.
    - Participated almost all documentation process including MVP and planning phase.
    - Authored the team's official Pull Request template, standardizing the code review process and enforcing strict merging guidelines for all 8 developers.
   
3. **Significant Issues (Top 3 per category):**
    - **Code-Related:**
        - [Issue #59](https://github.com/bounswe/bounswe2026group1/issues/59): Implementation of the Fundamentals of Report Class and Media Uploading System. This was a critical foundational task that set up the architecture for how reports store data and accept multipart media attachments.
        - [Issue #77](https://github.com/bounswe/bounswe2026group1/issues/77): Create report entity. Handled the complex data modeling, constraints, and cascading relationships for the core Report object so the rest of the team could begin building features on top of it.
        - [Issue #80](https://github.com/bounswe/bounswe2026group1/issues/80): Authored the logic that dynamically calculates the voting thresholds required to automatically filter out invalid community reports.
    - **Non-Code-Related:**
        - Media Storage Technical Spike: Researched and evaluated different cloud storage providers (Firebase vs. AWS) for handling our media uploads, presenting the findings to the team to finalize our architecture before implementing Issue #59.
        - [Issue #39](https://github.com/bounswe/bounswe2026group1/issues/39): Verify/Unverify Report Scenario. Mapped out the step-by-step UML interactions between the user, frontend, and backend required to successfully engineer the community voting architecture
        - [Issue #52](https://github.com/bounswe/bounswe2026group1/issues/52): Pull Request Template for Repository. Created the standardized documentation template that the entire team used to track changes, ensure code quality, and prevent broken features from being merged.

4. **Pull Requests:**
    - [PR #156](https://github.com/bounswe/bounswe2026group1/pull/156): Merged the core backend functionality allowing the community to validate or reject accessibility reports based on dynamic voting thresholds.
    - [PR #109](https://github.com/bounswe/bounswe2026group1/pull/109): Integrated the file upload capabilities into the backend architecture, exposing the necessary endpoints for the mobile and web clients.
    - [PR #81](https://github.com/bounswe/bounswe2026group1/pull/81): Mapped the primary Java objects to the database, establishing the one-to-many relationships necessary for multiple media files per report.
5. **Additional Information**
    - Actively participated in all lab sessions and weekly meetings, consistently initiating discussions, presenting architectural reasoning, and contributing heavily to the sprint planning process.
    - Served as one of the primary contributor to the project's documentation, ensuring UML diagrams and requirements were kept strictly up-to-date.

## Mustafa Aytekin (Frontend)

1. **Responsibilities:**
    - Designing and implementing web frontend components for ReportPanel, CreateReportPanel, and Navbar
    - Connecting the frontend to the backend REST API
    - Reviewing and merging pull requests from teammates
    - Opening and tracking issues for bugs and missing features discovered through local testing
    - Taking notes during the MVP demo presentation

2. **Main Contributions:**
    - Built the `ReportPanel` component from scratch including report details, voting, comments section, delete own comments, and follow updates toggle
    - Connected `ReportPanel` and `Home` to the backend API (`GET /api/reports`, `POST /api/reports/{id}/verify`, `POST /api/reports/{id}/unverify`)
    - Implemented the comments section with real API integration (`GET /api/comments/report/{id}`, `POST /api/comments`, `DELETE /api/comments/{id}`)
    - Implemented dark/light mode using Tailwind CSS v4 CSS variable overrides, `ThemeContext`, localStorage persistence, and system preference detection on first load
    - Fixed `apiFetch` Content-Type header override bug that caused all POST requests to send `text/plain` instead of `application/json`
    - Fixed zoom controls overlapping the Community Pulse card on the map
    - Fixed Leaflet CSS not being imported, causing broken map tile rendering
    - Implemented mobile bottom sheet UX for both ReportPanel and CreateReportPanel

3. **Significant Issues (Top 3 per category):**
    - **Code-Related:**
        - [Issue #198](https://github.com/bounswe/bounswe2026group1/issues/198): Zoom controls were overlapping the Community Pulse card on the map. Identified through local testing and fixed by repositioning the controls from top-1/2 to top-1/3.
        - [Issue #203](https://github.com/bounswe/bounswe2026group1/issues/203): Comments section was entirely missing from ReportPanel. Implemented full comments fetch, post, and delete functionality connected to the live backend API.
        - [Issue #231](https://github.com/bounswe/bounswe2026group1/issues/231): Added delete button visible only on comments authored by the logged-in user, using loose equality for userId matching to handle type mismatches between JWT payload and API response.
    - **Non-Code-Related:**
        - [Issue #235](https://github.com/bounswe/bounswe2026group1/issues/235): Identified and reported `TransientPropertyValueException` on `POST /api/comments` — backend was not fetching the Report entity before saving. Documented the exact fix for the backend team.
        - [Issue #164](https://github.com/bounswe/bounswe2026group1/issues/164): Identified and reported map dragging stopping after clicking a report pin with clear reproduction steps.
        - [Issue #195](https://github.com/bounswe/bounswe2026group1/issues/195): Reported missing `ORS_API_KEY` in `backend/.env.example` causing silent 403 errors locally with no guidance for new developers setting up the project.

4. **Pull Requests:**
    - [PR #160](https://github.com/bounswe/bounswe2026group1/pull/160): [Web] Connect ReportPanel to backend API — Wired ReportPanel and Home to live backend, created reportService.js with getReports, agreeReport, disagreeReport, mapReport.
    - [PR #163](https://github.com/bounswe/bounswe2026group1/pull/163): [Web] Fix Map Not Rendering Due To Missing Leaflet CSS Import — Added missing `import 'leaflet/dist/leaflet.css'` to main.jsx.
    - [PR #199](https://github.com/bounswe/bounswe2026group1/pull/199): [Web] Fix Zoom Controls Overlapping Community Pulse Card — Moved zoom controls from top-1/2 to top-1/3.
    - [PR #230](https://github.com/bounswe/bounswe2026group1/pull/230): [Web] Add Comments Section to ReportPanel — Full comments fetch, post, delete. Fixed duplicate useEffect, resolved merge conflicts, fixed false login redirect caused by auth:expired firing on 403 responses.
    - [PR #241](https://github.com/bounswe/bounswe2026group1/pull/241): [Web] Fix apiFetch Overriding Content-Type Header on POST Requests — Fixed header spread order. Updated /agree//disagree to /verify//unverify endpoints per backend convention.
    - [PR #297](https://github.com/bounswe/bounswe2026group1/pull/297): [Web] Show Success Toast After Report Submission — Reusable Toast component with success/error variants and fade-out animation, wired into Home.jsx onCreated callback.
    - [PR #304](https://github.com/bounswe/bounswe2026group1/pull/304): [Web] Add Character Count Indicator To Report Description Field — Real-time counter, turns red at 900+, input capped at 1000 characters (Req 1.2.2.8).
    - [PR #308](https://github.com/bounswe/bounswe2026group1/pull/308): [Web] Wire Follow Updates Button With Toggle State in ReportPanel — Toggle between followed/unfollowed state with visual update, guest users redirected to login.
    - [PR #285](https://github.com/bounswe/bounswe2026group1/pull/285): [Web] Implement Dark/Light Mode With Theme Toggle — ThemeContext with localStorage persistence and system preference detection, CSS variable overrides in index.css, Navbar update, Home.jsx token-based class fixes. (Open)
    - [PR #348](https://github.com/bounswe/bounswe2026group1/pull/348): [Web] Optimize Logo and Optical Alignment — Visual polish and alignment improvements. (Open)
    - [PR #356](https://github.com/bounswe/bounswe2026group1/pull/356): [Web] Fix Zoom Controls Overlapping Community Pulse Card Regression — Regression fix after main branch updates. (Open)
    - [PR #359](https://github.com/bounswe/bounswe2026group1/pull/359): [Web] Implement Mobile Bottom Sheet for Report Creation Panel — Responsive bottom sheet UX for mobile users creating reports. (Open)
    - [PR #361](https://github.com/bounswe/bounswe2026group1/pull/361): [Web] Implement Mobile Bottom Sheet for Viewing Report Panel — Responsive bottom sheet UX for mobile users viewing report details. (Open)

5. **Additional Information:**
    - Served as the designated notetaker during the MVP demo presentation, documenting feedback and observations from stakeholders.
    - Actively reviewed 8+ PRs from teammates throughout the milestone including auth integration (#117), OAuth test cleanup (#134), npm security strategy (#138), Leaflet map integration (#159), GPS centering (#169), API key embed (#183), and routing PRs (#171, #197). All bugs reported were discovered through hands-on local testing by running the full stack and testing real user flows end to end rather than code review alone — identifying issues such as the Content-Type override, Leaflet CSS missing, zoom overlap, and the false logout on comment failure.



---------------------------------------------------
## Osman Talha Çolakerol (Mobile)

### 1. Responsibilities
Conducting team communicator duty. Designing and implementing mobile UI screens by translating high-fidelity design mockups into production-ready Flutter widgets. Setting up and maintaining the mobile development environment including Flutter SDK, Android SDK, and emulator configuration. Implementing authentication screens and user-facing flows with a focus on accessibility and design consistency. Building the profile screen with full API integration and guest user support. Contributing to project documentation including sequence diagrams and user scenarios.

### 2. Main Contributions
Configured the full Flutter development environment from scratch, including resolving Java version conflicts, Android SDK path issues, and AVD emulator setup, enabling the team to run and test the mobile app locally. Converted login and register screen designs from Stitch mockups into pixel-accurate Flutter widgets, implementing form validation, password visibility toggling, and navigation between screens. Implemented the profile screen with two distinct states — an authenticated view fetching user info and past reports from the backend, and a guest view guiding unauthenticated users toward sign-in. Implemented the guest user mode, defining access restrictions at the UI level in alignment with backend authorization rules, including login prompt dialogs for restricted actions. Adapted the API service layer to support web platform by replacing dart:io Platform checks with Flutter's kIsWeb, resolving a cross-platform compatibility issue. Reviewed Swagger API documentation to align mobile service calls with available backend endpoints.

### 3. Significant Issues (Top 3 per category)

**Code-Related:**
- [Issue #143]: Implemented guest user mode for mobile — defined restricted access flow at the UI level, built login prompt dialogs for gated actions such as agree/disagree and report submission, and implemented navigation back to the authentication flow.
- [Issue #141]: Designed and implemented the profile screen — built authenticated view with API-driven user info and past reports list, guest view with feature highlights and sign-in CTA, and bottom navigation integration consistent with the rest of the app.
- [Issue #92]: Implemented login and register screens in Flutter — pixel-accurate conversion from Stitch design mockups including form fields, password visibility toggle, social login buttons, bottom navigation bar, and screen-to-screen transitions.

**Non-Code-Related:**
- [Issue #30]: Contributed to the creation of individual sequence diagrams covering major user flows including authentication, report submission, and navigation scenarios.
- [Issue #26]: Refined the Mobile App Reporting user scenario to better reflect the actual app flow and edge cases.
- [Issue #25]: Refined the Mobile App Routing user scenario with updated interaction details and accessibility filter considerations.

### 4. Pull Requests
- [PR #92]: feat: add login/register screens — Implemented login and register screens with bottom navigation bar, color theme, form inputs, and screen transitions. Established the foundational navigation structure for the mobile auth flow.
- [PR #185]: [Mobile] Implement Profile Screen — Implemented profile screen with authenticated and guest views, API integration for user info and past reports, and bottom navigation. Resolved merge conflicts arising from concurrent mobile development.
- [PR #214]: [Mobile] Add Guest User Mode — Implemented guest user access flow with restricted UI states, login prompt dialogs for gated interactions, and seamless redirection to the login/register screens.

### 5. Additional Information
Resolved a critical cross-platform compatibility issue in the API service layer where dart:io Platform usage caused the Flutter web build to fail. Migrated the platform detection logic to use Flutter's kIsWeb flag, unblocking web-based development and testing for the entire mobile team. Actively coordinated with backend team members by reviewing Swagger documentation to identify available endpoints and align API service calls, reducing integration friction during development.

---------------------------------------------------------
## Mert Özüstün (Mobile)

### 1. Responsibilities
Designing high-fidelity prototypes and translating them into responsive Flutter widgets. Leading the end-to-end mobile development lifecycle using Flutter and Dart. Architecting screen flows and integrating RESTful API endpoints. Conducting internal integration testing to validate backend logic and identify data contract gaps. Acting as the primary liaison between mobile and backend teams to define and refine required endpoints.

### 2. Main Contributions
Developed the mobile application from scratch based on custom Figma designs, ensuring a seamless and accessible user experience. Integrated mobile screens with live backend endpoints, enabling real-time synchronization for maps, authentication, and reports. Identified missing backend endpoints (e.g., route filtering, comments by report ID), preventing development bottlenecks. Implemented Server-Sent Events (SSE) to provide real-time updates for reports and media without requiring manual refresh. Built core features including map visualization, route search, media upload, and report interaction mechanisms. Authored UML class diagrams and sequence diagrams to standardize system architecture and communication between teams.

### 3. Significant Issues (Top 3 per category)

**Code-Related:**
- [Issue #218]: Implemented route search and display functionality with complex state management for multiple polyline rendering.
- [Issue #219]: Developed a robust cross-platform media upload system with permission handling and multipart support.
- [Issue #253]: Integrated SSE updates with lifecycle-aware reconnection and real-time UI updates.

**Non-Code-Related:**
- [Issue #55]: Led UI/UX design process in Figma with focus on accessibility and usability.
- [Issue #215]: Managed transition to live API environment and resolved network/security issues.
- [Issue #32]: Created sequence diagrams for search and re-routing flows to align backend and mobile logic.

### 4. Pull Requests
- [PR #355]: Routing via Selected Pins — Tested route calculation and map updates through integration testing.
- [PR #341]: Added Loading Box for Username — Verified loading states and UI behavior using widget and manual tests.
- [PR #339]: Fixed Android Media Permission Problem — Tested permission handling and media access across Android devices.
- [PR #334]: Improved Invalid Requests on Login and Signup — Tested invalid input handling and API error responses.
- [PR #333]: Fixed iOS Bottom Overflow Error — Verified UI responsiveness across screen sizes.
- [PR #329]: Updated Bottom Navigation Bar — Tested navigation flow and state consistency.
- [PR #317]: Fixed Keyboard Auto-Opening Issue — Tested focus and keyboard behavior during navigation.
- [PR #315]: Fixed iOS Camera Access & Crash Issues — Validated camera usage and app stability on iOS.
- [PR #296]: Integrate SSE Updates — Tested real-time event streaming, reconnection, and UI updates.
- [PR #276]: Added RAMP Tag — Verified correct rendering and backend mapping.
- [PR #255]: Activate Agree/Disagree Button — Tested interaction logic and backend synchronization.
- [PR #247]: Media Uploading and Viewing — Tested file upload, rendering, and error handling.
- [PR #224]: Route Search & Display Options — Tested multi-route rendering and backend integration.
- [PR #217]: Date Mismatch Fix — Verified date consistency between frontend and backend.
- [PR #216]: Configure Live API URL — Conducted full integration testing with production endpoints.
- [PR #208]: Comments Section Implementation — Tested end-to-end comment functionality and data consistency.
- [PR #154]: Replace App Icon — Verified asset integration across platforms.
- [PR #129]: Add Visual Map — Tested map initialization and interaction.
- [PR #108]: Core Pages & API Connection — Implemented widget tests and integration testing for authentication flows.

### 5. Additional Information
Implemented Flutter widget tests to validate UI components and interactions. Performed extensive manual integration testing for mobile-backend communication. Improved team efficiency by actively identifying missing requirements and refining API contracts. Contributed to system stability and demo readiness through proactive debugging and cross-team communication.

--- 
### Yeldos Urashev (Frontend & DevOps)

**Responsibilities:**

- Web frontend development (React/Vite): authentication, map integration, real-time updates, report interactions
- DevOps & CI: GitHub Actions pipelines for Web and Mobile, deployment infrastructure, dependency security
- Issue planning: authoring and triaging issues for current and upcoming milestones (accessibility, i18n, user profiles, search, gamification)

**Main Contributions:**

- Bootstrapped the entire React + Vite frontend project from scratch, including routing, API service layer, and folder structure.
- Built the full authentication system (Login/Signup UI, AuthContext, authService, backend API integration, and unit tests).
- Integrated OpenStreetMap via Leaflet with a custom Navbar for the interactive map page.
- Implemented SSE-based real-time updates using a native EventSource wrapper with exponential backoff, TanStack Query cache sync, and a connection status indicator — enabling live report vote counts and state changes without page refresh.
- Set up GitHub Actions CI for both the Web (React/Vitest) and Mobile (Flutter) sub-projects.
- Responded to an active axios supply chain attack by pinning all npm dependency versions and setting min-release-age=7 in .npmrc.
- Fixed datasource initialization order bug causing relation "registered_users" does not exist on backend startup.
- Authored 38 issues covering upcoming feature milestones (accessibility, dark/light mode, language support, user profiles, search, gamification).

**Significant Issues (Top 3 per category):**

*Code-Related:*

- [#252 — \[Web\] Add SSE listener and TanStack Query cache sync for live updates](https://github.com/bounswe/bounswe2026group1/issues/252): Tracked the real-time update feature — implemented SSE client with reconnection logic, shared SSE context, TanStack Query hooks with polling fallback, and surgical cache sync for all 5 event types.
- [#88 — \[Web\] Login / Signup Page](https://github.com/bounswe/bounswe2026group1/issues/88): Full authentication UI — React + Vite project setup, Signup/Login pages, shared components (AuthFooter, AuthLeftPanel), unit tests with Vitest and Testing Library.
- [#97 — \[DevOps\] Set Up CI Workflow for Pull Requests](https://github.com/bounswe/bounswe2026group1/issues/97): Established GitHub Actions CI for Web (React build + test) and Mobile (Flutter build + test), giving the team automated quality gates on every PR.

*Non-Code-Related:*

- [#64 — Define Project Test Plan](https://github.com/bounswe/bounswe2026group1/issues/64): Authored the project-wide test plan document covering testing strategy, coverage targets, and tooling choices for frontend, mobile, and backend.
- [#41 — Establish Git Workflow and Conventions](https://github.com/bounswe/bounswe2026group1/issues/41): Defined the team's branching model, commit message conventions, PR review process, and merge policy — foundations the whole team built on.
- [#43 — Select Team Organizational Structure](https://github.com/bounswe/bounswe2026group1/issues/43): Drove the decision between Specialized Sub-Teams vs. Full-Stack structure; led to the sub-team model (Frontend, Backend, DevOps) that shaped all subsequent task assignments.

**Pull Requests:**

- [PR #99 — \[Frontend\] Implement Authentication Screens With Login, Signup And Tests](https://github.com/bounswe/bounswe2026group1/pull/99): Bootstrapped the React/Vite project and implemented full auth UI with form validation and shared components.
  - Unit tests for Login, Signup, and SocialAuthButtons using Vitest + Testing Library — [frontend/src/pages/Login.test.jsx, Signup.test.jsx, components/SocialAuthButtons.test.jsx]
- [PR #117 — \[Web\] Connect login and signup pages to backend API](https://github.com/bounswe/bounswe2026group1/pull/117): Wired auth forms to the backend API via authService, added AuthContext with JWT storage, protected route guards, and API error display.
  - Updated integration tests for Login/Signup with mocked API responses — [frontend/src/pages/Login.test.jsx, Signup.test.jsx]
- [PR #131 — \[DevOps\] Add Web CI Workflow for Pull Requests](https://github.com/bounswe/bounswe2026group1/pull/131): GitHub Actions pipeline running npm ci, npm run build, and npm test on every PR targeting main.
  - No test file; the workflow itself runs the full test suite as its verification.
- [PR #132 — \[DevOps\] Add Mobile CI Workflow for Pull Requests](https://github.com/bounswe/bounswe2026group1/pull/132): GitHub Actions pipeline running flutter pub get, flutter analyze, and flutter test + APK build for every PR.
  - No test file; the workflow invokes flutter test as its verification step.
- [PR #138 — \[DevOps\] Implement Proactive npm Dependency Protection Strategy](https://github.com/bounswe/bounswe2026group1/pull/138): Pinned all npm package versions (removed ^) and added min-release-age=7 to .npmrc in response to the active axios v1.14.1 supply chain attack.
  - No dedicated test; verified by confirming the project builds successfully with pinned versions.
- [PR #159 — \[Web\] Add Navbar and OpenStreetMap Integration](https://github.com/bounswe/bounswe2026group1/pull/159): Integrated Leaflet map with custom report markers and built the responsive top Navbar component.
  - Snapshot/render tests for Navbar — [frontend/src/components/Navbar.test.jsx]
- [PR #275 — \[Web\] Add SSE listener and TanStack Query cache sync for live updates](https://github.com/bounswe/bounswe2026group1/pull/275): Full real-time update system — SSE client with exponential backoff, SSE context, TanStack Query hooks with polling fallback, and cache sync hook mounted at app root.
  - [frontend/src/services/sseClient.test.js] — covers EventSource lifecycle, reconnect timing, jitter, and all 5 event types
  - [frontend/src/hooks/useSseSync.test.js] — covers cache invalidation logic for each event type
- [PR #340 — \[Web\] Fix disagree button and standardize Community Consensus component](https://github.com/bounswe/bounswe2026group1/pull/340): Fixed vote button out-of-sync state by lifting vote state to the parent Home component and standardized the CommunityConsensus UI across all report types.
  - Updated ReportPanel.test.jsx to cover fixed disagree button interaction.

**Additional Information:**

- On demo day, I took the notes of our customer's feedback and observations, documenting crucial points.