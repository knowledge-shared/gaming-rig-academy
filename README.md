# v0.2 — Anime visual edition

Three-series visual refresh: added My Hero Academia and crossover artwork alongside the existing One Punch Man and Jujutsu Kaisen panels. No changes to lessons, trivia, checklists or progress logic.

Current development release. Previous v0.1 documentation and history follow below.

## v0.2 changelog

- Added ten locally hosted AI-generated One Punch Man, Jujutsu Kaisen and My Hero Academia fan-art panels across all phases, lessons and reference guides.
- Removed the initially proposed C/B/A/S ranks and gamified labels during v0.2 development. Anime is a visual theme only; practical progress indicators remain.
- Retained original photograph, checklist IDs, progress storage, lessons, trivia and sources.
- Added shared hero stylesheet and WebP artwork under `assets/`. Upload this folder too.
- Unofficial fan project; character rights remain with their owners. Public redistribution may require permission.
- Browser rendering and external links remain to be audited.

# Thomas’s Gaming Rig Launch Academy

**Version 0.2 — Anime visual edition | December 7, 2026**

A self-paced Windows 11 Home gaming and technology adventure for Thomas and Dad. The goal is to get gaming safely first, then develop computer literacy, security habits and creative skills.

[Open the academy](https://knowledge-shared.github.io/gaming-rig-academy/)

## Current capabilities

- 14 missions, including a deferred Steam mission; 64 checklist steps and corresponding individual Learn more pages.
- Four learning phases, phase progress indicators and a first-playable Minecraft milestone. Steam is excluded from active completion progress.
- 60 optional reveal-answer trivia questions covering technology pioneers, history, hardware, software, acronyms, gaming and security. Each has a topic-specific reference; the standalone index collects all questions.
- Seven standalone references: Computer & Digital Security, Hardware, Computer Specifications, Troubleshooting, Glossary, Sources & Further Reading, and Tech Trivia.
- Personalized homepage with the supplied local photograph; responsive static HTML design.
- Windows setup, updates, AMD drivers, administrator/standard accounts, Microsoft Family Safety, Edge safety, display configuration, Minecraft and Epic Games.
- Existing iCloud Mail, Gmail and Proton Mail accounts; Thunderbird guidance, optional Outlook, authentication and recovery. Proton Bridge requires an eligible paid plan.
- Minecraft Redstone, Scratch, hardware literacy and maintenance; Steam deferred until age eligible.
- Browser-local checklist progress, JSON progress export/import, print and reset controls. No backend or account required for the academy itself. Progress is not automatically synchronized across devices.
- Topic-specific Wikipedia background reading and official/institutional resources. Official provider documentation governs configuration and eligibility.

## Mission roadmap

| Phase | Missions |
| --- | --- |
| 1 — First launch | 01 Unbox the beast; 02 Meet Windows 11; 03 Update mission; 04 Build your digital home; 05 Unlock the display; 06 Minecraft headquarters; 07 Epic Games launchpad |
| 2 — Digital responsibility | 08 Safe Internet Exploration (Edge); 09 Security and recovery; 10 Email headquarters |
| 3 — Become a creator | 11 Minecraft Redstone engineering; 12 Scratch coding lab; 13 Know your machine |
| 4 — Future expansion | 14 Steam at 13 (deferred) |

## Deploy to GitHub Pages

1. Extract the complete release ZIP locally.
2. Open the existing `knowledge-shared/gaming-rig-academy` repository. Upload the extracted contents to its existing publishing root, preserving the `learn/` folder. Do not upload the ZIP itself or wrap the files in another directory.
3. Replace matching files. Keep any unrelated repository configuration, such as `.github/` or `CNAME`, if present.
4. Commit with `v0.1 - Consolidated academy with tech trivia and changelog`.
5. Wait for GitHub Pages to deploy, then open the academy link above and refresh. Test navigation, answer reveals, checklist saving and progress export/import.

No intermediate releases are required. The local storage key `rig-academy-v1` is intentionally retained for compatibility; export existing progress before updating. Older browser-specific steps may not carry over.

## File layout

```text
index.html                 Main academy
andromeda-hero.jpeg        Supplied computer photograph
security.html              Security handbook
hardware.html              Hardware guide
specifications.html        Computer specifications
troubleshooting.html       Troubleshooting guide
glossary.html              Technical glossary
sources.html               Source library
trivia.html                All 60 trivia questions
learn/                     64 individual lesson pages
README.md                  This guide and changelog
```

## Changelog

Earlier labels below identify development snapshots, not formal releases or confirmed Git commits. History is reconstructed from the retained packages and project decisions.

| Development snapshot (oldest first) | Added or changed |
| --- | --- |
| Initial academy | Windows 11 Home setup, interactive checklist, browser-local progress, individual lesson pages (44), remote manufacturer photo. |
| Sources edition | Expanded source references and lesson navigation; 44 lesson pages. |
| Learning edition | Expanded educational material to 49 lesson pages; refined Learn more guidance. |
| Edge edition | 54 lesson pages; Edge and Microsoft Family Safety in place of Firefox; removed Roblox, added Scratch and Redstone; no Xbox console setup required. |
| Former v1.1 | Replaced remote hero with the supplied local JPEG; preserved lesson content and progress key. |
| Former v1.2 | Thomas and Dad personalization; email mission; standalone security handbook; 13 missions and 60 lesson pages; expanded Wikipedia and institutional references. |
| Former v1.3 | Revised email mission for existing Apple, Google and Proton accounts; Thunderbird, optional Outlook and email-client safety; 60 lesson pages retained. |
| v0.1 consolidated | Reset version scheme for pre-Christmas development; reorganized into four phases with gaming first; 14 missions and 64 lesson pages; dedicated Redstone and hardware learning; phase milestones; six reference guides; Steam excluded from active progress. |
| v0.1 trivia | Added 60 optional questions across all 14 missions, revealable answers, explanations and sources; seventh reference guide (trivia index). |
| v0.1 documentation | Expanded README with capability inventory, deployment instructions, historical changelog, audit notes and release roadmap. No website behavior changed in this documentation revision. |

| v0.2 (current) | Added locally hosted One Punch Man, Jujutsu Kaisen and My Hero Academia artwork and shared styling; removed experimental ranks and gamified labels; preserved all learning content and functional progress tracking. |

## Release roadmap

- **v0.1:** Consolidated development edition.
- **v0.2:** Current edition; anime artwork without rankings.
- **v0.2, v0.3, etc.:** Pre-Christmas refinements as needed.
- **v1.0:** Planned official release on December 25, 2026.
- **v1.0.1, etc.:** Post-release corrections; **v1.1, etc.:** incremental enhancements; **v2.0:** major redesign if needed.

## Validation and privacy

This package was checked for 64 checklist inputs, 64 lesson files, 60 trivia index entries and resolvable relative HTML links. External destinations and factual claims have not all been independently audited; live GitHub deployment, browser interaction and physical iOS testing remain to be checked. Before v1.0, verify source links, account policies, instructions and progress behavior on target devices.

The GitHub Pages site is public. Do not publish email addresses, passwords, recovery keys, serial numbers or other private information. Thomas’s first name and the supplied photograph are intentionally included. Review them before publication.
