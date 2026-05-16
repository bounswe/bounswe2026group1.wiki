 ### 4.4 User Interface / User Experience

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
