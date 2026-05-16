## Burak Altunay — AI Usage Log (Claude, claude.ai)

---

### Session 1 — Getting the Feed Endpoint Off the Ground
**Tool:** Claude (claude.ai)
**Related Issues/PRs:** #319, #415

I needed to expose the existing reports as a paginated feed and wasn't sure about the cleanest way to wire it up in Spring Boot without duplicating the existing Report model.

1. We already have a `Report` entity and response structure — what's the least invasive way to expose it as a `GET /reports/feed` endpoint with pagination and `created_at` desc sorting?
2. What's the difference between `Pageable` and cursor-based pagination here, and which one makes more sense for a feed that mobile will also consume?
3. How do I make sure the response includes nested fields like media, tags, user, and interactions without N+1 queries blowing up performance?

---

### Session 2 — PostGIS Integration: More Painful Than Expected
**Tool:** Claude (claude.ai)
**Related Issues/PRs:** #398, #415

Replacing the in-memory Euclidean distance calculation with actual PostGIS queries turned out to be the most time-consuming part of this milestone. I had to update the entity, configure Hibernate Spatial, and rewrite the repository query from scratch.

1. How do I add Hibernate Spatial to a Spring Boot project and update my `Location` entity to use a `Point` geometry type?
2. I'm getting a `Could not determine recommended JdbcType for ...Point` error — what's wrong with my entity mapping?
3. Write a `ReportRepositoryImpl` method that uses `ST_DWithin` to filter reports within a radius, and `ST_Distance` to sort by proximity. The radius comes in as kilometers but PostGIS geography expects meters.
4. How do I make sure `ST_Distance` sorts correctly and doesn't conflict with the existing `created_at` sort when coordinates aren't provided?

---

### Session 3 — Making the Radius Dynamic
**Tool:** Claude (claude.ai)
**Related Issues/PRs:** #429, #454

After the 1km hardcoded radius was flagged in review, I needed to thread a new parameter through four layers — query object, service, repository interface, and impl — without breaking the existing logic.

1. How do I add an optional `Double radiusInKm` to `ReportFeedQuery` and safely default it to `1.0` if null in the service layer?
2. What's the cleanest way to update the `findFeedWithinRadius` method signature in both `ReportRepositoryCustom` and `ReportRepositoryImpl` without touching unrelated logic?
3. I want to verify via Swagger that the radius actually scales results — what's a good manual test setup for this?

---

### Session 4 — Routing Bug: `hasObstacles` Always False
**Tool:** Claude (claude.ai)
**Related Issues/PRs:** #630, #631

A teammate reported that authenticated users with default settings were only seeing the Fastest Route and `hasObstacles` was always false. I traced it to a branching issue in the routing service but needed help reasoning through the fix without breaking the explicit opt-out behavior for `CUSTOM` preset users.

1. Here's my routing service logic — can you help me identify where the `NONE` + empty constraints case falls through without hitting the obstacle check?
2. How do I differentiate between a user who genuinely hasn't set preferences yet (`NONE` + empty) versus one who has explicitly opted out (`CUSTOM` + zero rules)?
3. Write a unit test that covers the fallback-to-anonymous behavior for the `NONE` case, and a separate one that confirms `CUSTOM` + zero rules still skips obstacles.

---

### Session 5 — Backend Test Suite from Zero
**Tool:** Claude (claude.ai)
**Related Issues/PRs:** #146, #570

The backend had almost no tests going into this milestone. I had to set up the entire testing infrastructure — JUnit 5, Mockito, MockMvc, H2 — and write meaningful coverage across services, controllers, and repositories.

1. Generate unit test skeletons for my main service classes. I want Mockito mocks for the repository layer so I'm not touching the real DB.
2. How do I write a MockMvc integration test for a controller endpoint that requires JWT authentication?
3. `@DataJpaTest` keeps trying to load the full application context — how do I configure it to use H2 and only load the JPA slice?
4. How do I configure the Surefire and Jacoco plugins to produce test reports on `./mvnw test`? I've never set those up before.

---

### Session 6 — Building the Interactive Spatial Feed on Web
**Tool:** Claude (claude.ai)
**Related Issues/PRs:** #320, #496

This was the biggest frontend task I've done. The feed had a "Coming Soon" placeholder and I had to replace it with a fully working map-integrated experience from scratch.

1. How do I auto-prompt for geolocation on component mount in React, and what should the UI look like if the user denies permission?
2. I want the map pin to stay fixed in the center of the screen while the map pans underneath for precise location picking — is this possible with Leaflet and how?
3. How do I implement infinite scroll with React Query when the API uses page-based pagination? I don't want to refetch everything on each scroll.
4. When a report card is clicked, I need the UI to transition to a split view — map on the left panned to that report's coordinates, detail panel on the right. What's the cleanest state management approach here?
5. I want to reuse the existing icon-based filter toggles from the report creation form for the "Report Type" and "Environment" filters. How do I extract them into a shared component without breaking the original form?

---

### Session 7 — Pushing Web Coverage from 65% to 91%
**Tool:** Claude (claude.ai)
**Related Issues/PRs:** #147, #568, #648, #654

Coverage was at 65% and we needed 85%. I used Claude to figure out where the gaps were and to write the tests I was missing, especially for utils, custom hooks, and the OverpassApiClient which was sitting at 5.8%.

1. My Jest/Istanbul report shows utils at 20%, custom hooks at 1%, OverpassApiClient at 5.8%. In what order should I tackle these to get to 85% fastest?
2. How do I write unit tests for custom React hooks using React Testing Library's `renderHook`?
3. How do I mock `OverpassApiClient` with MSW so I can test loading, success, and error states without hitting the real API?
4. I still have 8 components with 0% coverage. Write minimal but meaningful tests for each — I don't want to bloat the test suite with trivial snapshots.

---

### Session 8 — UI Cleanup: Removing Stale Elements
**Tool:** Claude (claude.ai)
**Related Issues/PRs:** #635, #638, #641, #642

Small but necessary cleanup tasks. Nothing technically complex, but I wanted to make sure removing elements didn't silently break layouts or tests.

1. What's the safest way to remove a flexbox child element in React without leaving awkward gaps in the parent layout?
2. I need to remove the "Forgot password?" link from both the React login page and the Flutter login screen — can you show me the exact lines to touch in both?
3. After removing the "Within 500m of your location" label from the home screen, how do I quickly verify nothing shifted visually without running a full Storybook test?