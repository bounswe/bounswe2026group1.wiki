# Final Presentation Demo Plan: Accessibility Mapping & Routing System (Final Release)

## 1. Demo Structure and User Scenarios

**Overview:** For our Final Demo, we will showcase the completed life-cycle of our application, emphasizing the newly implemented features: user onboarding, profile personalization, administrative report management, and the issue resolution loop. We will demonstrate how different stakeholders interact with the platform.

**User Scenarios:**
*   **User 1 Scenario (Onboarding & Personalization - Mobile/Web):** Mehmet, a wheelchair user, logs into the app for the first time. He completes the quick interactive tutorial, navigates to his Profile to configure his specific routing needs (enabling "Wheelchair User" and setting custom report filters to avoid physical obstacles but ignore acoustic warnings), and generates a personalized route.
*   **User 2 Scenario (Report Management & Fixing - Web):** Ahmet Bey, a local municipality representative (or Muhtar), logs into the web dashboard. He uses the new "Report Feed" feature to filter and search for community-reported obstacles in his district. He identifies a verified "Blocked" report that municipal workers recently repaired and submits a "Fix Request" to clear it from the map.
*   **User 3 Scenario (Notification & Closing the Loop - Mobile):** Hasan, the student who originally reported the road blockage weeks ago, receives a real-time push notification thanking her for her contribution and informing her that the issue has been fixed. The map updates dynamically to remove the obstacle.

---

## 2. Script

*   **0:00 - 1:15 (Efe):** **Introduction.** Welcome the audience to the final product demo. Briefly recap the core routing/reporting from the MVP, and introduce today's focus: completing the accessibility loop through Personalization, Administrative Tools, and Community Feedback (Notifications).
*   **1:15 - 3:00 (Mücahit):** **Tutorial, Profile & Personalized Routing.** Authenticated as 'Mehmet' (a new wheelchair user). 
    *   Quickly click through the new **Tutorial** overlays explaining the map interface. 
    *   Navigate to the **Profile** section. Demonstrate toggling the "Wheelchair Mode" and configuring **Custom Report Filters** (e.g., selecting to route around "Stairs" and "Blocked Paths").
    *   Generate a route to show how the system respects these new profile filters, providing a seamless path.
*   **3:00 - 4:45 (Osman):** **The Report Feed & Fix Mechanism.** Switch the screen to the Web App, logged in as 'Ahmet Bey' (Local Authority). 
    *   Navigate to the new **Report Feed** page. 
    *   Demonstrate the search and filtering capabilities by filtering for "Unresolved Issues" in the "North Campus" area. 
    *   Locate a specific report titled "Block on Pedestrian Path". Explain that the municipality repaired this yesterday. Click the **"Mark as Fixed"** button to initiate the resolution mechanism.
*   **4:45 - 5:45 (Alaaddin):** **Notifications & Resolution.** Switch to a mobile screen mirror for 'Hasan', the original author of the road blocked report. 
    *   Show the mobile device receiving a live **Push Notification**: *"Good news! The 'Block' you reported has been fixed by the community/authorities."* 
    *   Open the app from the notification, showing Hasan's report history where the status has changed from "Verified" to "Resolved/Fixed". Show the map to prove the obstacle is cleared.
*   **5:45 - 6:30 (Efe):** **Wrap-up.** Summarize how the platform now connects all stakeholders: users report issues, authorities or community members fix them, and the original reporters are notified, creating a sustainable crowdsourced ecosystem. 
*   **6:30 - 8:00+ (Efe / All):** **Q&A.** Open the floor for audience questions.

---

## 3. Demo-Data Strategy

*   **User Roles:** 
    *   'Mehmet' (New user utilizing wheelchair and custom filters).
    *   'Ahmet Bey' (Authority figure with access to the comprehensive Report Feed).
    *   'Hasan' (Standard user who previously submitted a negative report).
*   **Pre-populated State:** 
    *   Mehmet's account must be in a "first login" state to trigger the tutorial.
    *   The database must contain several reports across different locations on Hisarüstü to demonstrate the Report Feed's filtering/search capabilities effectively.
    *   Crucially, there must be a specific "Road blocked" report authored by Hasan sitting in the "Verified" state, ready for Ahmet Bey to fix.
*   **System Configuration:** Push notifications must be properly configured and tested to ensure Hasan's device receives the alert instantly when Ahmet Bey clicks "Mark as Fixed".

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

*   **Notification Timing:** The transition between Osman fixing the report and Alaaddin showing the mobile notification is critical. Alaaddin's screen mirror must be active and visible *before* Osman clicks "Mark as Fixed" to capture the pop-up notification live on screen.
*   **Tutorial Pacing:** Mücahit needs to move through the tutorial quickly. The goal is to show that it exists without wasting valuable demo time reading every single word on the tutorial tooltips.
*   **Filter Demonstration:** Make sure the map has an obstacle that Mehmet's *custom filters* will bypass. It visually proves that the toggles in the Profile page directly impact the routing engine in real-time.