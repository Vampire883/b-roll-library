---
name: b-roll-library
description: Source B-roll for video creation or editing by searching the user's persistent B-rolls library first, then downloading missing footage from their two chosen websites. Use when the requested video needs supplemental footage.
---

# B-roll Library

Maintain one reusable footage library across the user's video projects. When an edit calls for B-roll, find suitable saved clips before downloading more.

## User settings

- Approved source websites: PlayPhrase at `https://pk.playphrase.me/` and Clip Cafe at `https://clip.cafe/`. Use these two sources when suitable footage is missing from the library.
- Persistent library location: the user has requested a folder named `B-rolls` on a drive but has not yet specified a drive or parent path.

Before the first download, obtain the missing library location. Clarify whether the destination is a local drive or a cloud drive if needed. Do not choose a storage location on the user's behalf. Once the user supplies it, replace the location entry with the exact persistent destination so future sessions reuse it without asking again. The source websites above are already confirmed.

## Find and use footage

1. Identify the shots needed for the current edit: subject, action, mood, orientation, usable duration, and quality.
2. Search the configured library first whenever it exists, including from the first project onward. Search descriptive filenames and any saved metadata, then inspect promising clips or representative frames to assess their actual fit. Reuse suitable footage.
3. If suitable footage is missing, search the two approved websites. Download only clips useful for the current task, using supported download methods and the tools available in the session. If neither site has a suitable clip or access is blocked, explain the gap and ask before broadening the sources or making a purchase.
4. Immediately before the first successful download, create the configured `B-rolls` folder if absent. Put every downloaded B-roll video in this same persistent library; do not create a new library for each project or session. If the destination is unavailable, resolve that destination rather than silently saving a second library elsewhere.
5. Give clips descriptive names with the source and asset ID when available. Check existing IDs, source URLs, or file hashes to avoid duplicate downloads. Verify the saved file is a usable video before recording it as available.
6. Keep a lightweight searchable index inside the library with each clip's relative filename, source page, source asset ID if available, subject/action keywords, duration, dimensions/orientation, and available license or attribution details. Add entries for new clips while preserving existing entries. If the index is missing or stale, inspect the files directly and repair it as needed.
7. Use the selected clips in the requested edit, retaining the library originals. Project copies or proxies may be created when the editor requires them. Mention the downloaded or reused clips and their library location when reporting the edit's outcome.

Creating or configuring this skill alone does not require downloading footage or creating an empty footage library. Create the library when the first footage download is needed, as requested by the user.

