# Scenario 2 - Mobile App Routing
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
* **1.1.1.1.1** Guest users shall be able to search for specific destinations using the search bar.
* **1.1.1.1.2** Guest users shall be able to start turn-by-turn navigation to a selected destination.
* **1.1.1.1.3** Guest users shall be able to select and apply physical capacity filters for routing.
* **1.1.1.2.3** Registered users shall be able to perform the same actions as guest users except sign-up.
* **1.1.3.1** Users shall be able to set and save accessibility routing filters based on their physical capacity.
* **1.2.4.1** The system shall geolocate searched destinations and cross-reference geographic data with the user's selected accessibility filters.
* **1.2.4.2** The system shall utilize a geospatial routing algorithm and existing crowdsourced data to calculate accessible paths.
* **1.2.4.3** The system shall calculate and display the total distance and estimated time of arrival (ETA) for generated routes.
* **1.2.4.4** The system shall display a color-coded path on the map preview to indicate accessibility levels (e.g., Green = accessible, Yellow = manageable, Red = avoid).
* **1.2.4.5** The system shall offer and display multiple route options for the user to review.
* **1.2.4.6** The system shall provide turn-by-turn navigation with audio cues.
* **1.2.4.7** The system shall provide high-contrast visual cues during navigation, highlighting safe paths with distinct visual lines.
* **1.2.4.8** The system shall track the user's live location via device GPS during active navigation.
* **1.2.4.9** The system shall display a "Trip Complete" summary showing the distance traveled and elevation avoided upon reaching the destination.
* **2.1.1** The system shall cache map data up to a 5 km radius and store the currently active route locally to ensure uninterrupted navigation when the device loses network connectivity.
* **2.3.1** The system shall display a native operating system permission dialog requesting explicit user consent before accessing the device's GPS hardware for the first time.

**Mock-up**


<img width="392" alt="1" src="https://github.com/user-attachments/assets/f3c30ba0-eb4e-4f4e-bef1-238825b31534" /> 

<img width="392" alt="2" src="https://github.com/user-attachments/assets/c0f9190d-a2c3-407c-85f1-70498b910212" /> 

<img width="392" alt="3" src="https://github.com/user-attachments/assets/f0201bf1-af47-40c8-b0db-b4f562b35aa3" />

<img width="392" alt="4" src="https://github.com/user-attachments/assets/0e611e50-efce-474a-894f-eb8edc992010" />

<img width="392" alt="5" src="https://github.com/user-attachments/assets/8ac6a1db-1cd1-48c4-ace0-f44b5803f5fa" /> 

<img width="392" alt="6" src="https://github.com/user-attachments/assets/cad0df17-1be1-45b8-becc-8eea47b57147" />


