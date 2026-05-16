 ## 4.4 User Interface / User Experience

  ### Artifacts

  - **Link to Frontend Code (Web):** https://github.com/bounswe/bounswe2026group1/tree/main/frontend/src
  - **Link to Frontend Code (Mobile):** https://github.com/bounswe/bounswe2026group1/tree/main/mobile/lib

  ### Screenshots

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

## 4.5 Utilized Standards

### Compliance Summary

- **GeoJSON (RFC 7946)** — IETF standard for geospatial coordinate encoding, adopted across backend, web, and mobile.
- **Schema.org + JSON-LD 1.1** — W3C Recommendation (July 2020) for semantic structured data, embedded in backend annotation responses and React report pages.
- **OpenAPI 3.0** — OpenAPI Initiative specification for REST API documentation, enforced via springdoc-openapi throughout the Spring Boot backend.
- **W3C Web Annotation Data Model** — W3C Recommendation (February 2017) for structured comment semantics, implemented in the backend comment endpoints.
- **W3C WCAG 2.1** — W3C Recommendation (June 2018) for UI accessibility, addressed through the onboarding tutorial system on both web and mobile.

---

### Deep Dive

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
