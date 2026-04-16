# Use of Standards

This document identifies the web and data standards adopted by **Mapcess** — an accessibility-focused crowdsourced mapping platform — and explains why each was chosen and how it will be integrated into the system.

---

## Summary Table

| Standard | Authority | Domain | Integration Layer |
|---|---|---|---|
| [GeoJSON — RFC 7946](#1-geojson--rfc-7946) | IETF | Geospatial coordinate encoding | Backend REST API, frontend map rendering |
| [Schema.org + JSON-LD](#2-schemaorg--json-ld) | W3C / schema.org | Semantic data description | Backend API responses, frontend `<head>` |
| [OpenAPI 3.0](#3-openapi-30) | OpenAPI Initiative | REST API documentation | Spring Boot (springdoc-openapi) |
| [W3C WCAG 2.1](#4-w3c-wcag-21) | W3C | UI accessibility compliance | React frontend, Flutter mobile |
| [W3C Web Annotation Data Model](#5-w3c-web-annotation-data-model) | W3C | Comment/annotation semantics | Backend Comment API + DTOs |
| [OGC API — Features](#6-ogc-api--features) | OGC | Standardised geospatial query interface | Backend report query endpoint |

---

## 1. GeoJSON — RFC 7946

**Specification:** [IETF RFC 7946](https://www.rfc-editor.org/rfc/rfc7946)

### Which standard?

GeoJSON, as defined in IETF RFC 7946 (August 2016). It specifies a JSON encoding for geographic data structures including `Point`, `LineString`, `Polygon`, `Feature`, and `FeatureCollection` geometry types.

### Why was it chosen?

Every core Mapcess entity — `Report`, `RampReport`, `Route` — carries geographic coordinates. Currently these are expressed as flat numeric fields (`latitude`, `longitude`, `entryLatitude`, `entryLongitude`) scattered across multiple DTOs. This representation has several problems:

- It is not interoperable with GIS clients, map tile servers, or data-export pipelines without custom translation.
- Open Route Service (ORS), the routing backend, already communicates natively in GeoJSON. The current code re-encodes the ORS `LineString` geometry into a proprietary encoded polyline string, then decodes it again on both the React and Flutter clients using hand-written decoders (`decodePolyline` in `Home.jsx`, custom logic in `api_service.dart`).
- The `GET /api/reports` list response is not usable as direct input to any standard mapping tool.

Leaflet (used in the React frontend) and `flutter_map` (used in the Flutter client) both accept GeoJSON natively. Adopting RFC 7946 removes three custom serialisation paths and aligns the project with the de-facto standard for geographic web APIs.

### How will it be integrated?

**Backend — `ReportResponse.java` and `RampReportResponse.java`**

Add a `geometry` field serialised as a GeoJSON `Feature`:

```json
{
  "type": "Feature",
  "geometry": { "type": "Point", "coordinates": [29.0505, 41.0683] },
  "properties": { "reportId": 42, "tag": "MISSING_RAMP", "status": "VERIFIED" }
}
```

For `RampReport`, the entry and exit points become a `LineString`:

```json
{
  "type": "LineString",
  "coordinates": [[entryLon, entryLat], [exitLon, exitLat]]
}
```

**Backend — `RouteResponse.java` and `OrsRoutingClient.java`**

Replace the encoded polyline `geometry` string in `RouteResponse` with a GeoJSON `LineString`. `OrsRoutingClient` already reads the ORS `geometry` JSON node; instead of re-serialising it to a string, carry the typed geometry through to `RoutingDirectionsResult` and expose it directly.

**Backend — report list endpoint**

Add `GET /api/reports/geojson` (or respond to `Accept: application/geo+json`) returning a GeoJSON `FeatureCollection` wrapper around all report features.

**Frontend — `Home.jsx`**

Remove the custom `decodePolyline()` function. Render route geometry using Leaflet's `L.geoJSON()` directly. Update the `mapReport()` adapter in `reportService.js` to read `geometry.coordinates` instead of flat `latitude`/`longitude` fields.

**Flutter — `report_model.dart` and `api_service.dart`**

Update `ReportModel.fromJson()` to read `json['geometry']['coordinates'][1]` (latitude) and `[0]` (longitude). Update `getRoutes()` in `api_service.dart` to parse `LineString.coordinates` arrays for route polylines.

---

## 2. Schema.org + JSON-LD

**Specifications:** [Schema.org](https://schema.org) · [JSON-LD 1.1 — W3C Recommendation](https://www.w3.org/TR/json-ld11/)

### Which standard?

Schema.org is a structured-data vocabulary maintained by Google, Microsoft, Yahoo, and Yandex. JSON-LD (W3C Recommendation, July 2020) is its preferred serialisation, embedding a `@context` declaration inside standard JSON. Together they form the dominant standard for semantic markup on the web.

Relevant Schema.org types for Mapcess:

| Schema.org Type / Property | Maps to |
|---|---|
| [`schema:Place`](https://schema.org/Place) | Report location |
| [`schema:GeoCoordinates`](https://schema.org/GeoCoordinates) | Latitude / longitude pairs |
| [`schema:Report`](https://schema.org/Report) | Accessibility issue report |
| [`schema:Person`](https://schema.org/Person) | `RegisteredUser` |
| [`schema:Comment`](https://schema.org/Comment) | User comment on a report |
| [`schema:accessibilityHazard`](https://schema.org/accessibilityHazard) | Obstacle tags |
| [`schema:accessibilityFeature`](https://schema.org/accessibilityFeature) | Positive accessibility tags |

### Why was it chosen?

Mapcess reports describe real-world accessibility conditions at physical places. Without semantic annotation, the API returns plain JSON with application-specific field names (`tag`, `status`, `agrees`) that require consumers to learn the Mapcess schema. Adding JSON-LD makes report pages machine-readable by search engines and assistive technologies. This directly serves the mission: screen readers and accessibility overlays can surface `accessibilityHazard` and `accessibilityFeature` values to users with disabilities.

The `Tag` enum values map naturally onto Schema.org's accessibility vocabulary:

| Mapcess `Tag` | Schema.org property | Value |
|---|---|---|
| `MISSING_RAMP` | `accessibilityHazard` | `"noRamp"` |
| `BROKEN_ELEVATOR` | `accessibilityHazard` | `"brokenElevator"` |
| `NARROW_PASSAGE` | `accessibilityHazard` | `"narrowPassage"` |
| `WET_FLOOR` | `accessibilityHazard` | `"wetFloor"` |
| `CONSTRUCTION` | `accessibilityHazard` | `"constructionObstruction"` |
| `RAMP` | `accessibilityFeature` | `"ramp"` |
| `OTHER` | `accessibilityHazard` | `"unknown"` |

### How will it be integrated?

**Backend — `ReportController.java`**

Add a second `@GetMapping("/{id}")` that matches `produces = "application/ld+json"` and returns a JSON-LD decorated response:

```json
{
  "@context": "https://schema.org",
  "@type": "Report",
  "@id": "https://api.mapcess.live/api/reports/42",
  "name": "Missing Ramp",
  "description": "The ramp at the north entrance is absent.",
  "datePublished": "2026-04-15T14:30:00",
  "author": { "@type": "Person", "name": "User #7" },
  "locationCreated": {
    "@type": "Place",
    "geo": { "@type": "GeoCoordinates", "latitude": 41.0683, "longitude": 29.0505 }
  },
  "accessibilityHazard": "noRamp"
}
```

Spring's content negotiation dispatches based on the `Accept` header, keeping the existing JSON endpoint unchanged.

**Frontend — report detail view**

Inject a `<script type="application/ld+json">` block into `<head>` using a `useEffect` hook, enabling search-engine rich results without requiring changes to the REST client logic.

---

## 3. OpenAPI 3.0

**Specification:** [OpenAPI Specification 3.0](https://spec.openapis.org/oas/v3.0.3)

### Which standard?

OpenAPI Specification 3.0 (OAS 3.0), maintained by the OpenAPI Initiative under the Linux Foundation. It describes REST APIs in a machine-readable YAML or JSON document, enabling auto-generated interactive documentation, contract testing, and client code generation.

### Why was it chosen?

The project already declares `springdoc-openapi-starter-webmvc-ui` version `3.0.2` in `backend/pom.xml` and `OpenApiConfig.java` configures a bearer JWT scheme and a `Mapcess-Key` API key header. A Swagger UI is therefore already accessible at runtime. However, the current configuration is skeletal:

- The API title is `"bounswe2026group1 API"` with a generic description.
- No controller has `@Operation`, `@ApiResponse`, or `@Schema` annotations.
- DTO fields have no documentation surface in the generated UI.

Completing the OpenAPI documentation is low-cost (annotations only, no structural changes) and directly unblocks the mobile team's ability to generate a typed API client.

### How will it be integrated?

**`backend/src/main/java/.../config/OpenApiConfig.java`**

Update the `Info` object: set `title("Mapcess API")`, add a proper `description`, `contact`, and `license`, and set a versioned string (e.g., `"1.0.0"`).

**All controllers**

Add `@Operation(summary = "...", description = "...")` and `@ApiResponse` annotations to every endpoint:

- `ReportController` — all seven CRUD + verify endpoints, with `@RequestBody` schema example for `CreateReportRequest`.
- `RouteController` — document `POST /api/routes`, annotating the `geometry` field as a GeoJSON `LineString` after the GeoJSON migration.
- `CommentController` — document the current design gap where `POST /api/comments` accepts a raw entity rather than a DTO.
- `PublicSseController` — annotate `GET /api/sse/public/subscribe` with `produces = "text/event-stream"` and describe the `PublicSseEvent` fields.
- `MediaController` — annotate the multipart `POST /api/reports/{id}/media` endpoint.
- `AuthController` — annotate `POST /auth/register` and `POST /auth/login`, noting which are public.

**DTO classes**

Add `@Schema` annotations to `ReportResponse`, `RampReportResponse`, `RouteResponse`, `CreateReportRequest`, `CreateRampReportRequest`, and `PublicSseEvent`.

---

## 4. W3C WCAG 2.1

**Specification:** [WCAG 2.1 — W3C Recommendation](https://www.w3.org/TR/WCAG21/) · Target: **Level AA**

### Which standard?

Web Content Accessibility Guidelines 2.1 (W3C Recommendation, June 2018), Level AA conformance. WCAG 2.1 is the globally recognised standard for making web and mobile content accessible to users with disabilities, organised around four principles: Perceivable, Operable, Understandable, Robust.

### Why was it chosen?

Mapcess exists specifically to serve users with mobility and accessibility needs. It would be contradictory for the application itself to be inaccessible. Currently the React frontend uses unsemantic markup (`<div>`, raw `<button>`) with Tailwind classes, and several interactive elements lack ARIA attributes or proper keyboard interaction patterns. Flutter's `Semantics` widget — the mechanism for VoiceOver and TalkBack support — is absent throughout the mobile codebase.

### How will it be integrated?

**React Frontend — `frontend/src/pages/Home.jsx`**

- Add `aria-label="Accessibility reports map"` to `<MapContainer>`.
- Add a `title` option to each Leaflet `<Marker>` for screen-reader tooltip text.
- Associate a visually hidden `<label htmlFor="location-search">` with the location search `<input>` (WCAG 1.3.1, 2.4.6).
- Add `aria-pressed={userVote === 'agree' || userVote === 'disagree'}` to vote buttons.
- Link vote error messages to their triggering control via `aria-describedby`.

**React Frontend — `frontend/src/pages/Navbar.jsx`**

- Wrap in `<nav aria-label="Main navigation">`.

**React Frontend — `frontend/src/components/CreateReportPanel.jsx` and `ReportPanel.jsx`**

- Add `aria-checked` / `aria-pressed` to tag-selection buttons.
- Add `aria-label` to the comment `<textarea>`.

**Flutter — map and report screens**

- Wrap map markers in `Semantics(label: "${tag.label} report, ${status.label}", button: true)`.
- Add `tooltip:` and `Semantics(label: ...)` to all icon-only `IconButton` widgets.
- In `make_report_screen.dart`, use `labelText` and `helperText` in `InputDecoration` for all form fields.

**Colour contrast audit**

Verify all text/background colour combinations in `mobile/lib/utils/app_colors.dart` and the Tailwind theme meet the 4.5:1 ratio for normal text and 3:1 for large text (WCAG 1.4.3).

---

## 5. W3C Web Annotation Data Model

**Specification:** [Web Annotation Data Model — W3C Recommendation](https://www.w3.org/TR/annotation-model/)

### Which standard?

The W3C Web Annotation Data Model (W3C Recommendation, February 2017). It defines a standard JSON-LD representation for annotations: an `Annotation` object that links a `body` (what is being said) to a `target` (what it is being said about), with a `motivation` property describing the intent.

### Why was it chosen?

Mapcess `Comment` entities are semantically annotations on `Report` entities. The current `CommentController` directly exposes the JPA `Comment` entity in the API — including internal entity references like `author: { id: userId }` and `report: { reportId }` passed in the request body. This is both a design gap and a security concern (user identity should come from the authenticated JWT, not the request body). The Web Annotation model provides a well-defined, interoperable structure for this relationship and supports future evolution: `"assessing"` motivation for agree/disagree votes, `"tagging"` motivation for tag corrections.

### How will it be integrated?

**Backend — new `AnnotationResponse.java` DTO**

Serialise comments in Annotation model format:

```json
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "https://api.mapcess.live/api/comments/55",
  "type": "Annotation",
  "motivation": "commenting",
  "created": "2026-04-15T14:30:00Z",
  "creator": {
    "id": "https://api.mapcess.live/api/users/7",
    "type": "Person",
    "name": "Username"
  },
  "target": {
    "id": "https://api.mapcess.live/api/reports/42"
  },
  "body": {
    "type": "TextualBody",
    "value": "This ramp was fixed last week.",
    "format": "text/plain",
    "language": "en"
  }
}
```

**Backend — `backend/src/main/java/.../controller/CommentController.java`**

- Replace `@RequestBody Comment comment` in `create()` with a new `CreateAnnotationRequest` DTO containing only `reportId` and `content`. Derive the user identity from the JWT security context — not the request body.
- Add `GET /api/reports/{id}/annotations` as the canonical URL for a report's comments. Keep `GET /api/comments/report/{reportId}` as a redirect for backward compatibility.

**Frontend — `frontend/src/services/reportService.js`**

Simplify the `createComment()` payload from the current entity-reference structure to `{ reportId, content }`.

---

## 6. OGC API — Features

**Specification:** [OGC API — Features, Part 1: Core (17-069r4)](https://docs.ogc.org/is/17-069r4/17-069r4.html)

### Which standard?

OGC API — Features, Part 1: Core (OGC Standard 17-069r4), the successor to WFS. It defines a RESTful interface for serving geospatial features using standard HTTP, JSON, and GeoJSON, with standardised query parameters for spatial and temporal filtering.

### Why was it chosen?

The current `GET /api/reports` endpoint returns all reports as a flat array with no pagination, no bounding-box filtering, and no standard query parameters. The `Report` entity already has a PostgreSQL spatial index (`idx_report_location` on `latitude, longitude`) specifically to support location-based queries, but no API endpoint exposes this capability. As the crowdsourced dataset grows, loading all reports at startup is not scalable. OGC API — Features defines standard query parameters (`bbox`, `limit`, `offset`, `datetime`) that map directly onto what PostgreSQL's spatial index can serve.

### How will it be integrated?

**Backend — new `ReportFeatureController.java`** at path `/ogc/features/reports`:

| Endpoint | Description |
|---|---|
| `GET /ogc/features` | API landing page with collection links |
| `GET /ogc/features/reports` | Collection metadata (count, spatial extent, temporal extent) |
| `GET /ogc/features/reports/items` | GeoJSON `FeatureCollection` with `bbox`, `limit`, `offset`, `datetime`, `tag` query params |
| `GET /ogc/features/reports/items/{id}` | Single report as a GeoJSON `Feature` |

**Backend — `backend/src/main/java/.../repository/ReportRepository.java`**

Add a derived query method for bounding-box filtering:

```java
List<Report> findByLocation_LatitudeBetweenAndLocation_LongitudeBetween(
    double minLat, double maxLat, double minLon, double maxLon, Pageable pageable
);
```

**Backend — `backend/src/main/java/.../service/ReportService.java`**

Add a `queryByBbox(double minLon, double minLat, double maxLon, double maxLat, Pageable pageable)` service method delegating to the repository.

**Frontend — `frontend/src/pages/Home.jsx`**

Replace the full `GET /api/reports` load at startup with a viewport-aware call to `GET /ogc/features/reports/items?bbox={viewBounds}` triggered on the Leaflet `moveend` event (the `MapCenterTracker` component at line 121 already tracks viewport changes).

**Flutter — `mobile/lib/services/api_service.dart`**

Add an optional `bbox` parameter to `getReports()` that constructs the OGC query URL when provided, falling back to the existing endpoint when omitted.

---

## Cross-Cutting Notes

### Content Negotiation

All three serialisation forms — standard JSON (`application/json`), GeoJSON (`application/geo+json`), and JSON-LD (`application/ld+json`) — will be served from the same endpoint family using Spring's `produces` attribute and HTTP `Accept` header negotiation. This avoids URL proliferation and maintains backward compatibility with existing React and Flutter clients that send `Accept: application/json`.

### JSON-LD Context Layering

The W3C Web Annotation model is itself expressed in JSON-LD (`http://www.w3.org/ns/anno.jsonld`). Comment endpoints use the Annotation context; report endpoints use the Schema.org context. These are distinct contexts on distinct resources and do not conflict.

### WCAG and Schema.org Are Complementary

`schema:accessibilityHazard` and `schema:accessibilityFeature` in a `<script type="application/ld+json">` block describe the content to search engines and external integrators. ARIA attributes and semantic HTML in the same page describe the UI to assistive technologies at runtime. Both layers are needed; neither replaces the other.

### GeoJSON and OpenAPI

Once route geometry is a GeoJSON `LineString`, the OpenAPI schema for `RouteResponse.geometry` should reference the RFC 7946 `LineString` schema object (`type: object, required: [type, coordinates], ...`) rather than `type: string`. The springdoc library supports inline `@Schema` definitions for nested objects.
