# Final Demo: Crowdsourced Accessibility Ecosystem

## 1. Demo Structure and User Scenarios

**Overview:**  
 For our Final Demo, we will showcase the completed life-cycle of our application, emphasizing the newly implemented features: user onboarding, profile personalization, administrative report management, and the issue resolution loop. We will demonstrate how different stakeholders interact with the platform.

**User Scenarios:**
*   **User 1 (Host & New User):** **Efe** introduces the project and walks through the interactive tutorial, highlighting the onboarding experience.
*   **User 2 (The Wheelchair User):** **Mücahit** navigates to his profile and configures profile-specific filters. He demonstrates how the routing engine bypasses verified obstacles and reports a new issue using newly implemented object categories. 
*   **User 3 (The Active Citizen):** **Alaaddin** explores the map to validate data. He adds missing measurements to a report and uses the "Disagree" function to flag inaccurate information.
*   **User 4 (The Authority/Muhtar):** **Osman** uses the new "Report Feed" feature to filter and search for community-reported obstacles in his district. He identifies a verified "Obstacle" report that municipal workers recently repaired and submits a "Fix Request" to clear it from the map.

---

## 2. Script

*   **0:00 - 1:00 (Efe) | Introduction & Tutorial**
    *   Briefly introduce the "closing the loop" vision. Show the interactive tutorial overlays on the mobile interface.

*   **1:00 - 3:00 (Mücahit) | Personalization & Dynamic Reporting**
    *   Navigate to the Profile. Enable "Wheelchair Mode" and select specific obstacle filters.
    *   Generate a route and show how it diverts to avoid a Verified obstacle (e.g., a broken ramp).
    *   While "navigating," identify a new obstacle. Report it using the new Object/Issue Types.

*   **3:00 - 4:30 (Alaaddin) | Data Enrichment & Validation**
    *   Filter the map by "Report Type." Find the report created by User 2.
    *   **Add Data:** Show that the report lacks specific data. Add a Measurement (e.g., "70cm width") to enrich the data.
    *   **Validation:** Clicks the button Agree/Disagree according to created report content.

*   **4:30 - 6:30 (Osman) | The Resolution**
    *   Switch to the **Web Dashboard**. Filter for "Stair" issues in the district.
    *   Identify the obstacle that diverted Mücahit’s route earlier. Click **Mark as Fixed**.
    *   **Fix Requested State:** Explain that the status is now "Fix Requested," awaiting community "Agrees" (Other team members perform this in the background).
    *   **Final Verification:** Switch back to Mücahit’s view to show the route has updated to the shorter, cleared path.

*   **6:30 - 7:30 (Efe) | Closing the Loop**
    *   Show the **Push Notification** sent to the original reporter: "Good news! The issue you reported has been fixed."
    *   Briefly display the **Leaderboard** to show points earned by the contributors.

*   **7:30 - 8:00 (Efe) | Wrap-up**
    *   Summarize the impact of the ecosystem and thank the audience.

*   **8:00+ (All) | Q&A**

---

## 3. Demo-Data Strategy

*   **Initial States:**
    *   **Database:** Must contain a **Verified** obstacle in a bottleneck location to force a clear route diversion.
    *   **Database: ** must contain several reports across different locations on Hisarüstü to demonstrate the Report Feed's filtering/search capabilities effectively.

*   **Interactive Data:**
    *   A specific report must be ready without measurements for Alaaddin to edit.
    *   Background "Agree" votes must be ready to be sent as soon as the "Fix Requested" status is triggered by Osman.
*   **Connectivity:** Ensure push notification services are active for the live mobile-to-mobile alert.

---

## 4. Roles

*   **Burak Altunay** - Timer
*   **Mert Özüstün** - Driver
*   **Yeldos Urashev** - Instructor Note Taker 
*   **Mustafa Aytekin** - Note Taker
*   **Mücahit Şimşek** - Presenter #1 (Mehmet - Profile & Routing)
*   **Osman Talha Çolakerol** - Presenter #2 (Ahmet Bey - Web Feed & Fix)
*   **Alaaddin Eren Namlı** - Presenter #3 (Hasan - Mobile Notification)
*   **Efe Feyzi Mantaroğlu** - Presenter #4 (Intro, Outro, & Moderator)

---

## 5. Rehearsal Notes

*   **The "Route Reveal":** The contrast between the diverted route and the "fixed" (shorter) route is the most important visual. Make sure the difference is obvious on the map.
*   **Syncing the Fix:** When Osman clicks "Mark as Fixed," the team members acting as "the community" must hit "Agree" immediately so the state change is visible live.
*   **Tutorial Pacing:** Do not read the tutorial text. Simply click through to show the UI exists, keeping the focus on functionality.