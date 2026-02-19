**User Profile**
* **Name:** Ayşe (28)
* **Characteristics:** An active manual wheelchair user. She loves exploring the city and trying out new places.
* **Pain Points:** She frequently gets stuck or has to take long detours due to unexpected high curbs, steep hills, or broken pavements in unfamiliar neighborhoods. She strongly dislikes surprise obstacles on her path.

**Goals**
* **Motivation:** Ayşe wants to meet a friend at a newly opened cafe in a neighborhood she hasn't visited before.
* **Goal:** To find the safest, most accessible route from her current location to the cafe that matches her physical capacity. She needs to avoid stairs, steep inclines, and missing curb ramps.

**Pre-Conditions**
* User has downloaded the app, registered an account.
* Device GPS (Location Services) is enabled and accurate.
* Device has an active internet connection (though offline map caches for her city are already downloaded).
* There is already a rich database of crowdsourced accessibility data (curb cuts, sidewalk widths, surface types) available in the system for this neighborhood.

**Main Flow**
1. **User** opens the app and types the name of the destination cafe in the search bar on the home screen.
2. **System** geolocates the cafe and cross-references the geographic data with the filters that Ayşe selected.
3. **System** utilizes its geospatial routing algorithm and existing crowdsourced sidewalk conditions to calculate the best possible paths.
4. **System** displays two different accessible route options on the screen. The route cards show:
    * Total distance and estimated time of arrival (ETA).
    * A color-coded path on the map preview (e.g., Green = accessible surface, Yellow = manageable route, Red = avoid/inaccessible).
5. **User** reviews the options. Route A is shorter but contains a yellow segment. Route B is slightly longer but entirely green (flat). **User** selects Route B because it offers a more comfortable and accessible journey.
6. **User** taps the "Start Navigation" button.
7. **System** initiates turn-by-turn navigation with audio and high-contrast visual cues. Safe pedestrian crossings, dropped curbs, and smooth sidewalks are highlighted in a thick green line on the map.
8. **User** follows the guided route, successfully navigating via the pre-verified accessible crosswalks, and safely arrives at the cafe.
9. **System** ends the navigation and displays a "Trip Complete" summary showing distance traveled and elevation avoided.

**Criteria**
* **1.1.1** The system shall calculate pedestrian routes using a geospatial algorithm that incorporates user-specific mobility filters.
* **1.2.1** The system shall visually display the route's accessibility levels using a color-coded mapping system (e.g., green for accessible, yellow for moderate).
* **1.3.1** The system shall provide turn-by-turn accessible pedestrian navigation with both visual and audio cues.
**Mock-up**


<img width="1568" height="2688" alt="1" src="https://github.com/user-attachments/assets/f3c30ba0-eb4e-4f4e-bef1-238825b31534" />

![2](https://github.com/user-attachments/assets/c0f9190d-a2c3-407c-85f1-70498b910212)

<img width="784" height="1344" alt="3" src="https://github.com/user-attachments/assets/f0201bf1-af47-40c8-b0db-b4f562b35aa3" />

<img width="784" height="1360" alt="4" src="https://github.com/user-attachments/assets/0e611e50-efce-474a-894f-eb8edc992010" />

<img width="784" height="1360" alt="5" src="https://github.com/user-attachments/assets/8ac6a1db-1cd1-48c4-ace0-f44b5803f5fa" />

<img width="784" height="1360" alt="6" src="https://github.com/user-attachments/assets/cad0df17-1be1-45b8-becc-8eea47b57147" />





