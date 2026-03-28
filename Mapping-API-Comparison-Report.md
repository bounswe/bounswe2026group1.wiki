<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Accessible Map Project — Map &amp; Routing API Comparison Report</h1>
<blockquote>
<p><strong>Back-End Technical Research Document</strong><br>
Scope: Item 1 (Platform Analysis) + Item 4 (Pricing) + ORS Integration Guide<br>
<em>March 2025</em></p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#1-executive-summary">Executive Summary</a></li>
<li><a href="https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#2-scope-and-methodology">Scope and Methodology</a></li>
<li><a href="https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#3-platform-analysis--competitor-comparison">Platform Analysis — Competitor Comparison</a>
<ul>
<li><a href="https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#31-google-maps-platform">Google Maps Platform</a></li>
<li><a href="https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#32-mapbox">Mapbox</a></li>
<li><a href="https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#33-here-maps">HERE Maps</a></li>
<li><a href="https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#34-openstreetmap--openrouteservice--recommended-solution">OpenStreetMap + OpenRouteService <em>(Recommended)</em></a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#4-accessibility-data-comparison-table">Accessibility Data Comparison Table</a></li>
<li><a href="https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#5-pricing-and-rate-limit-analysis">Pricing and Rate Limit Analysis</a></li>
<li><a href="https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#6-conclusion-and-recommendation">Conclusion and Recommendation</a></li>
<li><a href="https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#7-reference-and-link-index">Reference and Link Index</a></li>
</ol>
<hr>
<h2>1. Executive Summary</h2>
<p>This report evaluates four major platforms to determine the map and routing API for the back-end infrastructure of our accessible map project: <strong>Google Maps</strong>, <strong>Mapbox</strong>, <strong>HERE Maps</strong>, and <strong>OpenStreetMap</strong> (combined with OpenRouteService).</p>
<p>Based on the research findings, the only platform capable of both storing and passing accessibility data — such as <strong>sidewalk width</strong>, <strong>curb ramp height</strong>, <strong>road slope</strong>, and <strong>surface type</strong> — as parameters to a routing engine is the <strong>OpenStreetMap + OpenRouteService</strong> combination.</p>
<p>The project serves two distinct user groups:</p>
<ul>
<li><strong>Wheelchair users:</strong> Route filtering by sidewalk width, slope, surface type, and curb height</li>
<li><strong>Visually impaired users:</strong> Audio turn-by-turn navigation, vibration/audio alerts at intersections and crossings, tactile paving (<code>tactile_paving</code>) information</li>
</ul>
<blockquote>
<p>✅ <strong>Recommended solution:</strong> OpenStreetMap (data layer) + OpenRouteService (routing engine) + Leaflet.js (front-end visualization, outside back-end scope)</p>
</blockquote>
<hr>
<h2>2. Scope and Methodology</h2>
<h3>2.1 Platforms Evaluated</h3>
<ul>
<li>Google Maps Platform (Directions API, Routes API)</li>
<li>Mapbox (Directions API, Navigation SDK)</li>
<li>HERE Maps (Routing API v8)</li>
<li>OpenStreetMap + OpenRouteService (Wheelchair Profile)</li>
</ul>
<h3>2.2 Evaluation Criteria</h3>
<ul>
<li>Accessibility data depth (sidewalk, curb, slope, surface)</li>
<li>Visually impaired user support (audio navigation, <code>tactile_paving</code>, intersection alerts)</li>
<li>Wheelchair profile support in the routing engine</li>
<li>Programmatic accessibility via API (ability to retrieve data)</li>
<li>Dynamic re-routing and obstacle avoidance support</li>
<li>Pricing and rate limit sustainability</li>
<li>Spring Boot + PostgreSQL integration ease</li>
</ul>
<hr>
<h2>3. Platform Analysis — Competitor Comparison</h2>
<h3>3.1 Google Maps Platform</h3>
<h4>Overview</h4>
<p>Google Maps Platform offers a comprehensive suite of services including Directions API, Routes API, Places API, Elevation API, and Geocoding API. It has high data quality worldwide, with real-time traffic information being its strongest feature.</p>
<h4>Accessibility Data</h4>

Feature | Status
-- | --
Sidewalk width | ✗ Not available (not accessible via API)
Curb ramp | ✗ Visual map layer only, not included in API response
Road slope | ✗ No programmatic access via API
Surface type | ✗ Not available
Wheelchair route | ~ Available in the mobile app; not exposed in Directions/Routes API
Step-free route | ~ Added to the app in 2024, not available in the API
Visually impaired support | ~ Basic audio directions in the app; tactile_paving and intersection audio alerts not accessible via API

</body></html><!--EndFragment-->
</body>
</html># Accessible Map Project — Map & Routing API Comparison Report

> **Back-End Technical Research Document**  
> Scope: Item 1 (Platform Analysis) + Item 4 (Pricing) + ORS Integration Guide  
> *March 2025*

---

## Table of Contents

1. [[Executive Summary](https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#1-executive-summary)](#1-executive-summary)
2. [[Scope and Methodology](https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#2-scope-and-methodology)](#2-scope-and-methodology)
3. [[Platform Analysis — Competitor Comparison](https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#3-platform-analysis--competitor-comparison)](#3-platform-analysis--competitor-comparison)
   - [[Google Maps Platform](https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#31-google-maps-platform)](#31-google-maps-platform)
   - [[Mapbox](https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#32-mapbox)](#32-mapbox)
   - [[HERE Maps](https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#33-here-maps)](#33-here-maps)
   - [OpenStreetMap + OpenRouteService *(Recommended)*](#34-openstreetmap--openrouteservice--recommended-solution)
4. [[Accessibility Data Comparison Table](https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#4-accessibility-data-comparison-table)](#4-accessibility-data-comparison-table)
5. [[Pricing and Rate Limit Analysis](https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#5-pricing-and-rate-limit-analysis)](#5-pricing-and-rate-limit-analysis)
6. [[Conclusion and Recommendation](https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#6-conclusion-and-recommendation)](#6-conclusion-and-recommendation)
7. [[Reference and Link Index](https://claude.ai/chat/ad318205-a730-4183-a1ff-0fc5ec930baa#7-reference-and-link-index)](#7-reference-and-link-index)

---

## 1. Executive Summary

This report evaluates four major platforms to determine the map and routing API for the back-end infrastructure of our accessible map project: **Google Maps**, **Mapbox**, **HERE Maps**, and **OpenStreetMap** (combined with OpenRouteService).

Based on the research findings, the only platform capable of both storing and passing accessibility data — such as **sidewalk width**, **curb ramp height**, **road slope**, and **surface type** — as parameters to a routing engine is the **OpenStreetMap + OpenRouteService** combination.

The project serves two distinct user groups:

- **Wheelchair users:** Route filtering by sidewalk width, slope, surface type, and curb height
- **Visually impaired users:** Audio turn-by-turn navigation, vibration/audio alerts at intersections and crossings, tactile paving (`tactile_paving`) information

> ✅ **Recommended solution:** OpenStreetMap (data layer) + OpenRouteService (routing engine) + Leaflet.js (front-end visualization, outside back-end scope)

---

## 2. Scope and Methodology

### 2.1 Platforms Evaluated

- Google Maps Platform (Directions API, Routes API)
- Mapbox (Directions API, Navigation SDK)
- HERE Maps (Routing API v8)
- OpenStreetMap + OpenRouteService (Wheelchair Profile)

### 2.2 Evaluation Criteria

- Accessibility data depth (sidewalk, curb, slope, surface)
- Visually impaired user support (audio navigation, `tactile_paving`, intersection alerts)
- Wheelchair profile support in the routing engine
- Programmatic accessibility via API (ability to retrieve data)
- Dynamic re-routing and obstacle avoidance support
- Pricing and rate limit sustainability
- Spring Boot + PostgreSQL integration ease

---

## 3. Platform Analysis — Competitor Comparison

### 3.1 Google Maps Platform

#### Overview

Google Maps Platform offers a comprehensive suite of services including Directions API, Routes API, Places API, Elevation API, and Geocoding API. It has high data quality worldwide, with real-time traffic information being its strongest feature.

#### Accessibility Data

| Feature | Status |
|---------|--------|
| Sidewalk width | ✗ Not available (not accessible via API) |
| Curb ramp | ✗ Visual map layer only, not included in API response |
| Road slope | ✗ No programmatic access via API |
| Surface type | ✗ Not available |
| Wheelchair route | ~ Available in the mobile app; not exposed in Directions/Routes API |
| Step-free route | ~ Added to the app in 2024, not available in the API |
| Visually impaired support | ~ Basic audio directions in the app; `tactile_paving` and intersection audio alerts not accessible via API |

#### Assessment

Google Maps' accessibility features work exclusively within its own mobile application. A Spring Boot back-end has no way to retrieve this data programmatically. **Not suitable for this project.**

#### Links

- [[Directions API Documentation](https://developers.google.com/maps/documentation/directions)](https://developers.google.com/maps/documentation/directions)
- [[Routes API (New)](https://developers.google.com/maps/documentation/routes)](https://developers.google.com/maps/documentation/routes)
- [[Full API List](https://developers.google.com/maps/apis-by-platform)](https://developers.google.com/maps/apis-by-platform)

---

### 3.2 Mapbox

#### Overview

Mapbox is a highly capable platform for map visualization. It builds its own dataset on top of OpenStreetMap data. Map styles are fully customizable via Mapbox Studio.

#### Accessibility Data

| Feature | Status |
|---------|--------|
| Sidewalk width | ✗ Not in its own dataset |
| Curb ramp | ✗ Not supported |
| Road slope | ✗ Not available via API |
| Surface type | ✗ Not available |
| Sidewalk distinction | ~ Visually distinguishes sidewalks from other roads |
| Pedestrian profile (walking) | ~ Available, basic level |
| Visually impaired support | ~ Turn-by-turn voice directions available in Mapbox Navigation SDK; accessibility metadata cannot be retrieved from the API |

#### Important Note — OSM Layer

Projects like [[Wheelmap.org](https://wheelmap.org/)](https://wheelmap.org) use Mapbox as the base map and add OSM accessibility data as an overlay. This approach is feasible but incurs additional development cost.

#### Assessment

Cannot replace ORS as a routing engine. However, it could be considered as a visual base map alongside Leaflet.js. This decision belongs to the front-end team.

#### Links

- [[Directions API](https://docs.mapbox.com/api/navigation/directions/)](https://docs.mapbox.com/api/navigation/directions/)
- [[General Documentation](https://docs.mapbox.com/)](https://docs.mapbox.com)
- [[Wheelmap Example Project](https://wheelmap.org/)](https://wheelmap.org)

---

### 3.3 HERE Maps

#### Overview

HERE Maps is a platform developed primarily for vehicle navigation and enterprise logistics, with a strong presence in Europe and North America. It is an industry leader in traffic data and real-time conditions.

#### Accessibility Data

| Feature | Status |
|---------|--------|
| Sidewalk width | ✗ Not available |
| Curb ramp | ✗ Not supported |
| Wheelchair profile | ✗ Not available |
| Pedestrian profile | ~ Available, basic level |
| Area avoidance (`avoidPolygonAreasOptions`) | ✓ Available — useful feature |
| Visually impaired support | ✗ None; audio navigation or `tactile_paving` not available in API |

#### Assessment

HERE Maps cannot provide meaningful value for this accessibility-focused project. Its pricing is also high for a project of this scale.

#### Links

- [[Routing API v8](https://www.here.com/docs/bundle/routing-api-v8-api-reference)](https://www.here.com/docs/bundle/routing-api-v8-api-reference)
- [[General Documentation](https://www.here.com/docs)](https://www.here.com/docs)

---

### 3.4 OpenStreetMap + OpenRouteService — Recommended Solution

#### OpenStreetMap Overview

OpenStreetMap (OSM) is the world's most comprehensive open map database, built through community contributions. It provides full control over the data, and the ability for our project to contribute accessibility data back to this database is a significant advantage.

#### OSM Accessibility Tags — Wheelchair Users

| Tag | Description |
|-----|-------------|
| `kerb=lowered / flush / raised` | Curb ramp type |
| `kerb:height=` | Curb height in millimeter precision |
| `incline=` | Road slope (as percentage, e.g. `6%`) |
| `width=` | Sidewalk width (in meters) |
| `surface=asphalt / paving_stones / cobblestone / grass` | Surface type |
| `smoothness=excellent / good / bad / horrible` | Surface quality |
| `wheelchair=yes / limited / no` | Wheelchair accessibility |

#### OSM Accessibility Tags — Visually Impaired Users

The following OSM tags can be read directly from ORS API responses and fed into the audio navigation and alert system:

| Tag | Description |
|-----|-------------|
| `tactile_paving=yes / no` | Tactile ground surface (yellow strips); can be used as a trigger for audio/vibration alerts at intersections and crossings |
| `crossing=traffic_signals / uncontrolled / zebra` | Pedestrian crossing type |
| `traffic_signals:sound=yes` | Audio traffic light information |
| `traffic_signals:vibration=yes` | Vibrating traffic light |
| `hazard=yes` | Hazardous point marking |
| `lit=yes / no` | Lighting status (night safety) |

> **Note:** Mapping these tags to the step instructions in the ORS routing response enables accessibility alerts to be sent to the user at every turn point. At the back-end layer, step coordinates can be enriched by `JOIN`ing with `tactile_paving` and `crossing` data in PostgreSQL.

#### OpenRouteService Wheelchair Profile

ORS is the only open-source platform that feeds OSM data into a routing engine and can include accessibility parameters directly in API requests.

Key parameters available in the wheelchair profile:

| Parameter | Description |
|-----------|-------------|
| `maximum_incline` | Maximum acceptable slope (e.g. `6`) |
| `maximum_sloped_kerb` | Maximum sloped curb height (e.g. `0.06` meters) |
| `surface_type` | Surface types to avoid (e.g. `cobblestone`) |
| `smoothness_type` | Minimum surface quality threshold |
| `avoid_polygons` | Areas to avoid in GeoJSON format |
| `avoid_features` | Avoidance of obstacles like `steps`, `fords` |

#### ORS API Call Reference

**Endpoint: Point A to Point B directions**

```
POST https://api.openrouteservice.org/v2/directions/wheelchair/json
Authorization: Bearer {API_KEY}
Content-Type: application/json
```

**Request body — basic:**

```json
{
  "coordinates": [[28.97, 41.01], [28.98, 41.02]]
}
```

**Request body — with accessibility constraints (full example):**

```json
{
  "coordinates": [[28.97, 41.01], [28.98, 41.02]],
  "options": {
    "profile_params": {
      "restrictions": {
        "maximum_incline": 6,
        "maximum_sloped_kerb": 0.06,
        "surface_type": "cobblestone:flattened"
      }
    },
    "avoid_features": ["steps", "fords"]
  }
}
```

#### Obstacle Detection and Dynamic Re-routing

The 'coordinate avoidance' requirement mentioned in team notes is addressed in ORS through two methods:

**1. `avoid_polygons` — For known obstacle areas (recommended)**

Obstacles reported by users (road works, broken sidewalks, etc.) are stored as GeoJSON polygons in PostgreSQL. These polygons are sent to ORS with each routing request:

```json
"options": {
  "avoid_polygons": {
    "type": "FeatureCollection",
    "features": [{
      "type": "Feature",
      "geometry": {
        "type": "Polygon",
        "coordinates": [[[28.970, 41.010], [28.971, 41.010],
                         [28.971, 41.011], [28.970, 41.010]]]
      }
    }]
  }
}
```

**2. `avoid_polygons` + isochrones combination — Real-time re-routing**

When a user reports an obstacle during navigation:

1. The obstacle coordinate is received and a small GeoJSON polygon is created around it
2. This polygon is added to the `avoid_polygons` list and a new routing request is sent to ORS
3. ORS disables the avoidance zone and calculates the alternative route

ORS eliminates the need to build a map or engine from scratch; the back-end's only responsibility is to manage this request/response cycle.

**Flow in Spring Boot:**

```
User reports obstacle
    → Saved to Report table (lat, lon, polygon)
    → Intersection check with active route polygon (PostGIS ST_Intersects)
    → If intersecting: new ORS request sent with updated avoid_polygons
    → New route JSON response forwarded to client
```

#### Links — ORS

- [Routing Options — `avoid_polygons`, `avoid_features` (CRITICAL)](https://giscience.github.io/openrouteservice/api-reference/endpoints/directions/routing-options)
- [[ORS API Playground (live testing)](https://openrouteservice.org/dev/#/api-docs/v2/directions/%7Bprofile%7D/post)](https://openrouteservice.org/dev/#/api-docs/v2/directions/{profile}/post)

#### Links — OSM

- [[Kerb tag documentation](https://wiki.openstreetmap.org/wiki/Key:kerb)](https://wiki.openstreetmap.org/wiki/Key:kerb)
- [[Wheelchair tag](https://wiki.openstreetmap.org/wiki/Key:wheelchair)](https://wiki.openstreetmap.org/wiki/Key:wheelchair)
- [[Tactile_paving tag](https://wiki.openstreetmap.org/wiki/Key:tactile_paving)](https://wiki.openstreetmap.org/wiki/Key:tactile_paving)
- [[Mapping for people with disabilities](https://wiki.openstreetmap.org/wiki/How_to_map_for_the_needs_of_people_with_disabilities)](https://wiki.openstreetmap.org/wiki/How_to_map_for_the_needs_of_people_with_disabilities)
- [[All accessibility tags](https://wiki.openstreetmap.org/wiki/Disabilities)](https://wiki.openstreetmap.org/wiki/Disabilities)
- [[Wheelchair routing guide](https://wiki.openstreetmap.org/wiki/Wheelchair_routing)](https://wiki.openstreetmap.org/wiki/Wheelchair_routing)

---

## 4. Accessibility Data Comparison Table

*Accessibility metadata depth per platform:*

| Feature | Google Maps | Mapbox | HERE Maps | OSM + ORS |
|---------|:-----------:|:------:|:---------:|:---------:|
| Sidewalk width | ✗ | ✗ | ✗ | ✓ |
| Curb ramp (kerb) | ✗ API | ✗ | ✗ | ✓ |
| Road slope (incline) | ✗ | ✗ | ✗ | ✓ |
| Surface type | ✗ | ✗ | ✗ | ✓ |
| Surface quality (smoothness) | ✗ | ✗ | ✗ | ✓ |
| Wheelchair profile | ~ (app only) | ✗ | ✗ | ✓ ORS |
| Step avoidance | ~ (app only) | ✗ | ✗ | ✓ |
| Polygon/area avoidance | ✗ | ~ | ✓ | ✓ |
| Tactile paving (visually impaired) | ✗ | ✗ | ✗ | ✓ OSM |
| Audio navigation API support | ✗ API | ~ SDK | ✗ | ✓ ORS steps |
| Intersection alert data | ✗ | ✗ | ✗ | ✓ OSM |
| Dynamic re-routing (obstacle) | ✗ | ✗ | ~ | ✓ `avoid_polygons` |
| Programmatic API access | ✗ | ✗ | ✗ | ✓ |
| Can contribute data? | ✗ | ~ | ✗ | ✓ OSM |
| Spring Boot integration | SDK available | SDK available | SDK available | REST API |

*✓ Supported &nbsp; ~ Partial / Limited &nbsp; ✗ Not supported*

---

## 5. Pricing and Rate Limit Analysis

### 5.1 OpenRouteService (ORS)

OpenRouteService offers a free Standard plan and paid plans, but the **self-hosting option** can make the project entirely free.

| Service | Free Daily Limit | Per-Minute Limit |
|---------|-----------------|------------------|
| Directions API | 2,000 requests/day | 40 req/min |
| Isochrones | 500 requests/day | 20 req/min |
| Matrix API | 500 requests/day | 40 req/min |
| Wheelchair max distance | 300 km | — |
| **Self-hosted** | **Unlimited** | **Unlimited** |

> **Note:** For academic/humanitarian projects, the ORS Collaborative Plan can be applied for — quotas are significantly increased. The self-hosting option can be set up easily with Docker.

- [[Plan comparison](https://openrouteservice.org/plans/)](https://openrouteservice.org/plans/)
- [[Rate limit details](https://openrouteservice.org/restrictions/)](https://openrouteservice.org/restrictions/)

---

### 5.2 Google Maps Platform

Google Maps made a significant change to its pricing structure in March 2025, moving from the old universal $200/month credit model to API-based quotas.

| API / SKU | Free Quota | Paid (/ 1K) | Note |
|-----------|-----------|-------------|------|
| Directions API (Essentials) | 10,000/month | $5 | Legacy status |
| Routes API (Essentials) | 10,000/month | $5 | Recommended new API |
| Routes API (Pro) | 5,000/month | $10 | Advanced routing features |
| Places API (Enterprise) | 1,000/month | $30 | Place details |

> ⚠️ Both expensive and no API access to accessibility data. **Not recommended for this project.**

- [[Pricing list](https://developers.google.com/maps/billing-and-pricing/pricing)](https://developers.google.com/maps/billing-and-pricing/pricing)
- [[March 2025 changes](https://developers.google.com/maps/billing-and-pricing/march-2025)](https://developers.google.com/maps/billing-and-pricing/march-2025)
- [[Pricing calculator](https://mapsplatform.google.com/pricing-calculator/)](https://mapsplatform.google.com/pricing-calculator/)

---

### 5.3 Mapbox

| Service | Free Quota | Overage Cost |
|---------|-----------|--------------|
| Directions API | 100,000 requests/month | ~$1 / 1,000 |
| Web map loads | 50,000 loads/month | $5 / 1,000 |
| Mobile MAU | 25,000 MAU/month | Variable |

- [[Pricing page](https://www.mapbox.com/pricing)](https://www.mapbox.com/pricing)
- [[Pricing guide](https://docs.mapbox.com/accounts/guides/pricing/)](https://docs.mapbox.com/accounts/guides/pricing/)

---

### 5.4 HERE Maps

| Plan | Free Quota | Cost | Includes |
|------|-----------|------|----------|
| Freemium | 250,000 transactions/month | Free | Basic services |
| Overage | — | $1 / 1,000 | — |
| Pro Plan | 1M transactions/month | $449/month | Advanced services |

- [[HERE pricing](https://www.here.com/get-started/pricing)](https://www.here.com/get-started/pricing)

---

### 5.5 Pricing Summary Comparison

| Platform | Free Quota | Paid | Self-host | Recommendation |
|----------|-----------|------|-----------|----------------|
| **ORS** | 2,000 req/day | Self-host = unlimited | ✓ Docker | ✅ Use |
| Google Maps | 10,000 req/month | $5–30 / 1K | ✗ | ❌ Avoid |
| Mapbox | 100,000 req/month | ~$1 / 1K | ✗ | ~ Base map only |
| HERE Maps | 250,000 tx/month | $449/month (Pro) | ✗ | ❌ Avoid |

---

## 6. Conclusion and Recommendation

### 6.1 Preferred Architecture

| Layer | Technology | Responsibility |
|-------|-----------|----------------|
| Data Source | OpenStreetMap | `kerb`, `incline`, `surface`, `width`, `tactile_paving` tags |
| Routing Engine | OpenRouteService (wheelchair profile) | A→B route calculation + accessibility constraints + `avoid_polygons` |
| Back-End | Spring Boot + PostgreSQL | User, Report, Review management; ORS API calls; re-routing logic |
| Front-End Map | Leaflet.js *(front-end team)* | Map rendering — outside back-end scope |

---

## 7. Reference and Link Index

### OpenRouteService

| Resource | Link |
|----------|------|
| Main site and API key | https://openrouteservice.org |
| Wheelchair routing options **(critical)** | https://giscience.github.io/openrouteservice/api-reference/endpoints/directions/routing-options |
| API Playground (live testing) | https://openrouteservice.org/dev/#/api-docs |
| Plans and pricing | https://openrouteservice.org/plans/ |
| Rate limits | https://openrouteservice.org/restrictions/ |
| GitHub (source code) | https://github.com/GIScience/openrouteservice |
| OSM Wiki page | https://wiki.openstreetmap.org/wiki/Openrouteservice |

### OpenStreetMap

| Resource | Link |
|----------|------|
| Kerb tag | https://wiki.openstreetmap.org/wiki/Key:kerb |
| Wheelchair tag | https://wiki.openstreetmap.org/wiki/Key:wheelchair |
| Tactile_paving tag | https://wiki.openstreetmap.org/wiki/Key:tactile_paving |
| Mapping for people with disabilities | https://wiki.openstreetmap.org/wiki/How_to_map_for_the_needs_of_people_with_disabilities |
| All accessibility tags | https://wiki.openstreetmap.org/wiki/Disabilities |
| Wheelchair routing guide | https://wiki.openstreetmap.org/wiki/Wheelchair_routing |

### Google Maps Platform

| Resource | Link |
|----------|------|
| Directions API | https://developers.google.com/maps/documentation/directions |
| Routes API | https://developers.google.com/maps/documentation/routes |
| Pricing | https://developers.google.com/maps/billing-and-pricing/pricing |
| March 2025 pricing changes | https://developers.google.com/maps/billing-and-pricing/march-2025 |
| Pricing calculator | https://mapsplatform.google.com/pricing-calculator/ |

### Mapbox

| Resource | Link |
|----------|------|
| Directions API | https://docs.mapbox.com/api/navigation/directions/ |
| General documentation | https://docs.mapbox.com |
| Pricing | https://www.mapbox.com/pricing |
| Pricing guide | https://docs.mapbox.com/accounts/guides/pricing/ |

### HERE Maps

| Resource | Link |
|----------|------|
| Routing API v8 | https://www.here.com/docs/bundle/routing-api-v8-api-reference |
| General documentation | https://www.here.com/docs |
| Pricing | https://www.here.com/get-started/pricing |