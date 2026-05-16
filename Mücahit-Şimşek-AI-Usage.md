# How I Used AI During the Project

## Overview

Throughout the project, I used AI tools — primarily **Antigravity** and **Gemini** — as a development assistant rather than a code generator. My general workflow was:

1. Read and understand the issue on my own. Then, I come up with the overall approach and logic after that, give the issue to the AI and ask for a **pseudocode scaffold** or to explain an unfamiliar API. I try to write the actual code myself an run the code, and if I hit an error I couldn't resolve quickly, paste the error into AI to get a targeted explanation. I tried to apply the fix myself, making sure I understood why it worked. And I wanted from AI to write unit tests.

I'd say AI saved me a lot of time — especially on things I had already figured out conceptually but didn't want to spend 20 minutes looking up in documentation. Below are concrete examples of how this played out across different PRs.

---

## Detailed Usage by Feature

### 1. Refactoring Media Upload for Multiple Files (PR #436 — Issue #434)

**What I did first (no AI):**  
The issue asked me to change the endpoint from single file to multiple files without breaking the current frontend. I figured out that `MultipartFile[]` would work and that I needed to loop through the array and call S3 for each. The backward-compat question was what tripped me up.

**Where I used AI:**  
I described the constraint:

> *"My endpoint currently takes `@RequestParam("file") MultipartFile file`. I want to change it to accept multiple files but the frontend still sends just one file with the key 'file'. If I change to `MultipartFile[]`, will a single-file request break? Or should I keep both parameters?"*

AI explained that Spring can accept a single file as a one-element array if the param name matches — so the change is safe. I tested this and it worked exactly as described.

**Error I hit:**  
When uploading in a loop, I got a `SdkClientException` on the second file. Turns out I was reading the `InputStream` without resetting it. I pasted the error to AI and it immediately pointed to the stream-consumed problem. I fixed it by converting to bytes first.

---

### 2. Fixing Wheelchair Routing for Ramp Direction (PR #626 — Issue #625)

**What I did first (no AI):**  
This was the hardest bug. I read the routing code carefully and understood that the algorithm was picking the wrong end of the ramp as the entry point. I traced through the logic and identified that haversine distance from the starting location was the wrong metric on curved paths — the exit point of a ramp could be geometrically closer to the origin than the entry point when the path curves.

I already knew the fix conceptually: use the **order** of points in the walking path polyline, not straight-line distance, to determine which end of the ramp comes first.

**Where I used AI:**  
I had the idea but wasn't sure how to implement `findMinIndex` efficiently. I gave AI the pseudocode I had in mind:

> *"I have a list of lat/lng points representing a walking path polyline. I also have two candidate points (ramp entry and ramp exit). I want to find which of the two appears earlier in the polyline. My plan: for each candidate, find the polyline point with minimum distance, get its index, then compare the two indices. Can you validate this logic and suggest how to write the `findMinIndex` helper cleanly in Java?"*

AI confirmed the logic and gave me a clean lambda-based implementation. I adapted it to the existing code style and added the fallback mechanism for null paths myself.

**This was the PR where AI was most useful** — not for writing code, but for validating that my geometric reasoning was correct before I committed to the approach.

---

### 3. Multiple Media for Fix Request + Blob URL Memory Leak (PR #582 — Issue #581)

**What I did first (no AI):**  
I planned the `CreateFixRequestPanel` changes myself: replace single-file state with arrays, add thumbnail previews, limit to 5 files, show remaining capacity. I also updated `reportService.js` and wired the carousel display in `ReportPanel.jsx`. No AI involved in the initial build.

**Error I hit — the memory leak:**  
After submitting the PR, the reviewer pointed out that my cleanup `useEffect` had a closure bug — it captured the initial empty `imagePreviews` array at mount time, so the cleanup on unmount did nothing:

```js
// My original (broken) code
useEffect(() => {
  return () => imagePreviews.forEach(URL.revokeObjectURL); // always empty!
}, []);
```

I understood the problem from the reviewer's comment but wasn't sure of the cleanest React pattern to fix it. I asked AI:

> *"In React, I have a useEffect cleanup that should revoke blob URLs when the component unmounts. But because the dependency array is empty, the closure captures the initial empty array. I don't want to add imagePreviews to the deps because that would run on every render. What's the idiomatic fix using useRef to track the latest array?"*

AI gave me the `useRef` pattern. I applied it, understood why it works (ref mutations don't trigger re-renders, so the ref always holds the latest value), and pushed the fix.

---

### 4. Expanding Routing Constraints and Presets (PR #653 — Issue: no linked issue)

**What I did first (no AI):**  
I went through the accessibility profiles (wheelchair, blind/low vision) and manually cross-referenced which `IssueType` hazards were missing from the `RoutingConstraint` mappings. I identified the gaps myself by reading the codebase.

**Where I used AI:**  
After I had a list of missing hazards, I wanted a second opinion on whether my additions were semantically correct:

> *"I'm adding REQUIRE_HANDRAILS and AVOID_SLIPPERY_SURFACES to the blind/low vision routing preset. Does this make sense for this accessibility profile? I want to make sure I'm not mixing up mobility constraints with vision-related ones."*

AI confirmed the rationale and noted that slippery surfaces are indeed relevant to low-vision users who can't detect them visually. This gave me confidence to proceed.

**When I did NOT take AI's suggestion:**  
AI also suggested expanding `IssueType.validFor` to include `STAIR` for the `HANDRAIL_TOO_LOW` issue type. I realized this was a larger, user-facing change that deserved its own PR. The reviewer later made the same comment. So I reverted that part and kept the PR scoped. This was a case where I actively overrode AI's suggestion based on my own judgment about PR scope.

---
