# 🗓️ Backend Meeting Report

## Time
- **Time:** March 3rd, 2026, 9 PM

## Location
- Carried out online

## Participants
- Burak Altunay 
- Efe Feyzi Mantaroğlu
- Alaaddin Eren Namlı
- Mücahit Şimşek

## Objectives — Agenda
* Review current backend progress
* Finalize the map/routing strategy
* Assign tasks without assignees and open GitHub issues for the upcoming sprint
* Review DevOps, deployment, and environment processes 

## Discussion
 
* Progress is reviewed and and some potential issues are discussed. 
 
* Discussed ways to improve the routing logic and the initial release. Decided to increase the obstacle path buffer from 5m to 10m to provide safer routing around hazards.
 
* Reviewed missing data in the current report feed. The backend needs to be updated to expose the individual user's vote state (Agree/Disagree) directly in the API response to unblock the frontend's vote button logic.

* Discussed the deployment pipeline and environment configurations. Addressed the need to standardize the .env.example file across the team to prevent local environment crashes
 
 
## Action Items

| Action Item | Owner | Due Date |
|---|---|---|
|  |  |  |
| |  |  |
|  |  |  |
|  |  |  |
|  |  |  |


## Notes
- The obstacle avoidance buffer is being doubled to 10m to ensure navigation routes give reported hazards a wider berth.
- Environment variables must be kept strictly up-to-date in .env.example moving forward so team members don't experience local routing crashes.