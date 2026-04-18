# 🗓️ Stakeholder Meeting with Suzan Hoca

## Time
- Time: April 17th, 11:30 AM

## Location
- AVŞ Seminar Room

## Participants
- Burak Altunay
- Alaaddin Eren Namlı
- Efe Feyzi Mantaroğlu
- Mücahit Şimşek
- Osman Talha Çolakerol

## Objectives / Agenda
- Reviewing the initial mock-ups for the crowdsourced urban accessibility platform.
- Clarifying the data structure for reporting accessibility violations, user profiles, and crowd validation mechanics.

## Discussion

### 1. User Profiles & Personalization

**Should we force users to declare their specific disability or needs during onboarding?**

- **No.** While users (e.g., wheelchair users, visually impaired individuals, or someone with a broken leg) have drastically different needs, profile creation should be **optional (skippable)**.
- The system should allow users to skip the initial questionnaire and perhaps fill it out later if they want a more personalized routing experience.


### 2. Reporting & Tagging System

**How should users report an accessibility violation on the field?**

- Relying solely on text is inefficient. The system needs a **rich, predefined tagging structure** (e.g., steep ramp, narrow elevator, blocked sidewalk).
- Reports must include the **severity/degree** of the problem (e.g., mild, medium, extreme).

**Should we ask users for exact measurements?**

- **Absolutely not.** Asking for precise numerical inputs (e.g., exact ramp angle in degrees or width in centimeters) is impractical and will deter users.
- Use **categorical, intuition-based options** instead. If a user doesn't know the exact severity, they should have the option to leave it unknown or just provide a photo.

### 3. Crowdsourcing & Data Validation

**How do we handle conflicting reports or dynamic changes (e.g., construction finishing and a road reopening)?**

- The system must rely heavily on **crowdsourcing logic**, similar to Wikipedia.
- Users should be able to **edit, update, or verify** existing reports.
- A natural flow must be established so the system doesn't get bottlenecked by incorrect or outdated data — **the community will regulate the map**.


### 4. User Experience & Incentives

**How do we ensure users actually take the time to report issues without getting frustrated?**

- The UI must be **exceptionally fast and practical**. Remember: *"Perfect is the enemy of the good."*
- Avoid making users fill out long, complex forms while they are out on the street. The flow should be simple:

  > **Select issue → Add Tags/Severity → Add Photo → Submit**

- Do **not** clutter the interface with features that users will rarely use. Focus on the **core use cases**.

## Action Items

| Action Item | Owner | Due Date | Link |
|---|---|---|---|
| Update UI mock-ups to replace manual text/number inputs with predefined tags and severity buttons | Team | TBD | -- |
| Conduct a practical field test on campus to simulate reporting a real obstacle using the designed screens | Team | TBD | -- |
| Design the "Edit/Update" user flow for modifying existing crowd reports | Team | TBD | -- |