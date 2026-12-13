<div align="center">

# 🎬 B-roll Library

**Find a clip. Save it once. Reuse it across projects.**

A Codex skill for sourcing B-roll during video creation and editing, with one persistent footage library and two approved sources.

[Workflow](#how-it-works) · [Installation](#installation) · [Usage](#usage) · [Sources](#footage-sources)

</div>

---

## Overview

B-roll Library gives Codex a consistent way to find supplemental footage for your videos. It searches your saved clips first, downloads suitable missing footage from **PlayPhrase** or **Clip Cafe**, and keeps new clips in the same **B-rolls** folder for future projects.

The library grows through real editing work: each download serves the current video and becomes available for later edits.

## How it works

```mermaid
flowchart TD
    A[Video needs B-roll] --> B[Search the saved library]
    B --> C{Suitable clip available?}
    C -- Yes --> D[Reuse the saved clip]
    C -- No --> E[Search PlayPhrase and Clip Cafe]
    E --> F[Download suitable footage]
    F --> G[Save in the same B-rolls folder]
    G --> H[Record source and clip details]
    D --> I[Use the clip in the video]
    H --> I
```

- **Library first:** Search existing filenames and metadata, then inspect promising clips for visual fit.
- **One persistent folder:** Create `B-rolls` with the first download and reuse that location across projects.
- **Focused sourcing:** Find footage that matches the subject, action, mood, orientation, duration, and quality of the edit.
- **Fewer duplicates:** Check source IDs, URLs, or file hashes before downloading the same clip again.
- **Searchable records:** Keep clip details and source information alongside the library.
- **Reusable originals:** Retain library files when creating editor-specific copies or proxies.

## Footage sources

| Source | Website |
| --- | --- |
| PlayPhrase | [pk.playphrase.me](https://pk.playphrase.me/) |
| Clip Cafe | [clip.cafe](https://clip.cafe/) |

When the library has no suitable footage, the skill uses these two sources. If a clip is unavailable or a site cannot be accessed, Codex explains the gap and asks before expanding the sources or making a purchase.

## Installation

Copy this repository into a folder named `b-roll-library` inside your Codex skills directory. The default location is `~/.codex/skills`; use your configured `CODEX_HOME/skills` directory if you have one.

For a default Windows setup, run this in PowerShell:

```powershell
git clone https://github.com/Vampire883/b-roll-library.git "$env:USERPROFILE\.codex\skills\b-roll-library"
```

The installed structure should look like this:

```text
b-roll-library/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── README.md
```

Start a new Codex session after installation so the skill can be discovered.

## First-time setup

Choose the persistent destination for your footage, for example:

```text
D:\B-rolls
```

Tell Codex your chosen location before the first download. The skill records that destination in its local settings and creates the folder when footage is first needed. Installing the skill alone does not create or populate a footage library.

**Current configuration:** PlayPhrase and Clip Cafe are already selected. The library location is chosen by each user.

Keep personal storage paths in your local installation when sharing or contributing to this repository.

## Usage

The skill is available for automatic selection when a video creation or editing task needs B-roll. You can also invoke it explicitly:

```text
Use $b-roll-library to find B-roll for this video.
Search my saved library first, then download suitable missing clips.
```

Example editing request:

```text
Edit this 60-second video and add B-roll where it supports the narration.
Use D:\B-rolls as my persistent library. Reuse suitable saved clips
before searching PlayPhrase and Clip Cafe.
```

Roman Urdu example:

```text
Is video mein jahan zarurat ho B-roll add karo. Pehle meri saved
library check karo; suitable clip na mile to PlayPhrase ya Clip Cafe
se download karke usi B-rolls folder mein save karo.
```

## Library records

Codex maintains a lightweight index inside the footage library with:

| Detail | Purpose |
| --- | --- |
| Relative filename | Locate the saved video |
| Source page and asset ID, when available | Trace the clip and avoid duplicate downloads |
| Subject and action keywords | Find footage for later projects |
| Duration, dimensions, and orientation | Match footage to the edit |
| Available license or attribution details | Preserve source context |

The index format can suit the tools available in the session. Existing clips remain searchable even when the index needs rebuilding.

## Requirements and scope

This repository contains skill instructions and Codex interface metadata. Searching websites, downloading footage, inspecting media, and editing videos use the tools and access available in your Codex session. A bundled downloader or video editor is not included.

Downloads follow the websites' supported methods and access requirements. Movie and television footage may carry copyright restrictions; check the permissions for your intended use. This skill does not grant rights to third-party footage.

## Repository guide

| File | Role |
| --- | --- |
| [SKILL.md](SKILL.md) | Sourcing workflow, approved sources, and library settings |
| [agents/openai.yaml](agents/openai.yaml) | Skill display name and interface description |

## Contributing

Suggestions and focused improvements are welcome through issues or pull requests. Keep the core workflow intact: **search the library first, source missing footage from the approved websites, and save it to the same persistent folder.**