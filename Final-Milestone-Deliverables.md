# Final Milestone Report - Mapcess

**Group Number:** 1

## 1. Meeting Notes

- **Meeting Notes:** [Link to meeting notes]

---

## 2. Project Documentation

- **Final SRS:** [Link to SRS]
- **Final Design:** [Link to UML Diagrams]
- **Deployed Web App:** [Link]
- **Mobile Release:** [Link to GitHub Release with .apk]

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
| [Name]      | [Summary]               | [Link [#1 (closed)]], [Link [#2 (closed)]] |
| [Name]      | [Summary]               | [Link [#1 (closed)]], [Link [#2 (closed)]] |

### 4.2 Status of Requirements

- **Completed:** [List Requirement IDs]
- **In Progress:** [List Requirement IDs]
- **Not Started:** [List Requirement IDs]

### 4.3 API Endpoints

**API Documentation**

- [Link to your live API documentation]

**Sample Usage Scenarios**

**Scenario 1: [Name of Scenario]**

- **Endpoint:** `[METHOD] /api/path`

- **Scenario Description:** [Description]

- **The Request:**

  ```bash
  curl -X POST "https://api.example.com/path" \
    -H "Authorization: Bearer token" \
    -H "Content-Type: application/json" \
    -d '{
      "field": "value"
    }'
  ```

- **The Response:**

  ```json
  {
    "field": "value"
  }
  ```

**Scenario 2: [Name of Scenario]**

- **Endpoint:** `[METHOD] /api/path`

- **Scenario Description:** [Description]

- **The Request:**

  ```bash
  curl -X POST "https://api.example.com/path" \
    -H "Authorization: Bearer token" \
    -H "Content-Type: application/json" \
    -d '{
      "field": "value"
    }'
  ```

- **The Response:**

  ```json
  {
    "field": "value"
  }
  ```

**Scenario 3: [Name of Scenario]**

- **Endpoint:** `[METHOD] /api/path`

- **Scenario Description:** [Description]

- **The Request:**

  ```bash
  curl -X POST "https://api.example.com/path" \
    -H "Authorization: Bearer token" \
    -H "Content-Type: application/json" \
    -d '{
      "field": "value"
    }'
  ```

- **The Response:**

  ```json
  {
    "field": "value"
  }
  ```

### 4.4 User Interface / User Experience

**Artifacts**

- **Link to Frontend Code:** [Link]
- **Screenshots:**
  - [Link] & [Description]
  - [Link] & [Description]

### 4.5 Utilized Standards

**Compliance Summary**

-

**Deep Dive**

Standard:

- Evidence:
- Reasoning:

### 4.6 Testing & Quality Assurance

**Test Execution Reports**

- **Backend API:** [Link to HTML Report] | [Link to XML]
- **Web App:** [Link to HTML Report] | [Link to XML]
- **Mobile App:** [Link to HTML Report] | [Link to XML]

**New Test Evidence**

- **Integration Tests:** [Link to source code]
- **End-to-end (E2E) Tests:** [Link to source code]
- **UI/UX Tests:** [Link to source code]

**Impact Analysis**

- **Coverage:**
- **Bug Detection:**
  1.
  2.
- **Readiness:**

### 4.7 Demo Reflections & Notes

**Notes Taken During the Demo**

[link to wiki page containing notes]

**Reflections**

[link to wiki page containing reflections]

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

---

## 6. Final Software Release & Setup

- **Release Tag:** `final-milestone`
- **Live Deployment:** [URL]
- **README Instructions:** [Link to README.md]
- **Docker Setup:** [Link to docker-compose.yml]
- **Mobile APK:** [Link to release asset]