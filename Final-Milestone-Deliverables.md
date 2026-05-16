# Final Milestone Report - Mapcess

**Group Number:** 1

## 1. Meeting Notes

#### Weekly Meetings
* [Weekly Meeting 1 (17.02.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Weekly-Meeting-1)
* [Weekly Meeting 2 (26.02.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Weekly-Meeting-2)
* [Weekly Meeting 3 (08.03.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Weekly-Meeting-3)
* [Weekly Meeting 4 (12.03.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Weekly-Meeting-4)
* [Weekly Meeting 4 'Extra' (14.03.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Weekly-Meeting-4-(Extra)-Report)
* [Weekly Meeting 5 (22.03.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Weekly-Meeting-5)
* [Weekly Meeting 6 (28.03.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Weekly-Meeting-6)
* [Weekly Meeting 7 (03.04.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Weekly-Meeting-7)
* [Weekly Meeting 8 (14.04.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Weekly-Meeting-8)
* [Weekly Meeting 9 (22.04.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Weekly-Meeting-9)
* [Weekly Meeting 10 (08.05.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Weekly-Meeting-10)

#### Sub-Group Meetings
* [Frontend Meeting 1 (22.03.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Frontend-Meeting-1)
* [Backend Meeting 1 (22.03.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Backend-Meeting-Report-1)
* [Frontend Meeting 2 (28.03.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Frontend-Meeting-2)
* [Backend Meeting 2 (28.03.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Backend-Meeting-Report-2)
* [Frontend Meeting 3 (03.04.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Frontend-Meeting-3)
* [Backend Meeting 3 (03.04.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Backend-Meeting-3)
* [Backend Meeting 4 (22.04.2026)](https://github.com/bounswe/bounswe2026group1/wiki/Backend-Meeting-4)

---

## 2. Project Documentation

- **Final SRS:** [Requirements](https://github.com/bounswe/bounswe2026group1/wiki/Requirements)
- **Final Design:** [Use Case Diagram](https://github.com/bounswe/bounswe2026group1/wiki/Use-Case-Diagram-(Final)) [Class Diagram](https://github.com/bounswe/bounswe2026group1/wiki/Class-Diagram-(Final)) [Sequence Diagram](https://github.com/bounswe/bounswe2026group1/wiki/Sequence-Diagram-(Final-Milestone))
- **Deployed Web App:** www.mapcess.live
- **Mobile Release:** https://github.com/bounswe/bounswe2026group1/releases/tag/final-milestone

---

## 3. Project Review

### Executive Summary

1. **Project Status Summary:**

   Mapcess — an accessibility-focused mapping and crowdsourced reporting platform — has reached a stable, fully functional `1.0.0` release. The system spans three layers: a Spring Boot backend, a React (Vite) web client, and a Flutter mobile application, all containerized and deployed. Every major module defined in the SRS — reporting, community validation, accessible routing & navigation, gamification & leaderboard, report feed & user search, and the notification system — is implemented, tested, documented, and live. During this milestone the team delivered a large batch of new functionality (advanced report feed filtering, multi-media fix reports, personalized accessible routing, a live SSE-driven leaderboard, an onboarding tutorial, and W3C standards compliance) while keeping the previously delivered feature set stable.

2. **Deliverable Status:**

   All final-milestone deliverables are complete, submitted, and deployed. The code is merged into the `main` branch, tagged `final-milestone`, and published as the official `1.0.0` release. The backend and web application are containerized via Docker Compose and deployed to a live environment; the mobile application is built as a downloadable `.apk` attached to the GitHub release. Project documentation (final SRS, UML class/use-case/sequence diagrams), meeting notes, verbose test reports (XML + HTML) for all three layers, and the individual contribution reports are committed to the repository and wiki.

3. **Final Release Notes:**

   *Advanced Report Feed & Search* — Reports can be filtered by date range, vote thresholds, and status, and sorted by relevance; category and issue-pair filters work across both the feed and search with a live result count. The mobile app gains a dedicated advanced feed screen and a precise nearby filter.

   *User Search* — Users (including admins) can be discovered by username or display name; banned accounts are excluded from results.

   *Multiple Media Everywhere* — Reports, fix requests, and report updates can each carry multiple photos and videos (up to 5) on both web and mobile; the web client also adds full report editing.

   *Personalized Accessible Routing* — Routes adapt to user needs: automatic avoidance of stairs and slippery surfaces, ramp-assisted alternatives, accessible suggestions outside mapped zones, a blind & low-vision preset prioritizing handrails and safer surfaces, and hazard detection (e.g. low handrails) for mobility-limited users.

   *Gamification & Live Leaderboard* — Points and ranks update instantly via live SSE broadcasts, with a polished web visual design for ranks, medals, and progress.

   *Onboarding Tutorial* — A guided walkthrough with photo diagrams and issue-matched bullets introduces new users to meaningful reporting from the first session.

   *Community & Engagement* — A Community Pulse card surfaces the community resolution rate; authors, voters, and commenters are auto-subscribed to reports; persistent login keeps users signed in across sessions.

   *Standards Compliance* — GeoJSON report locations, W3C Web Annotations for comments, Schema.org JSON-LD on report pages, and a fully annotated OpenAPI specification.

   *Polish* — Multimedia carousel and lightbox, dark-mode refinements, location labels, smoother mobile keyboard handling, quieter background notifications, and full account anonymization.

4. **Process Improvements:**

   Building on lessons from earlier milestones, the team tightened its development process in three ways:

   - **Stricter PR review** — every pull request now requires review and approval before being merged, which caught defects earlier and kept the `main` branch consistently releasable.
   - **Better issue & sprint management** — issues were broken down more granularly, labeled by subgroup and type, and tracked across sprints, giving the team much clearer visibility into scope and progress.
   - **Higher development velocity** — the team worked at a faster and more sustained pace, which made it possible to implement and integrate a large number of new features within a single milestone.

   *Impact:* the main branch stayed deployable throughout the milestone, regressions were caught before reaching the demo, and a significantly broader feature scope was delivered without destabilizing previously completed work.

5. **Final Milestone Demo Reflections:**

   The Final Milestone Demo went smoothly overall and the team received positive feedback. Core flows — reporting, community validation, accessible routing, the report feed, and the leaderboard — all worked as expected on both the web and mobile clients. A few minor, cosmetic issues surfaced during the demo:

   - Profile pictures do not render next to comments.
   - Report-type pin/marker colors are inconsistent between the web and mobile clients.

   *Lessons learned:* small cross-platform visual inconsistencies are easy to miss when subgroups test their layers independently. A shared visual checklist and a combined web + mobile walkthrough before the demo would have caught these. None of the issues affected core functionality, but they reinforced the value of a final end-to-end review pass across both clients.

6. **What Could Have Been Done Differently:**

   - **Test earlier** — integration and end-to-end tests were added relatively late. Establishing a test suite and CI pipeline from the start would have caught regressions sooner and reduced pressure in the final week.
   - **More balanced task distribution** — work was not always evenly split, causing load to pile up toward the end of the milestone. A clearer, earlier breakdown of scope per member would have kept the pace steadier.
   - **More frequent group communication** — tighter, more regular communication across the backend, web, and mobile subgroups would have surfaced integration mismatches (such as the cross-platform color inconsistency) earlier.
   - **Better time budgeting** — because time ran short near the end, a few planned features could not be implemented. Reserving buffer time and front-loading the riskiest work would have allowed the team to deliver the full intended scope.

---

## 4. Progress Based on Teamwork

### 4.1 Team Contribution Summary

| Team Member | Contributions (Summary) | Major PRs/Issues |
|-------------|-------------------------|------------------|
| Burak Altunay | Exposed the reports feed as a paginated REST endpoint with PostGIS-based proximity sorting; made the spatial search radius dynamic; fixed obstacle-routing bypass for authenticated users with default preferences; implemented the interactive spatial Community Feed on web (geolocation, split-view, infinite scroll); raised web frontend test coverage to 91.04%; and contributed backend, web, and mobile test suites. | PRs: [#415](https://github.com/bounswe/bounswe2026group1/pull/415), [#496](https://github.com/bounswe/bounswe2026group1/pull/496), [#654](https://github.com/bounswe/bounswe2026group1/pull/654) — Issues: [#398](https://github.com/bounswe/bounswe2026group1/issues/398), [#429](https://github.com/bounswe/bounswe2026group1/issues/429), [#319](https://github.com/bounswe/bounswe2026group1/issues/319) |
| Mustafa Aytekin | Primary owner of the web client design system (M3 tokens, three-mode theme, and systemic dark-mode polish); delivered core full-stack features including account self-delete with backend anonymization, Nominatim reverse geocoding with graceful degradation, and MP4/MOV video uploads; built the advanced map filter sidebar, navbar user-search dropdown, and standardized destructive close buttons; implemented the voice-command accessibility mode and consolidated the entire EN/TR i18n stack. | PRs: [#285](https://github.com/bounswe/bounswe2026group1/pull/285), [#583](https://github.com/bounswe/bounswe2026group1/pull/583), [#623](https://github.com/bounswe/bounswe2026group1/pull/623), [#598](https://github.com/bounswe/bounswe2026group1/pull/598) — Issues: [#612](https://github.com/bounswe/bounswe2026group1/issues/612), [#594](https://github.com/bounswe/bounswe2026group1/issues/594), [#621](https://github.com/bounswe/bounswe2026group1/issues/621), [#624](https://github.com/bounswe/bounswe2026group1/issues/624) |
| Osman Talha Çolakerol| Redesigned the mobile profile screen with avatar, bio, and stats; added inline edit mode backed by the new profile and avatar endpoints; wired accessibility coverage across the profile surface; contributed to tutorial replay on mobile; raised mobile unit-test coverage; and finalized the individual sequence diagrams on the wiki. | PRs: [#453](https://github.com/bounswe/bounswe2026group1/pull/453), [#665](https://github.com/bounswe/bounswe2026group1/pull/665) — Issues: [#300](https://github.com/bounswe/bounswe2026group1/issues/300), [#367](https://github.com/bounswe/bounswe2026group1/issues/367), [#373](https://github.com/bounswe/bounswe2026group1/issues/373), [#667](https://github.com/bounswe/bounswe2026group1/issues/667)|
| Efe Feyzi Mantaroğlu | Drove the backend report-model overhaul and standards-compliance work — redesigned the report model into a multi-object/multi-issue, enum-based schema; implemented constraint-based accessible routing with accessibility profiles, the Fixed status with independent validation, ratio-based auto-rejection, and the in-app notification system; adopted GeoJSON (RFC 7946), W3C Web Annotations for comments, and Schema.org JSON-LD; and built the web Admin Dashboard and onboarding tutorial.| PRs: [#414](https://github.com/bounswe/bounswe2026group1/pull/414), [#423](https://github.com/bounswe/bounswe2026group1/pull/423), [#603](https://github.com/bounswe/bounswe2026group1/pull/603) — Issues: [#413](https://github.com/bounswe/bounswe2026group1/issues/413), [#365](https://github.com/bounswe/bounswe2026group1/issues/365), [#400](https://github.com/bounswe/bounswe2026group1/issues/400)|
| Alaaddin Eren Namlı | Implemented the gamification & leaderboard module across backend, web, and mobile (points ledger, badges, live SSE points broadcast); built custom routing profiles and the web routing-preferences profile section; extended the report feed with advanced filtering and sorting; improved user search; and significantly raised backend unit test coverage. | PRs: [#530](https://github.com/bounswe/bounswe2026group1/pull/530), [#593](https://github.com/bounswe/bounswe2026group1/pull/593), [#472](https://github.com/bounswe/bounswe2026group1/pull/472) — Issues: [#264](https://github.com/bounswe/bounswe2026group1/issues/264), [#591](https://github.com/bounswe/bounswe2026group1/issues/591), [#366](https://github.com/bounswe/bounswe2026group1/issues/366) |
| Mert Özüstün | Led the full mobile feature set for the final milestone: new report model and taxonomy, profile/user pages, notifications, dark mode, pin-based routing, multiple media upload, user search, accessibility preferences, advanced feed and map filters, fix requests with media, GeoJSON adoption, and missing measurements contribution flow (including a backend endpoint). Owned the complete mobile-side API integration lifecycle from model updates through to UX polish and last-minute bug fixes. | PRs: [#428](https://github.com/bounswe/bounswe2026group1/pull/428), [#572](https://github.com/bounswe/bounswe2026group1/pull/572), [#614](https://github.com/bounswe/bounswe2026group1/pull/614) — Issues: [#611](https://github.com/bounswe/bounswe2026group1/issues/611), [#571](https://github.com/bounswe/bounswe2026group1/issues/571),[#440](https://github.com/bounswe/bounswe2026group1/issues/440) |
| Mücahit Şimşek | - | - |
| Yeldos Urashev | - | - |
| [Name]      | [Summary]               | [Link [#1 (closed)]], [Link [#2 (closed)]] |

### 4.2 Status of Requirements

#### 1. Functional Requirements

##### 1.1 User Requirements

###### 1.1.1.1 Guest Users
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.1.1.1.1** | Guest users shall be able to search for specific destinations using the search bar. | ✅ Completed |
| **1.1.1.1.2** | Guest users shall be able to start turn-by-turn navigation to a selected destination. | 🟡 Partial |
| **1.1.1.1.3** | Guest users shall be able to select and apply physical capacity filters for routing (e.g., wheelchair accessible, no stairs). | 🟡 Partial |
| **1.1.1.1.4** | Guest users shall be able to view crowdsourced reports on the map. | ✅ Completed |
| **1.1.1.1.5** | Guest users shall be able to open detailed issue panels to view reports. | ✅ Completed |
| **1.1.1.1.6** | Guest users shall be able to play or view media (photos/videos) attached to the reports. | ✅ Completed |
| **1.1.1.1.7** | Guest users shall be able to filter reports by criteria such as status (verified/unverified) or date. | ✅ Completed |
| **1.1.1.1.8** | Guest users shall be able to view profile pages of registered users by interacting with submitted reports. | 🟡 Partial |
| **1.1.1.1.9** | Guest users shall be able to sign-up to create an account. | ✅ Completed |
| **1.1.1.1.10** | Guest users shall be able to view comments left by other users on crowdsourced reports. | ✅ Completed |

*Notes: 1.1.1.1.2 / 1.1.1.1.3 — route planning and accessibility filters are implemented on the backend and web, but turn-by-turn navigation with live GPS tracking is not yet available. 1.1.1.1.8 — profile viewing works on web; mobile deep-linking is partial.*


###### 1.1.1.2 Registered Users
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.1.1.2.1** | Registered users shall be able to submit new accessibility reports with photos, a manually selected or GPS-based location, an Indoor/Outdoor environment context, a hierarchical tag, optional numeric inputs, and text descriptions. | ✅ Completed |
| **1.1.1.2.2** | Registered users shall be able to verify and confirm the validity of a report submitted by other users. | ✅ Completed |
| **1.1.1.2.3** | Registered users shall be able to perform the same actions as guest users except sign-up. | ✅ Completed |
| **1.1.1.2.4** | Registered users shall be able to view a list of their previously created reports. | ✅ Completed |
| **1.1.1.2.5** | Registered users shall be able to edit details of any previously submitted report. | ✅ Completed |
| **1.1.1.2.6** | Registered users shall be able to remove their own previously submitted reports. | ✅ Completed |
| **1.1.1.2.7** | Registered users shall be able to replace or update media on their own reports. | ✅ Completed |
| **1.1.1.2.8** | Registered users shall be able to view their own profile. | ✅ Completed |
| **1.1.1.2.9** | Registered users shall be able to manually select or adjust report location on the map. | ✅ Completed |
| **1.1.1.2.10** | Registered users shall be able to assign hierarchical tags to reports. | ✅ Completed |
| **1.1.1.2.11** | Registered users shall be able to add comments on reports. | ✅ Completed |
| **1.1.1.2.12** | Registered users shall be able to permanently delete their account with data anonymization. | ✅ Completed |
| **1.1.1.2.13** | Registered users shall be able to view a scrollable list (Feed) of reports. | ✅ Completed |
| **1.1.1.2.14** | Registered users shall be able to search for other registered users. | ✅ Completed |

###### 1.1.1.3 Admin Users
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.1.1.3.1** | Admin users shall be able to change user status to banned or unbanned. | ✅ Completed |
| **1.1.1.3.2** | Admin users shall be able to delete any report. | ✅ Completed |
| **1.1.1.3.3** | Admin users shall be able to edit any report by hiding/removing verifications or comments. | ✅ Completed |
| **1.1.1.3.4** | Admin users shall access a dedicated, secure web-based dashboard (Admin Panel). | ✅ Completed |
| **1.1.1.3.5** | Admin users shall be able to view a tabular list of all registered users in the Admin Panel. | ✅ Completed |
| **1.1.1.3.6** | Admin users shall be able to review all submitted reports via a moderation feed. | ✅ Completed |
| **1.1.1.3.7** | Admin users shall be able to create new user accounts with REGISTERED USER or ADMIN roles. | ✅ Completed |
| **1.1.1.3.8** | Admin users shall be able to delete any registered user account with anonymization. | ✅ Completed |
| **1.1.1.3.9** | Admin users shall be able to promote or demote registered user roles. | ✅ Completed |

###### 1.1.2 Sign up & Login
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.1.2.1** | Users shall provide real names, e-mail, and passwords to sign up. | ✅ Completed |
| **1.1.2.2** | E-mail addresses shall be unique. | ✅ Completed |
| **1.1.2.3** | User passwords shall meet strength requirements (8+ chars, case mix, special char). | ✅ Completed |
| **1.1.2.4** | E-mail addresses shall be confirmed via verification link. | ⚪ Not Started |
| **1.1.2.5** | Restricted access to registered features until e-mail verification. | ⚪ Not Started |
| **1.1.2.6** | Users shall be able to request a password reset via e-mail. | ⚪ Not Started |
| **1.1.2.7** | System shall send a single-use password reset link. | ⚪ Not Started |

*Notes: 1.1.2.4–1.1.2.7 — e-mail verification and password reset flows require an SMTP integration that has not been configured.*

###### 1.1.3 Profile Preferences
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.1.3.1** | Users shall be able to set and save accessibility routing filters/profiles. | ✅ Completed |
| **1.1.3.2** | Users shall be able to grant or revoke app permissions. | ✅ Completed |
| **1.1.3.3** | Registered users shall be able to enable or disable push/email notifications. | 🟡 Partial |
| **1.1.3.4** | Registered users shall be able to opt-out of the public Leaderboard. | 🟡 Partial |
| **1.1.3.5** | Users shall be able to change interface language (English/Turkish). | ⚪ Not Started |
| **1.1.3.6** | Users shall be able to toggle visual theme (Light/Dark/System). | ✅ Completed |
| **1.1.3.7** | Users shall be able to activate a "High Contrast" visual mode. | ⚪ Not Started |
| **1.1.3.8** | Users should be able to activate a "Voice Command" accessibility mode. | ⚪ Not Started |

*Notes: 1.1.3.3 / 1.1.3.4 — leaderboard opt-out is implemented on backend; frontend toggle exists on web but not mobile. 1.1.3.5 / 1.1.3.7 / 1.1.3.8 — no i18n framework, high-contrast mode, or voice command infrastructure exists.*

###### 1.1.4 Session Management
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.1.4.1** | System shall present login interface for restricted actions initiated by guests. | ✅ Completed |
| **1.1.4.2** | System shall execute paused actions immediately after authentication. | ⚪ Not Started |
| **1.1.4.3** | System shall display authenticated user's profile info in the header. | ✅ Completed |
| **1.1.4.4** | Authenticated users shall be able to securely log out. | ✅ Completed |

*Notes: 1.1.4.2 — the login prompt is shown but the paused action is not automatically re-executed after authentication.*

##### 1.2 System Requirements

###### 1.2.1 Map Interface
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.2.1.1** | System shall load interactive map centered on current GPS location. | ✅ Completed |
| **1.2.1.2** | System shall display pending, unverified reports using specific indicators. | ✅ Completed |
| **1.2.1.3** | System shall dynamically update map when a report is verified (e.g., pin color change). | ✅ Completed |

###### 1.2.2 Reporting Module
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.2.2.1** | System shall suggest current GPS location for report pin, allowing manual adjust. | 🟡 Partial |
| **1.2.2.2** | System shall allow maximum of 5 media files per report. | ✅ Completed |
| **1.2.2.3** | System shall provide text field (1000 char max) for report descriptions. | ✅ Completed |
| **1.2.2.4** | System shall store comprehensive report data into central database. | ✅ Completed |
| **1.2.2.5** | System shall display action confirmation popup upon successful submission. | ✅ Completed |
| **1.2.2.6** | System shall provide hierarchical, predefined accessibility issue categories. | ✅ Completed |
| **1.2.2.7** | System shall store tags and environment context alongside report data. | ✅ Completed |
| **1.2.2.8** | System shall display real-time character count and prevent overflow input. | ✅ Completed |
| **1.2.2.9** | System shall dynamically display contextual numeric input fields. | ✅ Completed |

*Notes: 1.2.2.1 — GPS auto-suggestion works on web; mobile implementation uses manual pin placement only.*

###### 1.2.3 Validation Module
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.2.3.1** | System shall display detailed issue panel when a report is clicked. | ✅ Completed |
| **1.2.3.2** | System shall provide integrated media player for report media. | ✅ Completed |
| **1.2.3.3** | System shall update database and log events upon verification. | ✅ Completed |
| **1.2.3.4** | System shall track agreement and disagreement counts for each report. | ✅ Completed |
| **1.2.3.5** | System shall define Pending, Verified, Fixed, and Rejected statuses. | ✅ Completed |
| **1.2.3.6** | System shall assign Pending status to new reports until thresholds met. | ✅ Completed |
| **1.2.3.7** | System shall auto-transition to Verified (5+ votes, 60% agree). | ✅ Completed |
| **1.2.3.8** | System shall auto-transition from Verified to Unverified if ratio drops. | ✅ Completed |
| **1.2.3.9** | System shall auto-transition to Rejected (5+ votes, 60% disagree). | 🟡 Partial |
| **1.2.3.10** | System shall prevent users from voting on their own reports. | ⚪ Not Started |
| **1.2.3.11** | System shall allow users to modify or withdraw validation votes. | ✅ Completed |
| **1.2.3.12** | System shall allow "Fixed" requests with mandatory media upload. | ✅ Completed |
| **1.2.3.13** | Fixed requests shall collect validation votes independently. | ✅ Completed |
| **1.2.3.14** | System shall transition to Fixed status upon threshold meeting. | ✅ Completed |

*Notes: 1.2.3.9 — rejection logic is implemented in the backend but rejected reports are not yet hidden from the public map. 1.2.3.10 — self-vote prevention is not enforced.*

###### 1.2.4 Routing & Navigation Engine
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.2.4.1** | Geolocate destinations and cross-reference against Accessibility Profiles. | ✅ Completed |
| **1.2.4.2** | Utilize geospatial routing and crowdsourced data for path calculation. | ✅ Completed |
| **1.2.4.3** | Calculate and display total distance and ETA for generated routes. | ✅ Completed |
| **1.2.4.4** | Display color-coded paths on map preview indicating accessibility level. | ✅ Completed |
| **1.2.4.5** | Offer multiple route options for review. | ✅ Completed |
| **1.2.4.6** | Provide turn-by-turn navigation with audio cues. | ⚪ Not Started |
| **1.2.4.7** | Provide high-contrast visual cues during navigation. | ⚪ Not Started |
| **1.2.4.8** | Track user's live location via GPS during active navigation. | ⚪ Not Started |
| **1.2.4.9** | Display "Trip Complete" summary upon destination arrival. | ⚪ Not Started |
| **1.2.4.10** | Routing algorithm shall prioritize verified data for user safety. | ✅ Completed |
| **1.2.4.11** | Auto-recalculate route if user deviates more than 15 meters. | ⚪ Not Started |
| **1.2.4.12** | Provide audible/visual notification for route recalculation. | ⚪ Not Started |
| **1.2.4.13** | Display warning prompt if only unverified routes are available. | ⚪ Not Started |

*Notes: 1.2.4.6–1.2.4.9, 1.2.4.11–1.2.4.13 — all require live GPS tracking and turn-by-turn navigation, which depend on significant mobile client development not yet started.*

###### 1.2.5 Notification System
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.2.5.1** | Send in-app notification upon status change to Verified or Rejected. | ✅ Completed |
| **1.2.5.2** | Send in-app notification upon new comment on author's report. | ✅ Completed |
| **1.2.5.3** | Log notifications in a dedicated "Notification Center". | ✅ Completed |
| **1.2.5.4** | Send automated e-mail notification for account bans. | ⚪ Not Started |
| **1.2.5.5** | Mark in-app notifications as "read" upon interaction. | ✅ Completed |
| **1.2.5.6** | Notify author and voters immediately when report details are edited. | ✅ Completed |

*Notes: 1.2.5.4 — requires SMTP integration for outbound e-mail delivery, which has not been configured.*

###### 1.2.6 Gamification & Leaderboard Module
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.2.6.1** | Award 10 points for a successful report submission. | ✅ Completed |
| **1.2.6.2** | Award 5 points for casting a validation vote. | ✅ Completed |
| **1.2.6.3** | Award 20 point bonus when report becomes Verified. | ✅ Completed |
| **1.2.6.4** | Deduct 15 points if report becomes Rejected. | ✅ Completed |
| **1.2.6.5** | Award 15 point bonus for votes aligning with final status. | ✅ Completed |
| **1.2.6.6** | Deduct 5 points for votes opposing final status. | ✅ Completed |
| **1.2.6.7** | Total points shall not drop below 0. | ✅ Completed |
| **1.2.6.8** | Display descending Leaderboard interface based on points. | ✅ Completed |
| **1.2.6.9** | Leaderboard shall display top 100 users. | ✅ Completed |
| **1.2.6.10** | Display authenticated user's rank/points prominently on Leaderboard. | ✅ Completed |
| **1.2.6.11** | Display points/rank on public profile page (with opt-out). | ✅ Completed |
| **1.2.6.12** | Auto-award "Trusted Reporter" badge at 10 verified reports. | ✅ Completed |
| **1.2.6.13** | Auto-award "Expert Mapper" badge at 50 verified reports. | ✅ Completed |
| **1.2.6.14** | Dynamically award "Top 10" badge to current top-ranked users. | ✅ Completed |
| **1.2.6.15** | Auto-revoke "Top 10" badge if rank drops below 10. | ✅ Completed |
| **1.2.6.16** | Display permanent milestone badges on public profile. | ✅ Completed |
| **1.2.6.17** | Display highest-tier badge icon next to username in issue panels. | ✅ Completed |
| **1.2.6.18** | Send in-app notification when a new badge is awarded. | ✅ Completed |
| **1.2.6.19** | Deduct 5 points if a validation vote is withdrawn. | ✅ Completed |
| **1.2.6.20** | Prevent duplicate validation points for vote modification. | ✅ Completed |

###### 1.2.7 Report Feed & User Search Module
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.2.7.1** | Provide dedicated "Feed" interface for registered users. | 🟡 Partial |
| **1.2.7.2** | Allow users to sort Feed by Recent, Distance, and Voted. | 🟡 Partial |
| **1.2.7.3** | Display media, snippet, distance, and votes on Feed item cards. | ✅ Completed |
| **1.2.7.4** | Provide dedicated User Search interface with text input. | ✅ Completed |
| **1.2.7.5** | Return matching user profiles within 2 seconds. | ✅ Completed |
| **1.2.7.6** | Navigate to public profile page upon clicking search result. | ✅ Completed |

*Notes: 1.2.7.1 — the Feed page is currently accessible to guest users (should be restricted to registered users). 1.2.7.2 — sort-by-distance UI control is not exposed in the frontend.*

###### 1.2.8 Accessibility Features
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.2.8.1** | Execute core actions using voice recognition in Voice Command mode. | ⚪ Not Started |
| **1.2.8.2** | Provide audible feedback for voice command recognition. | ⚪ Not Started |

###### 1.2.9 Report Lifecycle & Retention Policy
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **1.2.9.1** | Automatically delete Fixed reports after 7 days. | ✅ Completed |
| **1.2.9.2** | Automatically delete Rejected reports after 7 days. | ⚪ Not Started |
| **1.2.9.3** | Persist Pending and Verified reports indefinitely. | ✅ Completed |

*Notes: 1.2.9.2 — the `ReportLifecycleScheduler` only handles FIXED reports; no equivalent scheduled cleanup exists for REJECTED reports.*

#### 2. Non-functional Requirements

###### 2.1 Availability & Offline Capabilities
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **2.1.1** | Cache map data up to 5 km radius and store active route locally. | ⚪ Not Started |
| **2.1.2** | Disable submissions and show "No Internet" UI when latency high/disconnected. | ⚪ Not Started |

###### 2.2 Performance
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **2.2.1** | Reflect status updates across active sessions within 30 seconds. | ✅ Completed |
| **2.2.2** | Load map and GPS location within 5 seconds on standard 4G. | ✅ Completed |
| **2.2.3** | Routing engine returns sub-50km routes within 2 seconds. | ✅ Completed |
| **2.2.4** | Deliver in-app notifications within 5 seconds of event. | ✅ Completed |
| **2.2.5** | Deliver routing push notifications (safety alerts) within 2 seconds. | ⚪ Not Started |
| **2.2.6** | Update user total point score in database within 2 seconds. | ✅ Completed |
| **2.2.7** | Update global Leaderboard rankings every 5 minutes. | ✅ Completed |

*Notes: 2.2.5 — requires active navigation sessions and push notification infrastructure, neither of which is implemented.*

###### 2.3 Privacy & Security
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **2.3.1** | Display native permission dialog for GPS access. | ✅ Completed |
| **2.3.2** | Display native permission dialog for file/gallery access. | ✅ Completed |
| **2.3.3** | Encrypt passwords (BCrypt) and data (TLS 1.3) in transit. | 🟡 Partial |

*Notes: 2.3.3 — passwords are hashed with BCrypt; TLS 1.3 is enforced at the infrastructure/reverse-proxy level, not in application code.*

###### 2.4 Reliability
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **2.4.1** | Maintain 99.9% operational uptime rolling 30-day period. | 🟡 Partial |

*Notes: 2.4.1 — uptime target relies on DigitalOcean Droplet availability; no application-level health checks or auto-recovery mechanism is implemented.*

###### 2.5 Portability & Compatibility
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **2.5.1** | Web application functional on major modern browsers. | ✅ Completed |
| **2.5.2** | Mobile application functional on iOS 15.0+ and Android 10.0+. | ✅ Completed |

###### 2.6 Capacity & Scalability
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **2.6.1** | Strictly reject media file uploads exceeding 15.0 MB. | ✅ Completed |
| **2.6.2** | Display specific UI error message for size limit rejection. | ✅ Completed |
| **2.6.3** | Support response times < 2s for 10,000 concurrent users. | 🟡 Partial |

###### 2.7 Localization & Internationalization
| Requirement ID | Description | Status |
|----------------|-------------|--------|
| **2.7.1** | Dynamically switch UI language without application restart. | 🟡 Partial |

*Notes: 2.7.1 — no i18n framework (react-i18next or Flutter intl) has been integrated; all UI strings are hardcoded in English.*

### 4.3 API Endpoints

**API Documentation**

- [https://api.mapcess.live/swagger-ui/index.html](https://api.mapcess.live/swagger-ui/index.html)

**Sample Usage Scenarios**

**Scenario 1: Plan an Accessible Route for a Wheelchair User**
* **Endpoint:** `POST /api/routes`
* **Scenario Description:** A wheelchair user requests a route that cross-references verified crowdsourced obstacle reports against their accessibility profile to calculate multiple safe paths.
* **The Request:**
```bash
curl -X 'POST' \
  'https://api.mapcess.live/api/routes' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "start": {
    "type": "Point",
    "coordinates": [
      29.04746532440186,
      41.08788273100824
    ]
  },
  "end": {
    "type": "Point",
    "coordinates": [
      29.048012495040897,
      41.08578093006705
    ]
  },
  "mode": "WALKING"
}'
```
* **The Response:**
```json
[
  {
    "routeLabel": "Fastest Route",
    "distanceMeters": 242.9,
    "durationSeconds": 174.9,
    "mode": "WALKING",
    "geometry": "i~wyF}ihpDZGx@GhACrB[p@Q^I`A]?B",
    "geoJsonGeometry": {
      "type": "LineString",
      "coordinates": [
        [
          29.04751,
          41.08789
        ],
        [
          29.04755,
          41.08775
        ],
        [
          29.04759,
          41.08746
        ],
        [
          29.04761,
          41.08709
        ],
        [
          29.04775,
          41.08651
        ],
        [
          29.04784,
          41.08626
        ],
        [
          29.04789,
          41.0861
        ],
        [
          29.04804,
          41.08577
        ],
        [
          29.04802,
          41.08577
        ]
      ]
    },
    "steps": [
      {
        "instruction": "Head south on 5. Sokak",
        "maneuverType": ""
      },
      {
        "instruction": "Turn right onto Hisarüstü Nispetiye Caddesi",
        "maneuverType": ""
      },
      {
        "instruction": "Arrive at Hisarüstü Nispetiye Caddesi, on the right",
        "maneuverType": ""
      }
    ],
    "hasObstacles": true,
    "nodeCoordinates": null,
    "preferred": false
  },
  {
    "routeLabel": "Accessible Route",
    "distanceMeters": 391.6,
    "durationSeconds": 281.9,
    "mode": "WALKING",
    "geometry": "i~wyF}ihpDG@qAK?YPi@r@{@`CeAzATf@HVP`@n@JDND\\T`A]?B",
    "geoJsonGeometry": {
      "type": "LineString",
      "coordinates": [
        [
          29.04751,
          41.08789
        ],
        [
          29.0475,
          41.08793
        ],
        [
          29.04756,
          41.08834
        ],
        [
          29.04769,
          41.08834
        ],
        [
          29.0479,
          41.08825
        ],
        [
          29.0482,
          41.08799
        ],
        [
          29.04855,
          41.08734
        ],
        [
          29.04844,
          41.08688
        ],
        [
          29.04839,
          41.08668
        ],
        [
          29.0483,
          41.08656
        ],
        [
          29.04806,
          41.08639
        ],
        [
          29.04803,
          41.08633
        ],
        [
          29.048,
          41.08625
        ],
        [
          29.04789,
          41.0861
        ],
        [
          29.04804,
          41.08577
        ],
        [
          29.04802,
          41.08577
        ]
      ]
    },
    "steps": [
      {
        "instruction": "Head north on 5. Sokak",
        "maneuverType": ""
      },
      {
        "instruction": "Turn right onto Gül Sokağı",
        "maneuverType": ""
      },
      {
        "instruction": "Turn slight right onto 4. Sokağı",
        "maneuverType": ""
      },
      {
        "instruction": "Turn left onto 5. Sokak",
        "maneuverType": ""
      },
      {
        "instruction": "Turn right onto Hisarüstü Nispetiye Caddesi",
        "maneuverType": ""
      },
      {
        "instruction": "Arrive at Hisarüstü Nispetiye Caddesi, on the right",
        "maneuverType": ""
      }
    ],
    "hasObstacles": false,
    "nodeCoordinates": null,
    "preferred": false
  },
  {
    "routeLabel": "Wheelchair Route",
    "distanceMeters": 391.6,
    "durationSeconds": 282.7,
    "mode": "WHEELCHAIR",
    "geometry": "i~wyF}ihpDG@qAK?YPi@r@{@`CeAzATf@HVP`@n@JDND\\T`A]?B",
    "geoJsonGeometry": {
      "type": "LineString",
      "coordinates": [
        [
          29.04751,
          41.08789
        ],
        [
          29.0475,
          41.08793
        ],
        [
          29.04756,
          41.08834
        ],
        [
          29.04769,
          41.08834
        ],
        [
          29.0479,
          41.08825
        ],
        [
          29.0482,
          41.08799
        ],
        [
          29.04855,
          41.08734
        ],
        [
          29.04844,
          41.08688
        ],
        [
          29.04839,
          41.08668
        ],
        [
          29.0483,
          41.08656
        ],
        [
          29.04806,
          41.08639
        ],
        [
          29.04803,
          41.08633
        ],
        [
          29.048,
          41.08625
        ],
        [
          29.04789,
          41.0861
        ],
        [
          29.04804,
          41.08577
        ],
        [
          29.04802,
          41.08577
        ]
      ]
    },
    "steps": [
      {
        "instruction": "Head north on 5. Sokak",
        "maneuverType": ""
      },
      {
        "instruction": "Turn right onto Gül Sokağı",
        "maneuverType": ""
      },
      {
        "instruction": "Turn slight right onto 4. Sokağı",
        "maneuverType": ""
      },
      {
        "instruction": "Turn left onto 5. Sokak",
        "maneuverType": ""
      },
      {
        "instruction": "Turn right onto Hisarüstü Nispetiye Caddesi",
        "maneuverType": ""
      },
      {
        "instruction": "Arrive at Hisarüstü Nispetiye Caddesi, on the right",
        "maneuverType": ""
      }
    ],
    "hasObstacles": false,
    "nodeCoordinates": null,
    "preferred": false
  }
]
```


**Scenario 2: Verify a Report (Triggering Gamification & Status Transition)**
* **Endpoint:** `POST /api/reports/{id}/verify`
* **Scenario Description:** A registered user casts an "agree" vote on a pending report. The system awards 5 gamification points, updates vote tallies, and — if this vote meets the 5-vote / 60%-agree threshold — automatically transitions the report to VERIFIED status, awarding a 20-point bonus to the author and 15-point bonuses to aligned voters.
* **The Request:**
```bash
curl -X 'POST' \
  'https://api.mapcess.live/api/reports/13/verify' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzUxMiJ9...<truncated>' \
  -d ''
```
* **The Response:**
```json
{
  "reportId": 13,
  "userId": 2,
  "geometry": {
    "type": "Point",
    "coordinates": [
      29.035341739654545,
      41.08836158269339
    ]
  },
  "latitude": 41.08836158269339,
  "longitude": 29.035341739654545,
  "description": "There is no ramp!",
  "reportType": "OBSTACLE",
  "environment": "OUTDOOR",
  "status": "VERIFIED",
  "agrees": 5,
  "disagrees": 0,
  "publishDate": "2026-05-16T16:32:52.444607Z",
  "fixedAt": null,
  "mediaIds": [],
  "mediaUrls": [],
  "userVote": "AGREE",
  "activeFixRequest": null,
  "objects": [
    {
      "id": 43,
      "objectType": "RAMP",
      "issues": [
        "MISSING"
      ],
      "measurements": "{}",
      "warnings": []
    }
  ],
  "entryGeometry": null,
  "exitGeometry": null,
  "entryLatitude": null,
  "entryLongitude": null,
  "exitLatitude": null,
  "exitLongitude": null,
  "lastEditedByUserId": null,
  "authorTopBadge": "TOP_10",
  "locationLabel": "Cengiz Topel Caddesi, Etiler Mahallesi"
}
```

**Scenario 3: Submit a Fix Request with Evidence Photos**
* **Endpoint:** `POST /api/reports/{reportId}/fix-requests`
* **Scenario Description:** A registered user reports that a previously verified obstacle has been fixed by uploading photographic evidence. This creates a new fix request that other users can vote on. Once it reaches 5 agree votes at 60% ratio, the parent report automatically transitions to FIXED status.
* **The Request:**
```bash
curl -X 'POST' \
  'https://api.mapcess.live/api/reports/13/fix-requests?files=string&description=It%20is%20fixed.' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzUxMiJ9...<truncated>' \
  -H 'Content-Type: multipart/form-data' \
  -F 'files=@"Ekran görüntüsü 2026-05-16 191012.png";type=image/png' \
  -F 'description=string'
```
* **The Response:**
```json
{
  "id": 1,
  "reportId": 13,
  "submittedByUserId": 2,
  "submittedByName": "Alice Example",
  "description": "string,It is fixed.",
  "state": "OPEN",
  "agrees": 0,
  "disagrees": 0,
  "createdAt": "2026-05-16T16:42:02.789630500Z",
  "resolvedAt": null,
  "mediaUrls": [
    "https://bounswe2026-group1.s3.amazonaws.com/d7290801-be94-46ce-b632-d4909a70c11e_Ekran görüntüsü 2026-05-16 191012.png"
  ],
  "userVote": null
}
```

**Scenario 4: Contribute Measurements to a Report Object**
* **Endpoint:** `PATCH /api/reports/{id}/objects/{objectId}/measurements`
* **Scenario Description:** A registered user contributes the missing exact width and slope measurements of a ramp for an existing accessibility report. Any signed-in user can fill in measurement gaps — not only the report's author — enabling collaborative crowdsourced data enrichment.
* **The Request:**
```bash
curl -X 'PATCH' \
  'https://api.mapcess.live/api/reports/13/objects/44/measurements' \
  -H 'accept: */*' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzUxMiJ9...<truncated>' \
  -H 'Content-Type: application/json' \
  -d '{
  "values": {
    "width_cm": 120,
    "slope_percent": 9
  }
}'
```
* **The Response:**
```json
{
  "reportId": 13,
  "userId": 2,
  "geometry": {
    "type": "Point",
    "coordinates": [
      29.035341739654545,
      41.08836158269339
    ]
  },
  "latitude": 41.08836158269339,
  "longitude": 29.035341739654545,
  "description": "There is no ramp!",
  "reportType": "OBSTACLE",
  "environment": "OUTDOOR",
  "status": "VERIFIED",
  "agrees": 5,
  "disagrees": 0,
  "publishDate": "2026-05-16T16:32:52.444607Z",
  "fixedAt": null,
  "mediaIds": [],
  "mediaUrls": [],
  "userVote": null,
  "activeFixRequest": {
    "id": 1,
    "reportId": 13,
    "submittedByUserId": 2,
    "submittedByName": "Alice Example",
    "description": "string,It is fixed.",
    "state": "OPEN",
    "agrees": 0,
    "disagrees": 0,
    "createdAt": "2026-05-16T16:42:02.789631Z",
    "resolvedAt": null,
    "mediaUrls": [
      "https://bounswe2026-group1.s3.amazonaws.com/d7290801-be94-46ce-b632-d4909a70c11e_Ekran görüntüsü 2026-05-16 191012.png"
    ],
    "userVote": null
  },
  "objects": [
    {
      "id": 44,
      "objectType": "RAMP",
      "issues": [
        "TOO_STEEP"
      ],
      "measurements": "{\"width_cm\":120,\"slope_percent\":9}",
      "warnings": []
    }
  ],
  "entryGeometry": null,
  "exitGeometry": null,
  "entryLatitude": null,
  "entryLongitude": null,
  "exitLatitude": null,
  "exitLongitude": null,
  "lastEditedByUserId": 3,
  "authorTopBadge": "TOP_10",
  "locationLabel": "Cengiz Topel Caddesi, Etiler Mahallesi"
}
```


### 4.4 User Interface / User Experience

#### Artifacts

- **Link to Frontend Code (Web):** https://github.com/bounswe/bounswe2026group1/tree/main/frontend/src
- **Link to Frontend Code (Mobile):** https://github.com/bounswe/bounswe2026group1/tree/main/mobile/lib

#### Screenshots

**Web:**

- [Community Feed Page](https://github.com/user-attachments/assets/f843ccad-72fa-47f2-895765c8207fb81a) — New page with an interactive spatial feed: geolocation-based report
  discovery, a persistent map view with a fixed center pin for custom location selection, a compact 2-column
  report grid, and a split Map+Details view when a report is selected. [Advanced Filters](https://github.com/userattachments/assets/4045595f-3b67-4329-b869-7a2dea8be348) (sort order, date range,
  min agree/disagree counts, object-issue pair scoping, proximity radius) and a map-based location picker were
  added on top. ([`frontend/src/pages/Feed.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/pages/Feed.jsx))

- [Create Report Panel](https://github.com/user-attachments/assets/4d725f14-95b3-4f35-bf59-e96fc32c8c29) — New panel for submitting accessibility reports: object type and issue selection, measurement inputs with a contextual "How to measure" tutorial modal, media upload, and map-based location pinning. ([`frontend/src/components/CreateReportPanel.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/components/CreateReportPanel.jsx))

- [Other User's Profile Page](https://github.com/user-attachments/assets/87972290-9701-4584-95aa-ac0c5702f3f3) — New page showing another user's public profile: their bio,
  badges, contribution stats, and submitted reports. ([`frontend/src/pages/UserProfilePage.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/pages/UserProfilePage.jsx))

- [Community Pulse Card](https://github.com/user-attachments/assets/2fa8cb26-e81f-439a-9661-4a47e033e025) — Redesigned home screen widget showing a live resolution rate derived
  from nearby reports, with a minimise toggle to reduce clutter. ([`frontend/src/pages/Home.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/pages/Home.jsx))

- [Contribute Measurements Panel](https://github.com/user-attachments/assets/51b06f8a-f5c8-4151-adb9-aef25f628d87) — New panel allowing users to submit missing accessibility
  measurements for report objects directly from the report detail view.
  ([`frontend/src/components/ContributeMeasurementsPanel.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/components/ContributeMeasurementsPanel.jsx))

- [Leaderboard Page](https://github.com/user-attachments/assets/506b68f2-5226-472b-b86b-a56082d8283a) — New page displaying the top contributors ranked by points, with the
  current user's rank shown at the bottom. ([`frontend/src/pages/Leaderboard.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/pages/Leaderboard.jsx))

- [Real-Time Notifications](https://github.com/user-attachments/assets/d4c6f74a-b607-431a-b638-655b7dbb572d) — New notification dropdown powered by SSE, showing live updates for
  follows, votes, comments, and report status changes. ([`frontend/src/components/NotificationDropdown.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/components/NotificationDropdown.jsx))

- [Routing Preferences (Profile Page)](https://github.com/user-attachments/assets/7898c256-bc8d-4f2f-863b-c4a7d4fab43b) — New section on the profile page for managing
  accessibility routing presets: create, edit, and delete custom presets with granular obstacle and constraint
  settings, and a danger zone for account deletion. ([`frontend/src/components/RoutingPreferencesSection.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/components/RoutingPreferencesSection.jsx),
  [`frontend/src/pages/ProfilePage.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/pages/ProfilePage.jsx))

- [Onboarding Tutorial](https://github.com/user-attachments/assets/f505e3e4-f2f6-4953-a30d-dbdb2f6f981b) — New six-slide first-visit tutorial guiding new users through the app's
  core features, shown automatically on first login. ([`frontend/src/components/OnboardingTutorial.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/components/OnboardingTutorial.jsx))

- [Admin Dashboard](https://github.com/user-attachments/assets/20a778ca-5bcd-4946-8e7c-1e4e4631ef4f) — Role-gated admin
  panel with a live stats overview (total/active/banned users, pending/verified reports, total comments) and
  quick-link navigation to four management sections: [Users](https://github.com/user-attachments/assets/ccabc120-9fbf-429d-88ea-68a12dc81256) (ban/unban, role promotion, delete, paginated table),
  [Reports](https://github.com/user-attachments/assets/a568986f-f644-4878-9d58-f15e2d6a72f6) (status change, multi-filter by type/environment/date, delete), [Comments](https://github.com/user-attachments/assets/363bd775-4bf4-4960-bdb7-33155c0c8a04), and [Validations](https://github.com/user-attachments/assets/4bf71d2e-bf49-44c6-b684-2048fd7b6747).
  ([`frontend/src/pages/admin/AdminDashboardPage.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/pages/admin/AdminDashboardPage.jsx), [`frontend/src/pages/admin/AdminUsersPage.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/pages/admin/AdminUsersPage.jsx),
  [`frontend/src/pages/admin/AdminReportsPage.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/pages/admin/AdminReportsPage.jsx))

**Mobile:**

- [Community Feed Screen](https://github.com/user-attachments/assets/f1309d14-3dbc-4aa6-9d62-96294f3b56c7) — New screen (formerly the stub Reports tab) with a paginated,
  location-aware report feed. Includes [advanced filters](https://github.com/user-attachments/assets/82652256-461e-481d-b0d1-22c11e75534c): sort order, date range, vote thresholds, object-issue
  pair scoping, and proximity radius. ([`mobile/lib/screens/reports_screen.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/lib/screens/reports_screen.dart))

- [Make Report Screen](https://github.com/user-attachments/assets/e7e41625-db25-4977-b80c-f1169967a993) — New screen for submitting accessibility reports with object and issue
  selection, measurement inputs, multiple media uploads, and map-based location pinning.
  ([`mobile/lib/screens/make_report_screen.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/lib/screens/make_report_screen.dart))

- [Other User's Profile Screen](https://github.com/user-attachments/assets/26b57e86-0173-4671-b823-8b7642d2da7a) — New screen displaying another user's public profile with their
  bio, badges, contribution stats, and submitted reports. ([`mobile/lib/screens/user_profile_screen.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/lib/screens/user_profile_screen.dart))

- [Edit Report Screen](https://github.com/user-attachments/assets/0eb1703c-eb1c-4f9f-b00e-957e191c74dd) — Full report editing with multiple media uploads (images/video) and a
  zoomed map for precise location adjustment. ([`mobile/lib/screens/edit_report_screen.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/lib/screens/edit_report_screen.dart))

- [Leaderboard Screen](https://github.com/user-attachments/assets/4b66a662-99ce-48e5-a379-d56b0e15409f) — New screen showing top users by contribution points, with author rank
  badges visible on report detail cards. ([`mobile/lib/screens/leaderboard_screen.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/lib/screens/leaderboard_screen.dart))

- [Onboarding Tutorial](https://github.com/user-attachments/assets/430ad4c4-6af7-4335-a705-54955a311d75) — New first-visit tutorial screen guiding new users through the app's
  core features. ([`mobile/lib/screens/onboarding_tutorial_screen.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/lib/screens/onboarding_tutorial_screen.dart))

- [Preferences](https://github.com/user-attachments/assets/ba2a13b2-8e17-4f58-b974-a1140d79c4c2) — Routing preferences section. ([`mobile/lib/screens/profile_screen.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/lib/screens/profile_screen.dart))

- [Find People (User Search Screen)](https://github.com/user-attachments/assets/c4c91d72-4225-4de7-b4f1-d9c518e43fdf) — New screen for searching other users by username, viewing their profiles, and following them. ([`mobile/lib/screens/user_search_screen.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/lib/screens/user_search_screen.dart))

- [Map Filters (Home Screen)](https://github.com/user-attachments/assets/9e889226-8eac-435e-a92a-f721265b27a1) — Extended map filter panel on the home screen with nested category and issue toggles, allowing users to show only relevant accessibility report types on the map. ([`mobile/lib/screens/home_screen.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/lib/screens/home_screen.dart))

---

### 4.5 Utilized Standards

#### Compliance Summary

- **GeoJSON (RFC 7946)** — IETF standard for geospatial coordinate encoding, adopted across backend, web, and mobile.
- **Schema.org + JSON-LD 1.1** — W3C Recommendation (July 2020) for semantic structured data, embedded in backend annotation responses and React report pages.
- **OpenAPI 3.0** — OpenAPI Initiative specification for REST API documentation, enforced via springdoc-openapi throughout the Spring Boot backend.
- **W3C Web Annotation Data Model** — W3C Recommendation (February 2017) for structured comment semantics, implemented in the backend comment endpoints.
- **W3C WCAG 2.1** — W3C Recommendation (June 2018) for UI accessibility, addressed through the onboarding tutorial system on both web and mobile.

---

#### Deep Dive

---

**Standard: GeoJSON (RFC 7946)**

- **Evidence:**
  - Issue [#599](https://github.com/bounswe/bounswe2026group1/issues/599), PR [#603](https://github.com/bounswe/bounswe2026group1/pull/603) — Backend adoption
  - Issue [#600](https://github.com/bounswe/bounswe2026group1/issues/600), PR [#604](https://github.com/bounswe/bounswe2026group1/pull/604) — Web adoption
  - Issue [#601](https://github.com/bounswe/bounswe2026group1/issues/601), PR [#605](https://github.com/bounswe/bounswe2026group1/pull/605) — Mobile adoption
  - Earlier groundwork: PR [#246](https://github.com/bounswe/bounswe2026group1/pull/246) — ORS routing client GeoJSON integration

- **Code coverage:**
  - [`backend/src/main/java/com/bounswe2026group1/backend/dto/geo/GeoJsonPoint.java`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/main/java/com/bounswe2026group1/backend/dto/geo/GeoJsonPoint.java) — RFC 7946 §3.1.2 `Point` geometry; enforces `[longitude, latitude]` coordinate order and WGS84 range validation.
  - [`backend/src/main/java/com/bounswe2026group1/backend/dto/geo/GeoJsonLineString.java`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/main/java/com/bounswe2026group1/backend/dto/geo/GeoJsonLineString.java) — RFC 7946 §3.1.4 `LineString` geometry used in route responses, replacing the previous custom polyline encoding.
  - Both DTOs are consumed in `ReportResponse`, `RouteResponse`, `CreateReportRequest`, and `UpdateReportRequest`.
  - [`mobile/lib/utils/geojson.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/lib/utils/geojson.dart) + [`mobile/test/utils/geojson_test.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/test/utils/geojson_test.dart) — Flutter parser and tests for GeoJSON geometries from the API.

- **Reasoning:** The platform's core entities (`Report`, `Route`) carry geographic coordinates. Before this change, coordinates were stored as flat numeric fields that were incompatible with GIS tooling and required hand-written encode/decode logic on both clients. OpenRouteService already speaks GeoJSON natively; adopting RFC 7946 end-to-end eliminated the custom re-encoding, made all geometry fields directly consumable by mapping libraries (Leaflet, flutter_map), and ensures interoperability with any standards-compliant GIS client.

---

**Standard: Schema.org + JSON-LD 1.1 (W3C Recommendation, July 2020)**

- **Evidence:**
  - PR [#538](https://github.com/bounswe/bounswe2026group1/pull/538) — "[Web] Embed Schema.org JSON-LD on Report Pages" (merged May 11, 2026)
  - PR [#540](https://github.com/bounswe/bounswe2026group1/pull/540) — "[Backend] Serve Comments as W3C Web Annotations" (includes `Creator` typed as `schema:Person`)

- **Code coverage:**
  - [`frontend/src/utils/schemaOrg.js`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/utils/schemaOrg.js) — builds a `schema:Place` JSON-LD object for each report, mapping `ObjectType`/`IssueType` enums to `schema:accessibilityHazard` and `schema:accessibilityFeature` properties, with `schema:GeoCoordinates` for location.
  - [`frontend/src/components/ReportPanel.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/components/ReportPanel.jsx) — embeds the serialised JSON-LD as `<script type="application/ld+json" data-testid="report-jsonld">` in the rendered report panel.
  - [`frontend/src/utils/schemaOrg.test.js`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/utils/schemaOrg.test.js) — unit tests verify `@context: https://schema.org`, `@type: Place`, correct geo fields, and full taxonomy coverage.
  - [`backend/src/main/java/com/bounswe2026group1/backend/dto/CommentAnnotationResponse.java`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/main/java/com/bounswe2026group1/backend/dto/CommentAnnotationResponse.java) — `Creator` sub-record uses `"type": "Person"` per schema.org convention inside the `application/ld+json` annotation responses.

- **Reasoning:** Reports describe real-world accessibility conditions at physical places. Without semantic annotation, API responses are opaque JSON requiring consumers to learn application-specific field names. Embedding JSON-LD makes each report page machine-readable by search engines and assistive technologies without any app-specific knowledge. Using `schema:accessibilityHazard` and `schema:accessibilityFeature` directly expresses the domain meaning of the data in a vocabulary understood by the broader web ecosystem.

---

**Standard: OpenAPI 3.0 (OpenAPI Initiative)**

- **Evidence:**
  - PR [#124](https://github.com/bounswe/bounswe2026group1/pull/124) — Initial Swagger/OpenAPI setup
  - Issue [#432](https://github.com/bounswe/bounswe2026group1/issues/432), PR [#438](https://github.com/bounswe/bounswe2026group1/pull/438) — Comprehensive annotation pass
  - Issue [#535](https://github.com/bounswe/bounswe2026group1/issues/535), PR [#539](https://github.com/bounswe/bounswe2026group1/pull/539) — Remaining routing controllers annotated
  - PR [#193](https://github.com/bounswe/bounswe2026group1/pull/193), PR [#209](https://github.com/bounswe/bounswe2026group1/pull/209) — HTTPS and reverse-proxy fixes for Swagger UI

- **Code coverage:**
  - [`backend/pom.xml`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/pom.xml) — declares `springdoc-openapi-starter-webmvc-ui` v3.0.2.
  - [`backend/src/main/java/com/bounswe2026group1/backend/config/OpenApiConfig.java`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/main/java/com/bounswe2026group1/backend/config/OpenApiConfig.java) — global API metadata, server URLs, and security scheme definitions.
  - 60+ backend Java files carry `@Operation`, `@ApiResponse`, and `@Schema` annotations across all controllers and DTOs.
  - [`backend/src/test/java/com/bounswe2026group1/backend/config/OpenApiSpecIntegrationTest.java`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/config/OpenApiSpecIntegrationTest.java) — integration test that boots the full application context and asserts the generated `/api-docs` document: OpenAPI version starts with `3.`, correct `info.title`/`info.version`, server URLs present (`https://api.mapcess.live`, `http://localhost:8080`), `bearerAuth` security scheme exists, no `mapcessKey` scheme leaks, no global `security` block, no `/error` path.
  - Live Swagger UI available at `https://api.mapcess.live/swagger-ui/index.html`.

- **Reasoning:** OpenAPI 3.0 documentation enables the mobile team to generate typed API clients from a single source of truth rather than transcribing endpoint signatures by hand. The integration test ensures the spec stays well-formed across every build, catching regressions such as leaked security schemes or missing server declarations before they reach production.

---

**Standard: W3C Web Annotation Data Model (W3C Recommendation, February 2017)**

- **Evidence:**
  - Issue [#537](https://github.com/bounswe/bounswe2026group1/issues/537), PR [#540](https://github.com/bounswe/bounswe2026group1/pull/540) — "[Backend] Serve Comments as W3C Web Annotations"

- **Code coverage:**
  - [`backend/src/main/java/com/bounswe2026group1/backend/dto/CommentAnnotationResponse.java`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/main/java/com/bounswe2026group1/backend/dto/CommentAnnotationResponse.java) — Java `record` implementing the full Annotation structure:
    - `"@context": "http://www.w3.org/ns/anno.jsonld"`
    - `id` → IRI of the comment (`/api/comments/{id}`)
    - `type` → `"Annotation"`
    - `creator` → `Creator(id, type="Person", name)` — identity derived from JWT, never from the request body
    - `body` → `Body(type="TextualBody", value, format="text/plain")`
    - `target` → IRI of the parent report (`/api/reports/{reportId}`)
  - [`backend/src/main/java/com/bounswe2026group1/backend/controller/CommentController.java`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/main/java/com/bounswe2026group1/backend/controller/CommentController.java) — two dedicated endpoints with `produces = "application/ld+json"`:
    - `GET /api/comments/{id}/annotation`
    - `GET /api/comments/report/{reportId}/annotations`
  - [`backend/src/test/java/com/bounswe2026group1/backend/controller/CommentControllerTest.java`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/controller/CommentControllerTest.java) — tests covering annotation response shape.

- **Reasoning:** Comments are semantically annotations on reports — a `body` (what is said) linked to a `target` (which report it concerns). The previous `CommentController` exposed internal entity references and accepted user identity in the request body, creating both a design gap and a security concern. Adopting the W3C model gives each comment a globally dereferenceable IRI, makes the relationship between comment and report explicit in a machine-readable form, and moves user identity resolution into JWT validation where it belongs.

---

**Standard: W3C WCAG 2.1 Level AA (W3C Recommendation, June 2018)**

- **Evidence:**
  - Issue [#592](https://github.com/bounswe/bounswe2026group1/issues/592), PR [#597](https://github.com/bounswe/bounswe2026group1/pull/597) — "[Web] Rebuild Onboarding Tutorial With Accessibility Standard Diagrams"
  - Issue [#606](https://github.com/bounswe/bounswe2026group1/issues/606), PR [#607](https://github.com/bounswe/bounswe2026group1/pull/607) — "[Mobile] Add First-Visit Onboarding Tutorial With Accessibility Standard Diagrams"
  - Issue [#372](https://github.com/bounswe/bounswe2026group1/issues/372) — "[Web/Backend/Mobile] Interactive Tutorial & Accessibility Education System"

- **Code coverage:**
  - [`frontend/src/components/ReportPanel.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/components/ReportPanel.jsx) — Ten-slide onboarding tutorial modal (widened to 960px, image-left/text-right layout) with diagrams sourced from Özlem Belir's *Mimari Erişilebilirlik Kılavuzu*. Each slide maps WCAG-relevant physical barriers (ramps, doors, elevators, tactile surfaces) to the platform's `IssueType` enum values.
  - [`frontend/src/components/ReportPanel.test.jsx`](https://github.com/bounswe/bounswe2026group1/blob/main/frontend/src/components/ReportPanel.test.jsx) — web test suite (457/457 passed) covering slide rendering, navigation, skip/next CTAs, and attribution citation.
  - [`mobile/lib/screens/onboarding_tutorial_screen.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/lib/screens/onboarding_tutorial_screen.dart) — Flutter first-visit tutorial using `SharedPreferences` flag (`mapcess_onboarding_v1`); `Semantics` widgets applied for screen reader support.
  - [`mobile/lib/screens/profile_screen.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/lib/screens/profile_screen.dart) — additional `Semantics` widget coverage on the profile screen.
  - [`mobile/test/widgets/onboarding_tutorial_screen_test.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/test/widgets/onboarding_tutorial_screen_test.dart) — widget tests (62/62 passed).

- **Reasoning:** An accessibility-focused platform must itself be accessible. WCAG 2.1 AA is the internationally recognised baseline for web and mobile UIs. The onboarding tutorial both educates users on physical accessibility standards (making crowdsourced data more consistent and correctly classified) and demonstrates the platform's own commitment to accessibility by surfacing real architectural standards diagrams with proper attribution.

### 4.6 Testing & Quality Assurance

**Test Execution Reports**

- **Backend API:**  [index.html](https://github.com/user-attachments/files/27856792/backend-test-report.html) |
[junit.xml](https://github.com/user-attachments/files/27856793/backend-test-results.xml)

- **Web App:** [index.html](https://github.com/user-attachments/files/27855220/test-report.html) | [junit.xml](https://github.com/user-attachments/files/27855248/junit.xml)
- **Mobile App:** [index.html](https://github.com/user-attachments/files/27855432/test-report.html) |  [junit.xml](https://github.com/user-attachments/files/27855435/junit.xml)


## New Test Evidence

Compared to the MVP milestone (D6–D7), the test suite has grown substantially across all three components. The backend went from ~40 test files to **75**, the frontend from 9 to **28** test files, and the mobile app from 16 tests to **39 test files** spanning screens, widgets, models, and services.

### Integration Tests

Backend integration tests boot the real Spring application context and exercise the full persistence stack, including a Dockerized PostGIS database via Testcontainers.

| Test Class | What It Covers |
|-----------|----------------|
| [`ObstacleServiceConstraintIntegrationTest`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/service/ObstacleServiceConstraintIntegrationTest.java) | Spatial obstacle/hazard filtering against a real PostGIS container — proves the constraint→hazard mapping flows through the full persistence layer |
| [`RoutingPreferencesIntegrationTest`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/controller/RoutingPreferencesIntegrationTest.java) | Full-stack CRUD for routing preferences: persists a real user, round-trips preferences through the API, and asserts DB state |
| [`RoutingPreferencesRouteIntegrationTest`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/controller/RoutingPreferencesRouteIntegrationTest.java) | Verifies that saved routing preferences are correctly applied when a route is subsequently requested |
| [`CustomRoutingProfileIntegrationTest`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/controller/CustomRoutingProfileIntegrationTest.java) | CRUD lifecycle for per-user custom routing profiles via the real Spring container |
| [`AdminSecurityIntegrationTest`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/controller/AdminSecurityIntegrationTest.java) | Verifies Spring Security enforcement: unauthenticated requests return 401, non-admin users receive 403 on all admin endpoints |
| [`RouteServiceLiveOrsIntegrationTest`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/service/RouteServiceLiveOrsIntegrationTest.java) | Live smoke test against the OpenRouteService API (conditionally skipped in CI when the API key is absent) |

All PostGIS integration tests extend [`AbstractPostgisIntegrationTest`](https://github.com/bounswe/bounswe2026group1/blob/main/backend/src/test/java/com/bounswe2026group1/backend/support/AbstractPostgisIntegrationTest.java), which starts a singleton `postgis/postgis` Testcontainer and registers datasource properties dynamically, so the tests run against a real `GEOMETRY(Point,4326)` column rather than an H2 stub.

### End-to-End (E2E) Tests

Mobile E2E-style widget tests render full screens against a mocked HTTP client and assert complete user flows end-to-end within the Flutter widget tree.

| Test File | What It Covers |
|-----------|----------------|
| [`reports_screen_test.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/test/widgets/reports_screen_test.dart) | Loads the reports feed from a mocked API, asserts cards are displayed, and verifies that scrolling to the bottom triggers a second paginated fetch |
| [`home_screen_test.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/test/screens/home_screen_test.dart) | Mocks the SSE stream and API layer; verifies the map screen renders, report overlays are placed, and SSE-pushed report updates are reflected in the UI |
| [`leaderboard_screen_test.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/test/screens/leaderboard_screen_test.dart) | Loads the leaderboard, switches between global and weekly scopes, and confirms that caller-rank and top-entries are rendered correctly |
| [`report_detail_screen_test.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/test/screens/report_detail_screen_test.dart) | Opens a report detail, submits an agree/disagree vote, and asserts the vote count and button state update in place |
| [`make_report_screen_test.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/test/screens/make_report_screen_test.dart) | Walks through the report creation form: picks a location, selects object type and issues, submits, and verifies the success state |
| [`create_fix_request_screen_test.dart`](https://github.com/bounswe/bounswe2026group1/blob/main/mobile/test/screens/create_fix_request_screen_test.dart) | Submits a fix request against a mocked API and verifies navigation to the success screen |

### UI/UX Tests

Tests that validate rendering, accessibility props, and interactive behaviour of individual UI components.

**Mobile — Screen-level widget tests** ([`mobile/test/screens/`](https://github.com/bounswe/bounswe2026group1/tree/main/mobile/test/screens))

| Test File | Component |
|-----------|-----------|
| `login_screen_test.dart` | Login form rendering, field validation, sign-in tap |
| `register_screen_test.dart` | Registration form fields and submission |
| `profile_screen_test.dart` | Profile page layout, avatar display |
| `user_profile_screen_test.dart` | Public user profile view |
| `user_search_screen_test.dart` | Search input, results list, admin inclusion |
| `edit_report_screen_test.dart` | Report edit form pre-fill and update submission |
| `location_picker_screen_test.dart` | Map-based location picker interaction |
| `report_location_picker_screen_test.dart` | Location picker embedded in report creation flow |
| `avatar_crop_screen_test.dart` | Avatar cropping UI rendering |

**Mobile — Widget-level tests** ([`mobile/test/widgets/`](https://github.com/bounswe/bounswe2026group1/tree/main/mobile/test/widgets))

| Test File | Component |
|-----------|-----------|
| `report_card_test.dart` | Report card renders headline, body, and propagates tap events |
| `badge_chip_test.dart` | Badge chip renders icon and label correctly |
| `objects_section_test.dart` | Object type and issue list section |
| `onboarding_tutorial_screen_test.dart` | Onboarding slide rendering and navigation |
| `routing_preferences_screen_test.dart` | Routing preferences form fields and save flow |
| `report_success_screen_test.dart` | Success screen after report submission |

**Frontend — Hook and service tests** ([`frontend/src/hooks/`](https://github.com/bounswe/bounswe2026group1/tree/main/frontend/src/hooks), [`frontend/src/services/`](https://github.com/bounswe/bounswe2026group1/tree/main/frontend/src/services))

New hooks added since MVP and covered by dedicated test files:

| Test File | Hook / Feature |
|-----------|----------------|
| `useAdmin.test.jsx` | Admin user/report/comment management queries |
| `useGamification.test.jsx` | Points, badges, and leaderboard data fetching |
| `useLeaderboard.test.jsx` | Leaderboard query + scope toggling |
| `useNotifications.test.jsx` | Notification list fetching and mark-as-read mutation |
| `useNotificationSseSync.test.jsx` | SSE-driven notification cache invalidation |
| `useRoutingPreferences.test.jsx` | Routing preferences read/write mutations |
| `useUserSearch.test.jsx` | Debounced user search query hook |
| `useUserProfile.test.jsx` | Public user profile data fetching |
| `useUserReports.test.jsx` | Per-user report list pagination |
| `useSseSync.hooks.test.jsx` | SSE connection lifecycle and reconnect logic |
| `useSseSync.points.test.jsx` | Point-event SSE push updating the gamification cache |
| `notificationSseClient.test.js` | Notification SSE client connection and event parsing |
| `routingPreferencesService.test.js` | Routing preferences API calls and response mapping |

---

## Impact Analysis

### Coverage

| Component | Unit Tests | Integration Tests | Total Test Files | Key Areas Added Since MVP |
|-----------|-----------|-------------------|-----------------|--------------------------|
| **Backend** | 67 files (controllers, services, models, DTOs, utils) | 8 files (full Spring context + real PostGIS via Testcontainers) | **75** | Gamification, leaderboard, fix requests, notifications, admin panel, SSE, routing preferences & profiles, obstacle spatial filtering |
| **Web App** | 28 files (hooks + services + app) | — (service calls mocked via `vi.fn()`) | **28** | Admin hooks, gamification, notifications, notification SSE, routing preferences, user search, user profile, per-user reports |
| **Mobile** | 39 files (screens, widgets, models, services, utils) | — (HTTP layer mocked via `mocktail`) | **39** | 14 screen tests, 7 widget tests, 6 model tests, fix requests, leaderboard, routing preferences, badge display |

All three suites pass with zero test failures in the release candidate build.

### Bug Detection

The following defects were caught by automated tests before reaching production during the final milestone period:

1. **ORS `avoid_features` wiring mismatch** — `OrsRoutingClientTest` and `RoutingPreferencesRouteIntegrationTest` caught a discrepancy between the constraint catalog and the values actually sent to ORS. The fix unified constraint constants across the service layer (commit `bb529bc`, issue surfaced via `fix: resolve routing constraint catalog consistency and update tests`).

2. **REQUIRE\_RAMPS not triggering Accessible Route** — `RoutingPreferencesRouteIntegrationTest` revealed that users with `REQUIRE_RAMPS` in their preferences were not receiving the ramp-assisted accessible routing path, only those with `AVOID_STAIRS`. The routing service was updated to treat both constraints equivalently (commit `9341a99`).

3. **Blind preset missing `HANDRAIL_TOO_LOW` hazard** — Updating the blind-preset integration test expectations exposed that the `HANDRAIL_TOO_LOW` issue type on stairways was not mapped to a routing hazard for mobility-limited profiles. The `ObstacleService` constraint map was extended accordingly (commit `68a9ff9`).

4. **Report subscription cascade-delete failure** — `ReportSubscriptionServiceTest` caught that deleting a report left orphaned subscription rows, causing foreign-key violations on subsequent operations. A cascade delete was added to the `report_subscriptions` table (commit `a5829d7`).

5. **SSE point-event cache invalidation not firing** — `useSseSync.points.test.jsx` verified that gamification cache entries were not being invalidated when a point-event arrived over SSE, meaning the leaderboard and points display stayed stale. The SSE sync hook was updated to invalidate the correct query keys on `POINTS_UPDATE` events.

### Readiness

The test suite demonstrates release readiness across all three application tiers:

- **Backend**: The combination of Mockito unit tests (business logic in isolation) and Testcontainers integration tests (real PostGIS geometry queries, full Spring Security enforcement, transactional round-trips) provides high confidence in both correctness and deployment-time behaviour. No mocking of the database layer occurs in integration tests.
- **Web App**: All 28 hook and service tests pass against a jsdom environment with mocked network calls. SSE-driven cache invalidation, admin operations, gamification updates, and routing preferences are covered end-to-end through the React Query layer.
- **Mobile**: The 39-file Flutter test suite covers the application's full screen inventory. Critical flows — report creation, fix request submission, leaderboard display, routing preference saving — are exercised against a mocked HTTP layer at realistic phone-screen viewport sizes (420×720 dp). All widget tests call `pumpAndSettle` and assert `tester.takeException() == null`, guarding against uncaught async errors.


### 4.7 Demo Reflections & Notes

**Notes Taken During the Demo**

[link to wiki page containing notes](https://github.com/bounswe/bounswe2026group1/wiki/Notes-Taken-During-the-Demo)

**Reflections**

[link to wiki page containing reflections](https://github.com/bounswe/bounswe2026group1/wiki/Final-Reflections)

---

## 5. Individual Contributions

### [Member Name] ([Subgroup])

1. **Responsibilities:**
2. **Main Contributions:**
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #ID]: [Brief explanation]
     - [Issue #ID]: [Brief explanation]
   - **Non-Code-Related:**
     - [Issue #ID]: [Brief explanation]
4. **Pull Requests:**
   - [PR #ID]: [Description] - [Conflict Resolution if applicable]
5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. [Tool 1]: [Explanation]
      2. ...
      3. [Tool n]: [Explanation]
   2. **Prompts:** [Link to prompts (stored in GitHub Wiki of your repository)]
6. **Individual Testing Efforts:**
   1. [Test 1 Name, Commit #ID]: [Brief explanation]
   2. [Test 2 Name, Commit #ID]: [Brief explanation]
   3. ...
   4. [Test n Name, Commit #ID]: [Brief explanation]
7. **Additional Information:**
### Burak Altunay (Backend / Frontend)

1. **Responsibilities:** Backend feed infrastructure, spatial query optimization, and routing logic correctness — designing and implementing the paginated reports feed endpoint, integrating PostGIS/Hibernate Spatial for proximity-based discovery, and fixing the obstacle-routing fallback for authenticated users with default preferences. Also responsible for cross-platform test coverage improvements (backend unit/integration tests, web frontend Jest/RTL tests, mobile Flutter tests) and UI cleanup across web and mobile.

2. **Main Contributions:** Exposed the reports feed as a paginated REST endpoint (`GET /api/reports/feed`) reusing the existing Report model. Integrated PostGIS/Hibernate Spatial into the Location/Report entity layer, replacing in-memory Euclidean distance calculations with database-level `ST_Distance` proximity sorting. Extended the feed to accept a dynamic `radiusInKm` parameter with safe defaults and strict closest-first ordering. Implemented the complete interactive spatial Community Feed on the web frontend with geolocation, custom map-based location selection, synchronized split-view, infinite scroll, and a reusable filter bar. Fixed a routing logic bug causing authenticated users with default preferences to bypass obstacle polygon evaluation. Brought web frontend Jest/Istanbul line coverage to 91.04%, surpassing the 85% team target.

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [#398](https://github.com/bounswe/bounswe2026group1/issues/398): Integrated PostGIS/Hibernate Spatial to replace in-memory Euclidean distance with database-level `ST_Distance` spatial queries. Updated Location/Report entities to use spatial data types and updated `GET /api/reports/feed` to accept coordinate parameters, correctly accounting for Earth's curvature while keeping pagination and category filtering fully functional.
     - [#429](https://github.com/bounswe/bounswe2026group1/issues/429): Made the spatial feed search radius dynamic via a `radiusInKm` parameter (defaulting to 1.0 km). Updated `ReportFeedQuery`, `ReportService`, `ReportRepositoryCustom`, and `ReportRepositoryImpl`. Enforced strict `ORDER BY ST_Distance ASC` sorting so the closest reports always appear first.
     - [#319](https://github.com/bounswe/bounswe2026group1/issues/319): Exposed the fully implemented Reports system as a paginated, sorted feed endpoint (`GET /reports/feed`). Reused the existing Report model and response structure, added descending `created_at` sorting, and ensured all necessary fields (media, tags, user, interactions) are included in the response.
   - **Non-Code-Related:**
     - [#635](https://github.com/bounswe/bounswe2026group1/issues/635): Identified the non-functional "Forgot password?" link on the login screen as a UX issue causing user confusion and coordinated its removal across both web and mobile platforms.
     - [#641](https://github.com/bounswe/bounswe2026group1/issues/641): Identified the redundant "Within 500m of your location" label on the web home screen as a misleading UI element and tracked its removal with layout verification.
     - [#630](https://github.com/bounswe/bounswe2026group1/issues/630): Identified and documented the default routing preferences bug where authenticated users with `NONE` preset were silently bypassing obstacle polygon evaluation, causing `hasObstacles` to always return false.

4. **Pull Requests:**
   - [#415](https://github.com/bounswe/bounswe2026group1/pull/415): **[Backend] Implement Proximity Based Feed And Optimized Category Filtering** — Implements a location-aware community feed using PostGIS, allowing users to discover accessibility reports within a configurable radius sorted by proximity. Also optimizes the intersection of category subtrees and report types (OBSTACLE/FEATURE) in the service layer to prevent redundant database queries.
   - [#454](https://github.com/bounswe/bounswe2026group1/pull/454): **[Backend] Implement Dynamic Radius And Proximity Sorting For Feed** — Replaces the hardcoded 1 km limit with a dynamic `radiusInKm` parameter (defaulting to 1.0 km). Updates `ReportRepositoryImpl` to strictly sort spatial results by `ST_Distance` ascending. Fixes #429.
   - [#570](https://github.com/bounswe/bounswe2026group1/pull/570): **[Backend] Implement Unit And Integration Tests** — Unit tests for all major service classes (JUnit 5 + Mockito), integration tests for core controller endpoints (MockMvc), and repository tests against an H2 in-memory database (`@DataJpaTest`). `./mvnw test` runs with zero failures; Surefire/Jacoco reports generated. Fixes #146.
   - [#631](https://github.com/bounswe/bounswe2026group1/pull/631): **[Backend] Fix Default Authenticated Route Options** — Authenticated users with default preferences (`NONE` + empty constraints) are now treated as anonymous callers until real preferences are set, ensuring obstacle polygons and extra alternatives are correctly evaluated. Explicit opt-out remains intact for the `CUSTOM` preset with zero rules. Fixes #630.
   - [#496](https://github.com/bounswe/bounswe2026group1/pull/496): **[Web] Implement Interactive Spatial Community Feed** — Implements the complete frontend layer for the spatial Community Feed. Features: auto geolocation prompt (default 1 km radius), custom map-based location selection with a fixed-center pin, 2-column grid layout, synchronized split-view (map + detail panel), infinite scroll, and a reusable icon-based filter bar. Fixes #320.
   - [#568](https://github.com/bounswe/bounswe2026group1/pull/568): **[Web] Implement Unit And UI Component Tests** — Component tests for buttons, modals, and forms; form validation assertions; API mocking with Jest/MSW for loading, success, and error states; unit tests for complex custom hooks. `npm test` runs with zero failures. Fixes #147.
   - [#654](https://github.com/bounswe/bounswe2026group1/pull/654): **[Web] Increase Test Coverage Across Core Components, Hooks, and Services** — Robust unit and integration tests using Jest, RTL, and MSW bringing overall web line coverage to 91.04%, surpassing the 85% target. No production UI or runtime behavior was altered. Fixes #648.
   - [#573](https://github.com/bounswe/bounswe2026group1/pull/573): **[Mobile] Implement Unit And Widget Tests** — Unit tests for data parsing and state management logic, widget tests confirming core screens render without overflow, and mock services simulating network responses and errors. `flutter test` runs with zero failures. Fixes #148.
   - [#638](https://github.com/bounswe/bounswe2026group1/pull/638): **[Web][Mobile] Remove Unused Forgot Password Link From Login** — Removes the non-functional "Forgot password?" control from both web (`frontend/src/pages/Login.jsx`) and mobile (`mobile/lib/screens/login_screen.dart`). Updates login tests accordingly. Fixes #635.
   - [#642](https://github.com/bounswe/bounswe2026group1/pull/642): **[Web] Remove Redundant Location Label From Home Screen** — Removes the "Within 500m of your location" text from the web home screen. Parent container margins and paddings verified to ensure layout consistency. Mobile app was unaffected. Fixes #641.

5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. **Claude (Anthropic, claude.ai):** Used for drafting issue/PR descriptions, generating boilerplate Spring Boot code (service/repository/controller stubs), debugging PostGIS query syntax and Hibernate Spatial configuration, and writing initial test skeletons for JUnit 5 and Jest/RTL test suites.
   2. **Prompts:** [Burak Altunay — Ai Prompts](https://github.com/bounswe/bounswe2026group1/wiki/Burak-Altunay-Ai-Prompts)

6. **Individual Testing Efforts:**
   1. **Backend unit & integration tests, PR [#570](https://github.com/bounswe/bounswe2026group1/pull/570):** Unit tests for all major service classes (JUnit 5 + Mockito), integration tests for core controller endpoints via MockMvc, and repository tests against H2 (`@DataJpaTest`). `./mvnw test` passes with zero failures.
   2. **Spatial feed repository tests, PRs [#415](https://github.com/bounswe/bounswe2026group1/pull/415) / [#454](https://github.com/bounswe/bounswe2026group1/pull/454):** Tests verifying `ST_DWithin` radius filtering and `ST_Distance` proximity ordering, covering both default-radius and dynamic-radius scenarios.
   3. **Web unit & component tests, PR [#568](https://github.com/bounswe/bounswe2026group1/pull/568):** Component render and event tests for buttons, modals, and forms; form validation assertions; Jest/MSW API mocking; unit tests for custom hooks. `npm test` passes with zero failures.
   4. **Web coverage expansion, PR [#654](https://github.com/bounswe/bounswe2026group1/pull/654):** Comprehensive Jest/RTL tests bringing overall web line coverage to 91.04%. Covers utils, custom hooks, OverpassApiClient, and 8 previously untouched components.
   5. **Mobile widget & unit tests, PR [#573](https://github.com/bounswe/bounswe2026group1/pull/573):** Flutter unit tests for data parsing and state management; widget tests confirming core screens render without overflow; mock services simulating network responses. `flutter test` passes with zero failures.

7. **Additional Information:** 
Contributed across backend, web frontend, and mobile — covering both core feature work (spatial feed, routing fix) and quality improvements (test coverage, UI cleanup). The PostGIS integration replaced a geometrically inaccurate in-memory approach and laid scalable groundwork for location-based features. Attended all weekly team meetings and contributed to milestone planning and coordination throughout the final milestone.

### Osman Talha Çolakerol (Mobile)

1. **Responsibilities:** As a member of the Mobile subgroup, in the Final
   Milestone I took primary ownership of two areas: (1) **the mobile profile
   experience** — redesigning the profile view with avatar/bio/stats, adding
   an inline edit flow over the new backend profile endpoints, and wiring
   accessibility (Semantics) coverage into the profile and navigation
   surfaces; and (2) **mobile test coverage** — roughly doubling unit-test
   coverage so the mobile app could be released with confidence. I also
   finalized the project's individual sequence diagrams on the wiki to
   reflect the latest mobile flows. Earlier in the project, I built the
   mobile authentication screens, the initial profile screen, and the guest
   user mode, and resolved a `dart:io` / `kIsWeb` cross-platform issue that
   was blocking the Flutter web build.

2. **Main Contributions:** Profile redesign and inline edit flow (avatar,
   bio, `routesPlanned` stat, gallery-backed avatar picker) backed by the
   new `PUT /api/users/{id}/profile` and `POST/DELETE .../avatar` endpoints.
   Accessibility (Semantics) wrappers across the profile and navigation
   surfaces for TalkBack/VoiceOver compatibility. Mobile unit-test coverage
   raised from ~35 % to ~67 % (~4.6 k lines across 17 test files). Tutorial
   replay feature on the mobile side. Sequence diagram finalization on the
   project wiki. Earlier milestone work: mobile auth screens, initial profile
   screen, guest user mode, and the `kIsWeb` cross-platform fix.

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [#300](https://github.com/bounswe/bounswe2026group1/issues/300):
       Redesigned the profile view (avatar, bio, `routesPlanned` stat) and
       added an inline edit mode with display-name and bio fields and a
       gallery-backed avatar picker, backed by the new profile and avatar
       endpoints (PR #453).
     - [#367](https://github.com/bounswe/bounswe2026group1/issues/367):
       Added `Semantics` wrappers on the profile avatar, name, email, bio,
       and form fields so the redesigned profile surface works correctly with
       TalkBack/VoiceOver.
     - [#373](https://github.com/bounswe/bounswe2026group1/issues/373):
       Contributed to the tutorial replay feature so users can re-watch the
       onboarding tour after first launch.
   - **Non-Code-Related:**
     - [#667](https://github.com/bounswe/bounswe2026group1/issues/667):
       Updated and finalized the individual sequence diagrams on the wiki so
       they reflect the shipped mobile flows at the end of the Final
       Milestone.

4. **Pull Requests:**
   - [#453](https://github.com/bounswe/bounswe2026group1/pull/453):
     [Mobile] Profile Page — redesigned profile view (avatar, bio,
     `routesPlanned` stat) and inline edit mode with display-name + bio
     fields and a gallery-backed avatar picker; hooked the new
     `PUT /api/users/{id}/profile` and `POST/DELETE .../avatar` endpoints;
     added `Semantics` wrappers across the screen for TalkBack/VoiceOver
     compatibility. *Closes #300, contributes to #367.*
   - [#665](https://github.com/bounswe/bounswe2026group1/pull/665):
     test: mobile test scenarios & coverage — raised mobile unit-test
     coverage from ~35 % to ~67 % across 17 test files (~4.6 k added
     lines), covering the API service layer, app entrypoint, screens,
     widgets, and theme tokens.
     - *Conflict resolution:* resolved an `api_service_test.dart` conflict
       during the merge from main, and repaired tests broken by upstream
       PR #664 (FeedPage `totalElements` required field and a
       notifications-sheet refresh-tap finder collision).

5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. **Claude (chat / Claude Project):** used for upstream planning and
         reasoning before writing code — structuring the redesigned profile
         screen, drafting issue and PR descriptions, debugging Flutter
         framework errors and git merge conflicts, scoping the test-coverage
         effort, and sanity-checking the sequence-diagram updates.
      2. **Claude Code (CLI / IDE):** used for hands-on implementation —
         writing the profile-redesign and inline-edit code in
         `profile_screen.dart` and `api_service.dart`, writing the bulk of
         the mobile unit-test suite (~4.6 k lines across 17 test files),
         repairing post-merge test breakages, and rendering the updated
         sequence diagrams on the wiki.
   2. **Prompts:** I did not maintain a structured, contemporaneous prompt
      log — most prompting happened conversationally inside Claude / Claude
      Code chats while writing code.

6. **Individual Testing Efforts:**
   1. **Profile and user-profile screen tests, commit `bdb4ac7`:** tests for
      the redesigned profile view, inline edit mode flows, and the
      user-profile screen.
   2. **API service tests, commit `bdb4ac7`:** significantly expanded
      `api_service_test.dart`, covering user/profile, report, and
      routing-related endpoints.
   3. **Screen test suite, commit `bdb4ac7`:** tests for `home_screen`,
      `report_detail_screen`, `edit_report_screen`, `make_report_screen`,
      `create_fix_request_screen`, `avatar_crop_screen`,
      `location_picker_screen`, and `report_location_picker_screen`.
   4. **Widget test suite, commit `bdb4ac7`:** tests for `reports_screen`,
      `routing_preferences_screen`, `objects_section`, and
      `onboarding_tutorial_screen`.
   5. **Theme and app-entrypoint tests, commit `bdb4ac7`:** tests for
      `app_colors` theme tokens and the `main_test` app-bootstrap flow.
   6. **Post-merge test repairs, commit `e7c31de`:** added the required
      `totalElements: 0` to FeedPage constructors in `main_test.dart`
      (6 sites) and `user_search_screen_test.dart` (2 sites), and narrowed
      the notifications-sheet refresh tap finder to
      `widgetWithIcon(IconButton, Icons.refresh)` to avoid collision with
      reports-screen retry buttons rendered behind the sheet.
   7. **Merge conflict resolution, commit `9a2a890`:** resolved an
      `api_service_test.dart` conflict when merging main into the test
      branch.

7. **Additional Information:** Reviewed the following Final Milestone PRs,
   pulling and running them locally before approving:
   [#577](https://github.com/bounswe/bounswe2026group1/pull/577)
   [Mobile] Surface Gamification UI End-to-End;
   [#452](https://github.com/bounswe/bounswe2026group1/pull/452)
   [Mobile] Added Fixed Request and Status;
   [#418](https://github.com/bounswe/bounswe2026group1/pull/418)
   [Mobile] Added Dark Theme Mode.


### Efe Mantaroğlu (Backend)

1. **Responsibilities:** Primary owner of the Spring Boot backend — domain
   model design, the accessibility-routing engine, report verification /
   lifecycle logic, the notification subsystem, and the public API contract
   (Swagger / OpenAPI). Also responsible for keeping the backend deployable
   and for reviewing teammates' backend pull requests.

2. **Main Contributions:** Multi-object report model, the
   accessibility-routing engine, the Fixed-status independent validation
   flow, the in-app notification subsystem, and report status automation
   (ratio-based verification, auto-rejection, revert-to-pending). Hardened
   the API contract with full OpenAPI docs, GeoJSON RFC 7946 coordinates,
   and W3C Web Annotation comments. 40 merged PRs and 81 PR reviews this
   milestone.

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [#413](https://github.com/bounswe/bounswe2026group1/issues/413):
       Redesigned the report domain model — replaced the legacy `Tag` enum +
       single-table `Report`/`RampReport` inheritance with a composable
       `ReportObject` × `ObjectType` × `IssueType` model. The structural
       backbone the rest of the milestone built on.
     - [#365](https://github.com/bounswe/bounswe2026group1/issues/365):
       Built the accessibility-routing engine — routing presets
       (Wheelchair / Blind-or-low-vision / Mobility-limited / Custom),
       constraint-to-hazard expansion, and ORS `avoid_features` wiring so
       routes route around verified obstacles.
     - [#400](https://github.com/bounswe/bounswe2026group1/issues/400):
       Implemented the Fixed-status flow — `FixRequest` as an independent
       validation entity with its own media + voting and an hourly
       lifecycle scheduler.
   - **Non-Code-Related:**
     - [#432](https://github.com/bounswe/bounswe2026group1/issues/432):
       Overhauled backend Swagger / OpenAPI documentation across every
       controller so the API contract is self-documenting for the web and
       mobile teams.
     - [#535](https://github.com/bounswe/bounswe2026group1/issues/535):
       Added OpenAPI annotations to the remaining routing controllers,
       completing the documented API surface.
     - [#381](https://github.com/bounswe/bounswe2026group1/issues/381):
       DevOps — added a restart policy to the backend container so the
       production deployment auto-recovers after a crash.

4. **Pull Requests:** *(the 10 pull requests that required the biggest effort)*
   - [#414](https://github.com/bounswe/bounswe2026group1/pull/414):
     Redesign report model (multi-object, multi-issue, enum object types).
     - *Conflict resolution:* a ~560-line change across 37 files that
     overlapped concurrent web/mobile work; resolved by merging `main` into
     the branch frequently to keep each conflict small and re-running
     `./mvnw clean verify` after every merge.
   - [#423](https://github.com/bounswe/bounswe2026group1/pull/423):
     Accessibility profiles and constraint-based routing.
   - [#403](https://github.com/bounswe/bounswe2026group1/pull/403):
     Fixed status with independent validation flow for resolved reports.
   - [#391](https://github.com/bounswe/bounswe2026group1/pull/391):
     Notification entity, repository, and in-app SSE triggers.
   - [#385](https://github.com/bounswe/bounswe2026group1/pull/385):
     Improve pathfinding — multi-ramp evaluation and real ramp routing.
   - [#389](https://github.com/bounswe/bounswe2026group1/pull/389):
     Backend user profile endpoints.
   - [#597](https://github.com/bounswe/bounswe2026group1/pull/597):
     First-visit onboarding tutorial with accessibility-standard diagrams
     (web).
   - [#607](https://github.com/bounswe/bounswe2026group1/pull/607):
     First-visit onboarding tutorial for mobile (Flutter port of #597).
   - [#543](https://github.com/bounswe/bounswe2026group1/pull/543):
     Implement the mobile Feed screen for reports.
   - [#545](https://github.com/bounswe/bounswe2026group1/pull/545):
     Fix routing UX — "No Preference" preset avoiding all obstacles.
     - *Conflict resolution:* coordinated merge order with concurrent
     routing-constraint PRs to avoid clobbering shared routing logic.

5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. **Claude Code (Anthropic CLI, model Claude Opus):** code generation
         (scaffolding entities / repositories / services / controllers),
         debugging (Spring Boot 4 / Jackson 3 regressions, SSE race
         conditions, Docker startup failures), refactoring (the report-model
         redesign, `LocalDateTime` → `Instant` migration), documentation
         (drafting OpenAPI annotations and PR/issue bodies), PlantUML
         class/use-case diagram generation, and code-review assistance
         (summarising teammate PRs before review).
   2. **Prompts:** [Efe Mantaroğlu ‐ AI Logs (repository wiki)](https://github.com/bounswe/bounswe2026group1/wiki/Efe-Mantaro%C4%9Flu-%E2%80%90-AI-Logs)

6. **Individual Testing Efforts:**
   1. **`ObstacleServiceTest` + `RouteServiceTest`, commit `89f3266`:**
      cover obstacle-buffer detection and ramp-assisted / accessible route
      selection in the pathfinding logic.
   2. **`RegisteredUserControllerTest`, commit `e5d24aa`:** cover the user
      profile endpoints and the profile embedded in the login response.
   3. **`RouteControllerTest`, commit `6c37fe2`:** cover
      `GET /api/routes/user/{userId}` and the underlying repository query.
   4. **`NotificationServiceTest`, `NotificationControllerTest`,
      `NotificationRepositoryTest`, `NotificationSseServiceTest`,
      commit `ace4780`:** cover the notification service, controller, repo
      query, and SSE delivery end-to-end.
   5. **`ReportSubscriptionServiceTest`, `ReportSubscriptionControllerTest`,
      `ReportSubscriptionRepositoryTest`, commit `6e99db5`:** cover the
      report subscribe / unsubscribe flow.
   6. **`JwtAuthFilterTest` + `SseTokenControllerTest`, commit `a4aec2c`:**
      cover JWT filter behaviour and short-lived SSE cookie minting.
   7. **`FixRequestServiceTest`, commit `ff78e2b`:** cover fix-request
      service behaviour and `ReportResponse` hydration.
   8. **`ObjectTypeServiceTest`, commit `44462e4`:** cover the object/issue
      validity matrix after the multi-object model redesign.
   9. **`RoutingPreferencesServiceTest`, `RoutingPreferencesIntegrationTest`,
      `RoutingPreferencesRouteIntegrationTest`, `RoutingConstraintTest`,
      `RoutingPresetTest`, `ObstacleServiceConstraintIntegrationTest`,
      commit `70683d3`:** cover routing preferences end-to-end — unit tests
      for constraint/preset enums plus integration tests through the routing
      pipeline.
   10. **`CommentControllerTest`, commit `2b78b5b`:** cover
       `POST /api/comments` wire shape and validation.
   11. **`OpenApiSpecIntegrationTest`, commit `13ebb2c`:** integration test
       that pins the generated OpenAPI spec contract.
   12. **Frontend tests authored while wiring cross-team PRs** —
       `ProfilePage`, `Navbar`, `RequireAuth`, `RequireAdmin`,
       `OnboardingTutorial`, `adminService`, `reportService`, `schemaOrg`
       (commits `99507cc`, `f72f192`, `2212735`, `6001c28`, `def07f6`,
       `ac86e62`, `cb70180`, `90a8181`).

7. **Additional Information:** Acted as a reviewer for the project and
   reviewed **81 of the 172 pull requests** opened this milestone (~47%),
   pulling and testing them locally to make sure the app worked correctly
   before merge.



### Alaaddin Eren Namlı (Backend & DevOps)

1. **Responsibilities:**

   As a member of the Backend subgroup, I was responsible for the server-side design and implementation of the gamification, leaderboard, and custom routing-preferences subsystems — including their database schema (Flyway migrations), service-layer logic, and REST endpoints. I was also responsible for extending the report feed with advanced filtering and sorting and for raising backend test coverage. Beyond the backend, I took cross-layer ownership of these features by implementing their web and mobile client integrations as well.

2. **Main Contributions:**

   - **Gamification & Leaderboard (backend):** Implemented the full points-and-badges system — a `PointEvent` ledger, the `Badge` enum and `UserBadge` entity, `GamificationService` (points and milestone badges), and `LeaderboardService` (top-N ranking, caller rank, and TOP_10 badge churn). Wired gamification into `ReportService` and `FixRequestService`, exposed leaderboard / badges / points-history / visibility REST endpoints, and added `BADGE_AWARDED` notifications.
   - **Live points broadcast:** Broadcast point changes over the public SSE stream and invalidated the leaderboard cache on vote and report-submit events, deferring the broadcast until after transaction commit.
   - **Leaderboard & gamification UI (web & mobile):** Built the web `/leaderboard` page, `BadgeIcon`/`BadgeList` components, and points/rank/badges on profile pages; on mobile, built the `LeaderboardScreen`, `Badge`/`LeaderboardEntry` models, `BadgeChip` widget, and profile badge/opt-out surfaces.
   - **Advanced Report Feed:** Added a `FeedSort` enum and advanced filter fields to the feed query, a Flyway V6 index migration, web filter & sort controls, a live result count, scoped objectType/objectIssue pair filtering (web + mobile), and reverse-geocoded place names on feed cards via a new Nominatim service.
   - **User Search:** Extended user search to include admins and exclude banned accounts.
   - **Custom Routing Profiles:** Implemented the `CustomRoutingProfile` entity (up to 5 named bundles per user), its CRUD service and controller, and the web routing-preferences profile section.
   - **Backend test coverage:** Significantly raised backend unit test coverage across services, controllers, utilities, and DTOs.

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [#264](https://github.com/bounswe/bounswe2026group1/issues/264) — *[Backend][Frontend][Mobile] Implement Gamification & Leaderboard Module*: Implemented the full gamification and leaderboard module across all three layers — the backend points ledger, badge entities and services, the web leaderboard page and badge UI, and the mobile leaderboard screen and profile badge surfaces.
     - [#591](https://github.com/bounswe/bounswe2026group1/issues/591) — *[Backend] Improve unit test coverage across util, repository, services, and controllers*: Raised backend unit test coverage by adding tests for utility classes, the custom report repository, multiple services, and controller handler paths.
     - [#366](https://github.com/bounswe/bounswe2026group1/issues/366) — *[Web] Unified Accessibility Filters: Profile Settings and Map Routing Integration*: Integrated accessibility routing filters into the web profile settings, unifying a user's saved routing preferences with map routing.
   - **Non-Code-Related:** *(No separate GitHub issues were opened for these contributions.)*
     - *Final Milestone Demo script:* Prepared the large majority of the demo script, structuring the order and flow of the features presented during the demo.
     - *Project planning & task distribution:* Took a guiding role in project planning, helping break down the milestone scope and distribute work across the backend, web, and mobile subgroups.

4. **Pull Requests:**
   - [#530](https://github.com/bounswe/bounswe2026group1/pull/530): Gamification, Leaderboard & Badges — implemented the end-to-end gamification system across all three layers (backend points ledger and services, badge-award notifications, the web leaderboard page, and the mobile leaderboard screen and profile badge surfaces). *Conflict resolution:* a Flyway migration version collision with `main` was resolved by renumbering the gamification migrations to V4/V5.
   - [#593](https://github.com/bounswe/bounswe2026group1/pull/593): Backend Test Coverage — expanded backend unit tests covering utility classes, DTOs, exceptions, enums, the custom report repository, controller handler paths, and several services (lifecycle scheduler, SSE broadcasts, ORS routing client, Overpass service).
   - [#472](https://github.com/bounswe/bounswe2026group1/pull/472): Web Routing Preferences Profile — added a routing-preferences section to the web profile page with preset cards and modals, backed by a routing-preferences service and React Query hooks.

5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. **Gemini** — used for issue writing and milestone planning. It helped draft and refine the wording of GitHub issues, break larger features into clear and actionable sub-tasks, and reason about the scope and sequencing of work before implementation began.
      2. **Claude** — used through a dedicated Claude Project for design, planning, and technical guidance. It supported planning the design of new subsystems (gamification, leaderboard, and custom routing profiles) before coding, answering technical questions across the stack (Spring Boot, Docker, React, Flutter), brainstorming the hierarchical report category model, and reviewing pull requests.
      3. **Claude Code** — used for the hands-on implementation work: turning the designs and plans into backend, web, and mobile code, refactoring existing code, and writing and expanding unit tests.
   2. **Prompts:** A set of representative example prompts, organized by tool and chat, is provided in a separate document. [Link to prompts](https://github.com/bounswe/bounswe2026group1/wiki/Alaaddin-Eren-Naml%C4%B1-AI-Usage)

6. **Individual Testing Efforts:**
   1. *Delete report endpoint tests* (commit `e13e3b3`): unit tests for the delete-report endpoint.
   2. *Update report endpoint tests* (commit `69464b8`): unit tests for the update-report endpoint.
   3. *Report redesign test updates* (commit `40b70af`): updated existing tests to match the redesigned report model.
   4. *Category schema inheritance tests* (commit `64f8a28`): tests for the hierarchical category schema inheritance.
   5. *Admin feature tests* (commit `2ba4d69`): tests for admin features, plus updates to existing tests after model changes.
   6. *New admin endpoint tests* (commit `a827d12`): tests for the newly added admin endpoints.
   7. *LeaderboardService tests* (commit `02fc6ff`): rank computation, leaderboard opt-out, and TOP_10 badge churn.
   8. *Gamification tests in ReportService* (commit `aff0aaa`): verify points are awarded and deducted on report and validation events.
   9. *Custom routing profile endpoint tests* (commit `04cf1f6`): routing-profile CRUD endpoints (Flyway disabled in tests).
   10. *Web routing preferences tests* (commit `24f6601`): profile routing-preferences section flows.
   11. *Backend coverage suite* (PR [#593](https://github.com/bounswe/bounswe2026group1/pull/593), commits `c15a18e`, `7b5ab3c`, `7003276`, `8c4f41c`, `bf52e6b`): util classes and the custom report repository, DTOs/exceptions/enums, `BackendApplication` bootstrap, controller handler paths, and service-layer coverage (lifecycle scheduler, SSE broadcasts, ORS routing client, Overpass service).
   12. *Advanced feed filter test* (commit `5d6f3e5`): aligned the advanced filter assertion with the objectIssue pair shape.

7. **Additional Information:**

   - Of the 172 pull requests opened this milestone, I authored 31 (~18.0%) and reviewed 27 (~15.7%), pulling and testing the reviewed PRs locally to make sure the app worked correctly before merge.

### Mücahit Şimşek (Backend)

1. **Responsibilities:**
   - Designing and implementing backend API endpoints for the media management subsystem (upload, edit, delete) on Spring Boot.
   - Maintaining AWS S3 integration for media storage with atomic upload guarantees.
   - Owning the wheelchair-accessible routing pipeline: debugging direction-detection logic and refining accessibility hazard constraints.
   - Coordinating with the Web subgroup to keep the JSON contract consistent across multi-file workflows.
   - Writing and updating unit tests for newly added service- and controller-layer logic.

2. **Main Contributions:**
   - **End-to-end "Multiple Media" feature.** Drove the full migration from single-file to multi-file uploads. On the backend, refactored `POST /api/reports/{id}/media` to accept `MultipartFile[]`, introduced an *all-or-nothing* atomic upload strategy against S3 with automatic rollback on partial failures, and evolved the response contract from a single `mediaUrl` to a `[{id, url}]` array so the frontend can manage individual media items. Extended the same capabilities to the report **edit** flow, including `mediaIdsToRemove` for targeted deletion of orphaned S3 files. Also delivered the corresponding frontend pieces — drag-and-drop in `CreateReportPanel`, thumbnail previews, client-side validation (max 5 files / 15 MB / JPG-PNG), and multi-file support in the Fix Request panel.
   - **Authorization hardening.** Discovered and patched a security loophole where any authenticated user could edit any report or upload media to it. Added ownership checks in both `ReportService` and `MediaController`, restricting modification rights to the report's original author or an admin.
   - **Wheelchair routing fix.** Diagnosed and resolved a critical routing failure on curved campus paths where the algorithm used haversine distance to pick ramp entry points — causing ramps to be entered in reverse and OpenRouteService to return `null`. Replaced the heuristic with polyline-index-based chronological ordering and added a bounding-box fallback when `fastestResult` is unavailable.
   - **Routing constraint refinement.** Expanded the `RoutingConstraint` hazard catalog (insufficient landing areas, low handrails, uneven sidewalks, unramped level differences, irregular steps, missing nosing strips, unguided pedestrian crossings) and strictly validated mappings against the core `IssueType` catalog to prevent dead polygon generation across all travel presets.

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - **Issue [#559](https://github.com/bounswe/bounswe2026group1/issues/559) — Multiple Media Editing & Authorization:** Extended the report update lifecycle to support adding/removing multiple media files and exposed `mediaIds` on `ReportResponse`. Closed a critical security gap by introducing ownership-based access control on every modification path.
     - **Issue [#625](https://github.com/bounswe/bounswe2026group1/issues/625) — Wheelchair Routing Direction Bug:** Fixed massive-detour failures caused by ramp entry/exit points being resolved by straight-line distance on curved paths; replaced with polyline-index ordering and a safe fallback.
     - **Issue [#434](https://github.com/bounswe/bounswe2026group1/issues/434) — Multi-File Media Upload (Backend):** Refactored the media upload endpoint to support multiple files with atomic S3 semantics and proper Swagger compatibility (`MULTIPART_FORM_DATA_VALUE`), while preserving the legacy `mediaUrl` field for backward compatibility.
   - **Non-Code-Related:**
4. **Pull Requests:**
   - **[#436](https://github.com/bounswe/bounswe2026group1/pull/436) — [Backend] Refactor Media Upload to Support Multiple File:** Refactored `POST /api/reports/{id}/media` from `MultipartFile` to `MultipartFile[]`, implemented an all-or-nothing S3 upload with rollback on failure, and added a backward-compatible response carrying both `mediaUrl` and `mediaUrls`.
   - **[#450](https://github.com/bounswe/bounswe2026group1/pull/450) — [Backend] Return Media IDs in the Upload Response:** Modified `ReportService.addMediaToReportBatch` to return saved `Media` entities and rebuilt the controller response into a `[{id, url}]` array so the frontend can target specific media items.
   - **[#509](https://github.com/bounswe/bounswe2026group1/pull/509) — [Web] Implement Uploading Multiple Media Files:** Added drag-and-drop and a multi-file picker to `CreateReportPanel` with client-side validations (max 5 files, 15 MB cap, JPG/PNG only), thumbnail previews, and `FormData`-based fetch logic parsing the new `[{id, url}]` payload.
     - *Dependency coordination:* This PR was explicitly blocked on #450 — the new UI required the updated JSON contract to be on `main` first. I flagged this in the PR description and coordinated the merge order with reviewers to avoid breaking the frontend build.
   - **[#569](https://github.com/bounswe/bounswe2026group1/pull/569) — [Backend] Implement Multiple Media Files when Editing Reports:** Closed an authorization loophole, wired `mediaIdsToRemove` through to `S3MediaService` to delete orphaned files on report edits, and exposed `mediaIds` on `ReportResponse` for frontend mapping.
   - **[#582](https://github.com/bounswe/bounswe2026group1/pull/582) — [Web] Implement Multiple Media for Fix Request:** Extended `CreateFixRequestPanel` to support up to 5 photos with per-thumbnail removal and a capacity indicator; reused `ImageCarousel` (with a new optional `className` prop) on `ReportPanel` for the evidence section. Also fixed a `useEffect` cleanup bug that was revoking blob URLs immediately after creation.
   - **[#626](https://github.com/bounswe/bounswe2026group1/pull/626) — [Backend] Fix Wheelchair Routing for Ramp Reports:** Added a `findMinIndex` helper and rewrote the "Candidate B" ramp-direction logic to use polyline-index chronological ordering instead of haversine distance, with a bounding-box fallback when `fastestResult` is unavailable.
   - **[#639](https://github.com/bounswe/bounswe2026group1/pull/639) — [Backend] Refine Routing Constraints:** Expanded `RoutingConstraint` to include the *insufficient landing area* hazard so the routing engine can avoid the affected ramp/sidewalk segments. (Small scope — no separate issue opened, flagged transparently in the PR description.)
   - **[#653](https://github.com/bounswe/bounswe2026group1/pull/653) — [Backend] Fix Routing Presets and Profiles:** Updated constraint mappings across all travel profiles to cover low handrails, damaged sidewalks, unramped level differences, irregular steps, missing nosing strips, and unguided pedestrian crossings; strictly validated mappings against the `IssueType` catalog to prevent dead polygon generation. (Small scope — no separate issue opened.)

5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. **Google Gemini:** Used for researching API documentation (AWS S3 SDK, OpenRouteService), understanding framework patterns (Spring Boot JPA, React hooks lifecycle), and brainstorming design alternatives for backward-compatible API changes.
      2. **Antigravity:** Used as an AI coding assistant for code scaffolding, debugging complex algorithms (especially routing logic), writing unit tests, and reviewing code for potential issues such as memory leaks and authorization gaps.
   2. **Prompts:** [Link to prompts stored in the GitHub Wiki of the repository]

6. **Individual Testing Efforts:**
   1. **`MediaControllerTest` updates, (PR #436):** Added assertions for the multi-file upload path, including verification of the dual `mediaUrl` / `mediaUrls` response shape and the rollback behavior when one of N files fails mid-upload.
   2. **`MediaControllerTest` updates, (PR #450):** Updated assertions to verify the new `[{id, url}]` JSON array response structure for batch uploads.
   3. **`ReportServiceTest` and `MediaControllerTest` updates, (PR #569):** Added coverage for the new method signatures and verified `403 Forbidden` is returned when a non-author / non-admin attempts to edit a report or upload media to it.


### Mert Özüstün (Mobile)

1. **Responsibilities:** Primary mobile developer. Responsible for the majority of Flutter mobile application development, coordinating with other mobile contributors on feature delivery, and ensuring cross-team API alignment between the mobile client and the backend.

2. **Main Contributions:**
   - Led the full mobile feature set for the final milestone: new report model and taxonomy, profile/user pages, notifications, dark mode, routing via selected pins, multiple media upload, user search, accessibility preferences, advanced feed and map filters, fix requests with media, GeoJSON adoption, and missing measurements contribution flow.
   - Owned the complete mobile-side API integration lifecycle from model updates through to screen-level UX polish and bug fixes shipped in the final days of the milestone.
   - Contributed a backend endpoint ([PR #614](https://github.com/bounswe/bounswe2026group1/pull/614)) to support the missing measurements feature alongside its mobile implementation.

3. **Significant Issues (Top 3 per category):**

   - **Code-Related:**
     - [Issue #611](https://github.com/bounswe/bounswe2026group1/issues/611): [Backend][Mobile] Allow Users to Add Missing Measurements — Designed and implemented the full stack for user-contributed dimension data (backend endpoint + mobile UI), enabling crowdsourced measurement collection directly from the map.
     - [Issue #571](https://github.com/bounswe/bounswe2026group1/issues/571): [Mobile] Implement Multiple Media File Upload for Mobile — Replaced single-image upload with a multi-file picker and upload pipeline; extended to fix requests in a follow-up PR (#632).
     - [Issue #440](https://github.com/bounswe/bounswe2026group1/issues/440): [Mobile] Notification Center Screen & Read State Management — Built the notification center screen with real-time read/unread state tracking, integrated with the backend SSE-based notification system.

   - **Non-Code-Related:**
     - [Issue #371](https://github.com/bounswe/bounswe2026group1/issues/371): [Mobile] Multi-Step Reporting Flow for Granular Categories — Defined and coordinated the UX flow for the expanded report taxonomy across mobile, ensuring the new `ObjectType`/`IssueType` hierarchy was correctly reflected in the multi-step report creation UI.
     - [Issue #367](https://github.com/bounswe/bounswe2026group1/issues/367): [Mobile] Integrated Accessibility Controls for Profile and Navigation — Led the accessibility design decisions for the profile and navigation sections, including `Semantics` widget placement.
     - [Issue #373](https://github.com/bounswe/bounswe2026group1/issues/373): [Frontend/Mobile] General Onboarding and Accessibility Standards Tutorial — Coordinated the mobile side of the cross-team onboarding tutorial initiative, reviewing the final Flutter implementation (PR #607).

4. **Pull Requests:**
   - [PR #666](https://github.com/bounswe/bounswe2026group1/pull/666): [Mobile] Fixed Bottom Nav Bar
   - [PR #662](https://github.com/bounswe/bounswe2026group1/pull/662): [Mobile] Fixed Keyboard Issues
   - [PR #659](https://github.com/bounswe/bounswe2026group1/pull/659): [Mobile] Fixed Nearby Issue on Feed
   - [PR #644](https://github.com/bounswe/bounswe2026group1/pull/644): [Backend] Removed Search by Email
   - [PR #643](https://github.com/bounswe/bounswe2026group1/pull/643): [Mobile] Advanced Feed Filter
   - [PR #632](https://github.com/bounswe/bounswe2026group1/pull/632): [Mobile] Multiple Media Support for Fixed Requests
   - [PR #618](https://github.com/bounswe/bounswe2026group1/pull/618): [Mobile] Extended Map Filters
   - [PR #614](https://github.com/bounswe/bounswe2026group1/pull/614): [Backend][Mobile] Allow Users to Add Missing Measurements
   - [PR #580](https://github.com/bounswe/bounswe2026group1/pull/580): [Mobile] Updated Routing Services
   - [PR #579](https://github.com/bounswe/bounswe2026group1/pull/579): [Mobile] Fullscreen Map When Clicking GPS Icon
   - [PR #572](https://github.com/bounswe/bounswe2026group1/pull/572): [Mobile] Multiple Media Support
   - [PR #552](https://github.com/bounswe/bounswe2026group1/pull/552): [Mobile] Added User Search
   - [PR #529](https://github.com/bounswe/bounswe2026group1/pull/529): [Mobile] Mobile Preferences Section
   - [PR #482](https://github.com/bounswe/bounswe2026group1/pull/482): [Mobile] New Profile Page and Viewing Other Users' Profile Page
   - [PR #469](https://github.com/bounswe/bounswe2026group1/pull/469): [Mobile] New Report Categories and Issues Implementation
   - [PR #452](https://github.com/bounswe/bounswe2026group1/pull/452): [Mobile] Added Fixed Request and Status
   - [PR #442](https://github.com/bounswe/bounswe2026group1/pull/442): [Mobile] Added Notification and "Delete Report" Features
   - [PR #428](https://github.com/bounswe/bounswe2026group1/pull/428): [Mobile] New Report Model and Edit Report Feature
   - [PR #418](https://github.com/bounswe/bounswe2026group1/pull/418): [Mobile] Added Dark Theme Mode
   - [PR #344](https://github.com/bounswe/bounswe2026group1/pull/344): [Web] Added Mock Feed Page
   - Reviewed: [PR #607](https://github.com/bounswe/bounswe2026group1/pull/607), [PR #605](https://github.com/bounswe/bounswe2026group1/pull/605), [PR #616](https://github.com/bounswe/bounswe2026group1/pull/616), [PR #649](https://github.com/bounswe/bounswe2026group1/pull/649), [PR #664](https://github.com/bounswe/bounswe2026group1/pull/664), [PR #543](https://github.com/bounswe/bounswe2026group1/pull/543)

5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. **Claude Code (Anthropic CLI):** Used throughout the semester for generating Flutter widget boilerplate, drafting API integration logic, debugging Dart code, and reviewing code structure.
   2. **Example prompts and usage:**
      - **Prompt:** *"reports logic has been changed now. post report is now `{...}`, get reports `[...]`. look at the reports endpoints and change it according to them."* 
        **Usage:** Used to migrate the mobile report model to the new `objects`/`issues`/`measurements` taxonomy ([PR #428](https://github.com/bounswe/bounswe2026group1/pull/428)). The full API schema was pasted directly into the prompt so Claude could update DTOs, service calls, and UI rendering in one pass.
      - **Prompt:** *"when i select missing for an object, the missing is selected for every objects. it shouldnt be like that. please check MapFilters.jsx and make compatible with that"*
        **Usage:** After identifying a per-object issue selection bug on mobile, I pointed Claude directly at the existing web implementation (`MapFilters.jsx`) as the reference rather than describing the fix from scratch. Claude analysed the web logic and applied the same per-category scoping to the Flutter filter state ([PR #643](https://github.com/bounswe/bounswe2026group1/pull/643)). This approach giving Claude a working reference to align against produced a correct fix on the first attempt and kept the mobile and web behaviour consistent.
   3. Logs: [Mert Ozustun - AI Logs](https://github.com/bounswe/bounswe2026group1/wiki/Mert-Ozustun-%E2%80%90-AI-Logs)

6. **Individual Testing Efforts:**
   - All 62 mobile widget and unit tests passing — see [mobile test suite](https://github.com/bounswe/bounswe2026group1/tree/main/mobile/test)
   - [PR #665](https://github.com/bounswe/bounswe2026group1/pull/665): test/mobile-test — repaired tests broken by main merge

7. **Additional Information:** As Mobile Team Member, coordinated API contract discussions with the backend team across the milestone to ensure mobile-side models stayed in sync with evolving DTOs (e.g., GeoJSON geometry changes, expanded report taxonomy, new measurement endpoints).

### Yeldos Urashev (Frontend / DevOps)

1. **Responsibilities:**
   - Frontend web development (React + Vite): auth flows, map integration, report panel, user profiles, real-time UI
   - DevOps: GitHub Actions CI for web and mobile; npm supply-chain security; backend startup fixes
   - SSE (Server-Sent Events) integration on the web client for live report and notification updates
   - Frontend test infrastructure setup and ongoing test coverage across components, hooks, and services

2. **Main Contributions:**
   1. **Frontend project bootstrap** – Set up the React/Vite project, routing, API service layer, and initial auth screens (Login, Signup) with form validation and full unit/integration test coverage (PRs [#99](https://github.com/bounswe/bounswe2026group1/pull/99), [#117](https://github.com/bounswe/bounswe2026group1/pull/117)).
   2. **CI/CD pipelines** – Authored GitHub Actions workflows for web (React) and mobile (Flutter) on every pull request to `main` (PRs [#131](https://github.com/bounswe/bounswe2026group1/pull/131), [#132](https://github.com/bounswe/bounswe2026group1/pull/132)); also fixed the backend datasource initialization failure blocking local setup ([#121](https://github.com/bounswe/bounswe2026group1/pull/121)).
   3. **Map + Navbar integration** – Integrated Leaflet/OpenStreetMap, custom report markers, and a sticky Navbar into the Home screen (PR [#159](https://github.com/bounswe/bounswe2026group1/pull/159)).
   4. **Real-time SSE system** – Built the SSE client with exponential-backoff reconnect, TanStack Query cache sync for live report updates (PR [#275](https://github.com/bounswe/bounswe2026group1/pull/275)), and the full notification center (bell badge, dropdown, mark-as-read, follow-updates button) (PR [#451](https://github.com/bounswe/bounswe2026group1/pull/451)).
   5. **Report panel features** – Fix Flow UI ([#426](https://github.com/bounswe/bounswe2026group1/pull/426)), voting state bug fix ([#197](https://github.com/bounswe/bounswe2026group1/pull/197), [#340](https://github.com/bounswe/bounswe2026group1/pull/340)), collaborative measurement editing for all authenticated users ([#596](https://github.com/bounswe/bounswe2026group1/pull/596)).
   6. **User profiles** – Own profile, other-users' read-only public profile at `/profile/:userId`, and report-panel username links ([#465](https://github.com/bounswe/bounswe2026group1/pull/465)).
   7. **Supply-chain security** – Implemented proactive npm dependency protection (`min-release-age=7`, locked semver ranges) in response to the `axios` malware incident ([#138](https://github.com/bounswe/bounswe2026group1/pull/138)).

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [#116](https://github.com/bounswe/bounswe2026group1/issues/116): **[Web] Visual Map Integration** – Drove the implementation of the interactive OpenStreetMap home screen with Leaflet, custom report-type markers, and the top navigation bar; this became the core UI shell for the whole web app.
     - [#252](https://github.com/bounswe/bounswe2026group1/issues/252): **[Web] SSE Listener and TanStack Query Cache Sync for Live Updates** – Designed and built the SSE client architecture (auto-reconnect, context provider, five event types) enabling the real-time map and notification experience.
     - [#595](https://github.com/bounswe/bounswe2026group1/issues/595): **[Web] Allow Authenticated Users to Edit Measurements on Any Report** – Extended the report-editing model so any logged-in user can fix numeric measurement data without overwriting owner-only fields; introduced `measurementsOnly` mode to `CreateReportPanel`.
   - **Non-Code-Related:**
     - [#126](https://github.com/bounswe/bounswe2026group1/issues/126): **[DevOps] Set Up CI Workflow for Web (React)** – Defined the automated test-gate that blocks merges when frontend tests fail, establishing the quality bar for all subsequent web PRs.
     - [#125](https://github.com/bounswe/bounswe2026group1/issues/125): **[DevOps] Set Up CI Workflow for Mobile (Flutter)** – Extended CI coverage to the Flutter app, ensuring mobile tests run on every PR to `main`.
     - [#137](https://github.com/bounswe/bounswe2026group1/issues/137): **[DevOps] Implement Proactive Dependency Protection Strategy** – Documented and enforced an npm policy (release-age gating + locked ranges) to prevent supply-chain attacks; directly motivated by the live `axios` malware event during the course.

4. **Pull Requests:**
   - [#596](https://github.com/bounswe/bounswe2026group1/pull/596): **[Web]** Collaborative measurement editing – `measurementsOnly` mode; any auth'd user can correct slope/width/height
   - [#584](https://github.com/bounswe/bounswe2026group1/pull/584): **[Web]** Auth panel redesign, location button fix, navbar cleanup, measurement stepper polish - Fixes #585, #566
   - [#532](https://github.com/bounswe/bounswe2026group1/pull/532): **[Web]** Add password toggle and email validation to Login/Signup - Fixes #531
   - [#481](https://github.com/bounswe/bounswe2026group1/pull/481): **[Web]** Persist map center + zoom in `sessionStorage`; restore on back-navigation - Fixes #480
   - [#465](https://github.com/bounswe/bounswe2026group1/pull/465): **[Web]** Read-only public profile page at `/profile/:userId` + username display fix in report panel - Fixes #463
   - [#451](https://github.com/bounswe/bounswe2026group1/pull/451): **[Web]** Real-time notification system: SSE, bell badge, dropdown, mark-as-read, follow-updates button - Closes #259
   - [#426](https://github.com/bounswe/bounswe2026group1/pull/426): **[Web]** Fix Flow UI in Report Detail Panel
   - [#340](https://github.com/bounswe/bounswe2026group1/pull/340): **[Web]** Fix non-functional Disagree button; standardize Community Consensus component - Fixes #338
   - [#336](https://github.com/bounswe/bounswe2026group1/pull/336): **[Frontend]** Replace "Other" report tag with "Ramp Available" (new icon + green color) - Fixes #337
   - [#275](https://github.com/bounswe/bounswe2026group1/pull/275): **[Web]** SSE client with exponential-backoff reconnect + TanStack Query cache sync for live updates - Fixes #252
   - [#263](https://github.com/bounswe/bounswe2026group1/pull/263): **[Web]** Mirror mobile report-tag icon/color system (`reportTagConfig.js`) across markers, ReportPanel, CreateReportPanel - Fixes #261
   - [#197](https://github.com/bounswe/bounswe2026group1/pull/197): **[Web]** Fix vote button cross-report state leak and inverted toggle - Fixes #196
   - [#159](https://github.com/bounswe/bounswe2026group1/pull/159): **[Web]** Navbar + Leaflet/OpenStreetMap integration; custom markers by report type - Fixes #116
   - [#138](https://github.com/bounswe/bounswe2026group1/pull/138): **[DevOps]** Proactive npm dependency protection (`min-release-age=7`, locked semver) - Closes #137
   - [#134](https://github.com/bounswe/bounswe2026group1/pull/134): **[Web]** Comment out stale Google/Apple auth tests failing CI - Fixes #133
   - [#132](https://github.com/bounswe/bounswe2026group1/pull/132): **[DevOps]** Mobile (Flutter) CI workflow for PRs - Fixes #125
   - [#131](https://github.com/bounswe/bounswe2026group1/pull/131): **[DevOps]** Web (React) CI workflow for PRs - Fixes #126
   - [#121](https://github.com/bounswe/bounswe2026group1/pull/121): **[DevOps]** Fix datasource initialization order (`relation "registered_users" does not exist`) - Fixes #120
   - [#117](https://github.com/bounswe/bounswe2026group1/pull/117): **[Web]** Connect Login/Signup to backend API; AuthContext, authService, comprehensive auth tests - Fixes #106
   - [#99](https://github.com/bounswe/bounswe2026group1/pull/99): **[Frontend]** Implement authentication screens (Login, Signup) with Vitest + Testing Library setup - Fixes #88

5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. **Claude Code** – PR Reviews (~40% of sessions): The most frequent use — reviewing 20+ team pull requests, identifying bugs, suggesting manual test flows, and deciding merge order for chained PRs.
      2. **Claude Code** – Feature Implementation (~25%): Implementing new frontend features end-to-end: notification system, view-other-user's-profile, full report editing (owner vs. non-owner flows), password toggle/email validation on auth pages, and auth page visual redesign.
      3. **Claude Code** – Bug Fixing & Debugging (~15%): Docker/backend startup failures, admin delete endpoint errors, map location button, git merge conflicts, failing CI tests, and backend log analysis.
      4. **Claude Code** – Test Coverage (~10%): Setting up coverage tooling, writing critical tests, and driving frontend coverage from ~75% toward the 85% target.
      5. **Claude Code** – Git & GitHub Workflow (~5%): Opening GitHub issues using templates, creating PRs, and resolving merge conflicts.
      6. **Claude Code** – Final Deliverables (~5%): Generating test reports (HTML/XML) for all three platforms, writing individual contributions section of the final milestone document.
   2. **Prompts:** [prompt log](https://github.com/bounswe/bounswe2026group1/wiki/Yeldos-Urashev-%E2%80%90-AI-Logs)

6. **Individual Testing Efforts:**
   1. Vitest + Testing Library setup; Login/Signup component tests, [`270e6ff`](https://github.com/bounswe/bounswe2026group1/commit/270e6ff): Bootstrapped the entire frontend test infrastructure; first test suite covering Login and Signup render + interaction
   2. Auth service unit tests and Login/Signup integration tests, [`52119b7`](https://github.com/bounswe/bounswe2026group1/commit/52119b7): Unit tests for `authService` API calls; integration tests for loading states using never-resolving promises
   3. SSE sync, routing preferences, and admin page tests, [`47e9046`](https://github.com/bounswe/bounswe2026group1/commit/47e9046): Covered `useSseSync` hook, routing-preferences section, and Admin dashboard pages (Comments, Reports, Users)
   4. Comprehensive component test suite (8 components), [`41d694c`](https://github.com/bounswe/bounswe2026group1/commit/41d694c): Added tests for `AvatarUploader`, `CreateFixRequestPanel`, `MapSearchBar`, `NotificationDropdown`, `Feed`, `AdminCommentsPage`, `AdminReportsPage`, `AdminUsersPage`
   5. File upload edge-case tests, [`9db7f81`](https://github.com/bounswe/bounswe2026group1/commit/9db7f81): Tests for invalid file types and file-size-limit-exceeded scenarios in the upload component
   6. ContributeMeasurementsPanel tests, [`d0af244`](https://github.com/bounswe/bounswe2026group1/commit/d0af244): Tests for the new panel that lets users submit missing accessibility measurements

7. **Additional Information:**
   - Initiated the project's frontend from scratch (PR [#99](https://github.com/bounswe/bounswe2026group1/pull/99)), establishing the folder structure, routing conventions, and test setup that all subsequent frontend contributors built on.
   - Sole author of both CI workflows ([#131](https://github.com/bounswe/bounswe2026group1/pull/131), [#132](https://github.com/bounswe/bounswe2026group1/pull/132)), which prevented broken code from merging into `main` throughout the project.
   - Responded to a live supply-chain security incident during the course (axios malware) by immediately shipping a protective npm policy ([#138](https://github.com/bounswe/bounswe2026group1/pull/138)).

### Mustafa Aytekin (Frontend / Backend)

**Responsibilities:** On the React (Vite) web client, primary owner of the design system (M3 tokens, three-mode theme, the dark-mode polish PRs) and full-stack feature delivery this milestone: User search, self-delete + anonymization, location-label reverse geocoding, MP4/MOV video uploads, EN/TR i18n consolidation, voice-command accessibility mode, advanced map filter sidebar, close-button standardization across 8+ surfaces. Also reviewed teammates' web pull requests. Introduced the `feature/language` long-running integration-branch pattern to consolidate the ten-PR i18n stack into one PR.

**Main Contributions:** Three-mode dark/light theme system (#285) and the dark-mode polish PRs that followed (#615 + 8 follow-up PRs); account self-delete with full backend anonymization; location-label reverse geocoding via Nominatim with graceful degradation; user-search by name or email mounted as a navbar dropdown; MP4/MOV video uploads in CreateReportPanel; advanced map filter sidebar with nested category and issue toggles; close-button red-tint standardization across 8+ surfaces. Voice-command accessibility mode and the EN/TR i18n consolidation were also implemented end-to-end and are open at submission as PRs #617 and #583. **48 merged PRs, 2 open, ~13 PR reviews this milestone.**

**Significant Issues (Top 3 per category):**

**Code-Related:**
- [#612](https://github.com/bounswe/bounswe2026group1/issues/612): Card elevation broken in dark mode : `surface-container-lowest` was darker than `background`, inverting the M3 hierarchy across Leaderboard, Profile, UserProfile, UserSearch, Feed, MyReports, RoutingPrefs, and Notifications. Resolved in [PR #615](https://github.com/bounswe/bounswe2026group1/pull/615) by elevating callers one step. The elevation hierarchy (`background → surface-container-lowest → low → container → high → highest`) was written into the PR description so the follow-up polish PRs (#587, #620, #627, #629, #637) could point to the same rule.
- [#594](https://github.com/bounswe/bounswe2026group1/issues/594)Account self-delete with anonymization : Backend `DELETE /api/users/me` scrubs name / email / password / bio in place and bans the row while preserving attached reports / comments / votes; frontend Danger Zone with confirmation modal. The anonymization helper was designed to be reusable by admin-delete. Resolved in [PR #598](https://github.com/bounswe/bounswe2026group1/pull/598) (backend), [#610](https://github.com/bounswe/bounswe2026group1/pull/610) (bio + avatar clear), and [#608](https://github.com/bounswe/bounswe2026group1/pull/608) (web Danger Zone).
- [#621 / #622](https://github.com/bounswe/bounswe2026group1/issues/621): Reports displayed raw `41.0825, 29.0420` coordinates instead of human-readable place names. Resolved in [PR #623](https://github.com/bounswe/bounswe2026group1/pull/623) by integrating Nominatim reverse geocoding at create time with the required User-Agent and a 3s timeout fallback, persisting a `locationLabel` column; frontend `mapReport` prefers the persisted label and falls back to rounded coords on legacy rows.

**Non-Code-Related:**
- [#624](https://github.com/bounswe/bounswe2026group1/issues/624): Dark-mode design audit on Profile edit controls and Create-custom-preset modal — identified that #612's elevation bump left input boxes invisible against their new parent surface, and that `CustomPresetEditorModal.jsx:155` still hardcoded `bg-white`. Combined into one issue with file:line refs; resolved in [PR #627](https://github.com/bounswe/bounswe2026group1/pull/627).
- [#636]: Dark-mode polish for My Reports row cards + detail-modal chip elevation, following the broader dark-mode pass. Resolved in [PR #637](https://github.com/bounswe/bounswe2026group1/pull/637).
- [#628](https://github.com/bounswe/bounswe2026group1/issues/628): Onboarding bullets visual inconsistency — bullets rendered without their parent card surface, breaking the tutorial's elevation hierarchy. Resolved in [PR #629](https://github.com/bounswe/bounswe2026group1/pull/629).

**Pull Requests:** (50 total — 48 merged, 2 open at submission)

**Open at submission:**
- [#583](https://github.com/bounswe/bounswe2026group1/pull/583) **(open)**: `[Web][Backend]` EN/TR i18n (consolidated) — backend language-preference column + `MessageSource`-based localized error responses; full web translation sweep across every page and component. Consolidates ten contributing PRs (#533, #534, #547, #549, #551, #556, #558, #561, #563, #575).
  - **Conflict resolution:** every parent rebase cascaded conflicts up the stack. Resolved by introducing the `feature/language` long-running integration branch, rebasing each leaf onto the new tip, and retargeting all PRs to that branch — converted ~30 pairwise rebases into one consolidated review surface.
- [#617](https://github.com/bounswe/bounswe2026group1/pull/617) **(open)**: `[Web][Backend]` Voice command accessibility mode (closes #287, #286) — Web Speech API integration, deterministic command parser, navbar mic toggle with ARIA live region, backend `voiceCommandsEnabled` preference + `PATCH /api/users/me/voice-commands` endpoint, opt-in toggle on `/profile`.
  - **Conflict resolution:** rebased on `main` after #615's dark-mode polish landed; kept the bumped elevation tokens and re-applied the Accessibility section on top.

**Dark / light theme system + systemic dark-mode polish (10 PRs):**
- [#285](https://github.com/bounswe/bounswe2026group1/pull/285): Dark/Light Mode With Theme Toggle — foundational three-mode (system/light/dark) theme aligned with mobile, dark map tiles wired through MapTiler. The base layer every subsequent dark-mode polish PR sat on top of.
- [#615](https://github.com/bounswe/bounswe2026group1/pull/615): Dark-mode polish — elevate cards, fix medal chips, rank banner, feed chips across 8 surfaces (closes #612).
- [#477](https://github.com/bounswe/bounswe2026group1/pull/477): Theme `/profile` and My Reports for Dark Mode.
- [#479](https://github.com/bounswe/bounswe2026group1/pull/479): Theme Notification Dropdown for Dark Mode.
- [#507](https://github.com/bounswe/bounswe2026group1/pull/507): Fix routing preferences cards in dark mode.
- [#587](https://github.com/bounswe/bounswe2026group1/pull/587): Theme polish — UserProfile cards + notification dropdown surface consistency.
- [#620](https://github.com/bounswe/bounswe2026group1/pull/620): CreateReportPanel — replace inline hex colors with theme tokens (closes #619).
- [#627](https://github.com/bounswe/bounswe2026group1/pull/627): Dark-mode polish — About edit boxes + Create-custom-preset modal panel (closes #624).
- [#629](https://github.com/bounswe/bounswe2026group1/pull/629): Onboarding bullets — wrap in elevated card (closes #628).
- [#637](https://github.com/bounswe/bounswe2026group1/pull/637): Dark-mode polish — My Reports row cards + detail-modal chip elevation (closes #636).

**Full-stack features (6 PRs):**
- [#623](https://github.com/bounswe/bounswe2026group1/pull/623): `[Web][Backend]` Reverse-geocode + persist `locationLabel` on reports — Nominatim integration with User-Agent + 3s timeout + best-effort failure mode (Nominatim outage → label stays null → report still creates); web Feed cards and ReportPanel show place names instead of coordinates.
- [#504](https://github.com/bounswe/bounswe2026group1/pull/504): `[Web][Backend]` User search by name or email (closes #307, #501) — backend pagination + search service, web `UserSearchPanel` mounted as navbar dropdown so search is one click away from anywhere.
- [#500](https://github.com/bounswe/bounswe2026group1/pull/500): `[Web][Backend]` MP4/MOV video uploads in CreateReportPanel — backend content-type validation + S3 path, web preview and validation.
- [#598](https://github.com/bounswe/bounswe2026group1/pull/598) + [#610](https://github.com/bounswe/bounswe2026group1/pull/610) + [#608](https://github.com/bounswe/bounswe2026group1/pull/608): Account self-delete + anonymization (Req 1.1.1.2.12) — backend `DELETE /api/users/me` with in-place PII scrub, bio + avatar S3 clear with failure tolerance, web Danger Zone with confirmation flow. Anonymization helper designed to be reusable by admin-delete.

**i18n stack (10 contributing PRs, consolidated into #583):**
- [#533](https://github.com/bounswe/bounswe2026group1/pull/533): `[Backend]` User language preference endpoint (closes #505).
- [#534](https://github.com/bounswe/bounswe2026group1/pull/534): `[Web]` Language switcher (EN/TR) + react-i18next infrastructure (closes #292).
- [#547](https://github.com/bounswe/bounswe2026group1/pull/547): Translate password rule labels on signup (closes #546).
- [#549](https://github.com/bounswe/bounswe2026group1/pull/549): Translate FeedLocationPickerModal (closes #548).
- [#551](https://github.com/bounswe/bounswe2026group1/pull/551): Translate CreateFixRequestPanel (closes #550).
- [#556](https://github.com/bounswe/bounswe2026group1/pull/556): Translate measurement descriptions in ObjectTutorialModal (closes #553).
- [#558](https://github.com/bounswe/bounswe2026group1/pull/558): Translate last hardcoded toast message (closes #557).
- [#561](https://github.com/bounswe/bounswe2026group1/pull/561): `[Backend]` Localize validation + error messages (EN/TR) (closes #560).
- [#563](https://github.com/bounswe/bounswe2026group1/pull/563): Send Accept-Language header so backend can localize errors (closes #562).
- [#575](https://github.com/bounswe/bounswe2026group1/pull/575): Translate remaining hardcoded strings — Route, Report, CreateFix, Preset editor, Routing prefs, Avatar (closes #574).

**Reports, map, create flow (10 PRs):**
- [#473](https://github.com/bounswe/bounswe2026group1/pull/473): Map filter sidebar with nested category and issue toggles.
- [#484](https://github.com/bounswe/bounswe2026group1/pull/484): Contextual "How to Measure" tutorial modal in CreateReportPanel (closes #483).
- [#493](https://github.com/bounswe/bounswe2026group1/pull/493): Colour map markers by report type, fade unverified.
- [#498](https://github.com/bounswe/bounswe2026group1/pull/498): Show place name in CreateReportPanel after dropping a pin.
- [#467](https://github.com/bounswe/bounswe2026group1/pull/467): Delete from ReportPanel + Admin Edit/Delete gating (closes #431).
- [#466](https://github.com/bounswe/bounswe2026group1/pull/466): Profile "routes planned" counter never incremented (closes #462) — diagnosed compound bug (`Home.jsx`'s `fetchRoutes()` missing the `Authorization` header, plus no TanStack Query invalidation of `currentUserKey`); 237/237 frontend tests passing on fix branch.
- [#470](https://github.com/bounswe/bounswe2026group1/pull/470): Make toasts more visible.
- [#523](https://github.com/bounswe/bounswe2026group1/pull/523): Show error toast when report submission fails (closes #522).
- [#567](https://github.com/bounswe/bounswe2026group1/pull/567): My-location button always pan and surface geolocation errors (closes #566).
- [#565](https://github.com/bounswe/bounswe2026group1/pull/565): Close (X) buttons high-contrast and consistent across 8+ surfaces (closes #564) — `bg-error/10 text-error hover:bg-error/20` standardized as the destructive-action affordance.

**Auth, signup, login polish (6 PRs):**
- [#378](https://github.com/bounswe/bounswe2026group1/pull/378): Implement descriptive password validation error messages (closes #377).
- [#486](https://github.com/bounswe/bounswe2026group1/pull/486): Sign Up pill contrast and Log In spacing.
- [#490](https://github.com/bounswe/bounswe2026group1/pull/490): Don't flash signup password rules red on first keystroke.
- [#519](https://github.com/bounswe/bounswe2026group1/pull/519): Sign-up password warnings only turn red on submit attempt (closes #518).
- [#521](https://github.com/bounswe/bounswe2026group1/pull/521): Stabilise hero image and spacing across login/signup transition (closes #520).
- [#517](https://github.com/bounswe/bounswe2026group1/pull/517): Fix Filter button flicker on second click (closes #516).

**Onboarding, chrome, responsive, infra (6 PRs):**
- [#361](https://github.com/bounswe/bounswe2026group1/pull/361): Implement Mobile Bottom Sheet for Viewing Report Panel.
- [#379](https://github.com/bounswe/bounswe2026group1/pull/379): Implement Responsive Design for Mobile Browsers.
- [#348](https://github.com/bounswe/bounswe2026group1/pull/348): Optimize Logo and Optical Alignment.
- [#475](https://github.com/bounswe/bounswe2026group1/pull/475): Make Navbar Logo a Home Link.
- [#578](https://github.com/bounswe/bounswe2026group1/pull/578): Align onboarding tutorial close button with unified panel style (closes #576).
- [#460](https://github.com/bounswe/bounswe2026group1/pull/460): Pass MapTiler key to frontend build — production tiles loaded with key, no more 401 on `mapcess.live`.

**AI Transparency & Documentation:**

Tool summary: Claude Code (Anthropic CLI, model Claude Opus, max mode): Code generation (component scaffolding, hooks, services, controllers), debugging (Spring Boot 4 / Jackson 3 regressions, Mockito injection issues, Docker port collisions, the `401 WWW-Authenticate: Basic` port-hijack diagnosis), independent UI / code auditing (the dark-mode + hardcoded-color sweeps that became #612 and #624), git-workflow planning (the `feature/language` integration-branch strategy), conflict resolution and PR / issue body drafting against the team template. Claude Code had read-write access to the local working tree; every change it produced was reviewed locally and validated via `npm run test:run` / `./mvnw test` before commit, and issue / PR bodies were copy-pasted into GitHub by hand. 

Prompts: [Mustafa Aytekin — AI Usage](https://github.com/bounswe/bounswe2026group1/wiki/Mustafa-Aytekin-AI-Usage)

**Individual Testing Efforts:**(Nominatim outage → label stays null → report still creates).
- `ReportServiceTest` mock NominatimReverseGeocoder, commit `8d3338b`: covers the new reverse-geocoding dependency injected into `ReportService` after #623. Mockito's default null is exactly what the service is designed to tolerate (Nominatim outage → label stays null → report still creates).
- `RegisteredUserServiceTest` anonymization paths, commit `2b6e35e`: bio + avatar URL clear, the no-avatar skip path, and S3 deletion-failure tolerance during anonymization (#609).
- `RegisteredUserServiceTest` / controller self-delete, commit `73dbcac`: self-delete service paths and controller integration for `DELETE /api/users/me` (#594).
- `CreateReportPanel.test.jsx` error toast, commit `c7d20c9`: `onError` invocation when report submission fails (#522).
- `ReportPanel.test.jsx` media rendering, commit `895064c`: image vs. video rendering paths after MP4/MOV support (#239).
- `Signup.test.jsx` password validation, commit `0c64220`: field-switch behavior and submit-attempt validation paths (#518).
- `useUserSearch.test.jsx`, commit `03d4687`: debounce timing and authentication gating on the user-search hook (#307).
- `userService.test.js` searchUsers URL composition, commit `de56cec`: query parameter encoding and URL construction (#307).
- `RegisteredUserServiceTest` searchUsers, commit `6956002`: searchUsers service-layer paths and pagination (#501).
- `S3MediaServiceTest` MOV upload, commit `fa2f7ae`: MOV content-type upload path after #500.
- `Signup.test.jsx` neutral-then-red, commit `3ccbfab`: asserts neutral state while typing, red state after blur, for the password-rule indicators.

**Additional Information:**
- The UI / design issues I opened this milestone followed the team template strictly — file:line refs, scope, acceptance criteria, test plan — which kept the resulting PRs small and same-day mergeable.
- Introduced the `feature/language` long-running integration-branch pattern for the i18n rollout. Converted a cascading ten-PR rebase chain into one PR (#583).
- Documented the M3 elevation hierarchy (`background → surface-container-lowest → low → container → high → highest`) inside PR descriptions during the dark-mode polish pass, so each follow-up PR could point to the same written rule when bumping a surface.



---

## 6. Final Software Release & Setup

- **Release Tag:** `final-milestone`
- **Live Deployment:** www.mapcess.live
- **README Instructions:** https://github.com/bounswe/bounswe2026group1/blob/main/README.md
- **Docker Setup:** https://github.com/bounswe/bounswe2026group1/blob/main/docker-compose.local.yml
- **Mobile APK:** https://github.com/bounswe/bounswe2026group1/releases/tag/final-milestone