# 🗓️ Backend Meeting Report

## Time
- Time: April 22nd, 2026

## Location
- Carried out online

## Participants
-  Efe Feyzi Mantaroğlu
-  Burak Altunay (**Notetaker**)
-  Alaaddin Eren Namlı

## Objectives - Agenda
- Discuss and assign the remaining backend tasks for the accessibility project.
- Plan the implementation of the Feed, Notifications, and Severity mapping features.
- Address routing expectations and server maintenance.

## Discussion
- **Score System & Severity:** Decided that a complex score system is unnecessary and a binary (0-1) approach is sufficient. Discussed implementing "severity" (as requested by the instructor) by mapping specific categories (e.g., steep vs. slight ramp) instead of building a separate complex system.
- **Feed Endpoint:** Identified the need for a location-based endpoint for the Feed feature. Discussed using the existing `Location` class to query and filter reports based on their proximity to the user.
- **Notifications:** Agreed to implement in-app notifications (via a bell icon) rather than emails. Notifications will be triggered when a user's report is verified, rejected, or receives a comment.
- **Admin Panel & Report Management:** Discussed the need for an admin panel to manage reports. Efe will handle the report editing and deletion tasks.
- **Server Resources:** Mentioned that it might be necessary to increase the server RAM (e.g., on DigitalOcean) to prevent crashes and ensure smooth operation.

## Action Items
| Action Item | Owner | Due Date | Link |
|------------|-------|----------|------|
| Implement location-based feed endpoint | Burak Altunay | Next Meeting | |
| Implement in-app notification system  | Backend Team | Next Meeting | |
| Handle report editing and deletion  | Efe Feyzi Mantaroğlu| Next Meeting | |

## Notes
