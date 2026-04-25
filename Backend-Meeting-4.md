# 🗓️ Backend Meeting Report

## Time
- Time: April 22th, 2026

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
- **Score System & Severity:** Decided that a complex score system is unnecessary and a binary (0-1) approach is sufficient. Discussed implementing "severity" (requested by the instructor) by mapping specific categories (e.g., steep vs. slight ramp) instead of a separate complex system.
- **Feed Endpoint:** Identified the need for a location-based endpoint for the Feed feature. Discussed using the existing `Location` class to query and filter reports based on their proximity to the user.
- **Notifications:** Agreed to implement in-app notifications (via a bell icon) rather than emails. Notifications will be triggered when a user's report is verified, rejected, or receives a comment.
- **Routing Feature:** Clarified that live GPS tracking/routing is too complex and not expected. The application will only suggest a general route and warn the user about obstacles on that path.
- **Admin Panel & Report Management:** Discussed the need for an admin panel to manage reports. Efe will handle the report editing and deletion tasks since Mücahit is on vacation and unavailable this week.
- **Server Resources:** Mentioned that they might need to increase the server RAM (e.g., on DigitalOcean) to prevent crashes and ensure smooth operation.

## Action Items
| Action Item | Owner | Due Date | Link |
|------------|-------|----------|------|
| Implement location-based feed endpoint | Burak Altunay | Next Meeting | |
| Implement in-app notification system (bell icon) | Alaaddin Eren Namlı | Next Meeting | |
| Handle report editing and deletion (Admin features) | Efe Mantaroğlu| Next Meeting | |

## Notes
