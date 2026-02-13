# **Overview**

***

The Notes page is built from Shift Handoff & Care Communication Big user story.The purpose is to support caregivers who work rotating shifts with little or no overlap. This page provides a lightweight care log where caregivers can write quick notes about what happened during a shift so the next caregiver has context, continuity, and clarity.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/c684e82f-5437-490b-936e-e284332f47f9" />

The design is intentionally minimal and easy to learn, prioritizing fast entry, quick review, and strong visibility of what happened and when.

***
## User Stories Supported:

From Big User Story 3: Shift Handoff:
* As a caregiver, I want to write a basic note about a shift so that the next caregiver has context.
* As a caregiver, I want notes to be time-stamped so that events are clear.

***
## Features Implemented in Iteration 1:

* Create notes (title & content) using the editor and Save button
* Update/edit notes (select an existing note from the timeline and re-save)
* Delete notes (from timeline entry or from editor while selected)
* Automatic local persistence using localStorage (notes remain after refresh)
* Timeline-style display, **grouped by day** for readability
* Tagging system per note - Tags: Medical, Vitals, Mood, Nutrition, Activity, General
* Color-coded tag badges for quick scanning
* Accessibility improvements
* Save Button shows "Saved" message for 5 seconds

***
## Design Decisions

1. Timeline Grouping by Day

Instead of one long list, notes are grouped into day sections (“Friday, February 13, 2026”)

* Caregivers often review notes by “what happened today / yesterday”
* Grouping improves scanning and avoids mixing unrelated days.

2. Two-Panel Layout: Timeline + Editor

The page is split into:
* Left panel: timeline view of notes (organized + searchable by scanning)
* Right panel: editor for creating and updating notes

* Users can quickly browse while keeping editing available without navigation
* Matches the “logbook” mental model: history on left, writing on right

3. Tag Badges with Meaningful Colors

Tags like Medical/Vitals display as higher-urgency color (red) while Nutrition/Activity use (green), lastly we have General/Mood (blue) .

* Helps caregivers visually prioritize note types during shift change
* Faster than reading full note content when time is limited

***
## Technical Implementation

**Language & Frameworks Used**
* Built using React + TypeScript
* Uses React hooks for state and lifecycle management:useState for notes, selected note, and editor fields
* useEffect for persistence and editor syncing
* useMemo for efficient selection and timeline grouping
* useRef for managing the “Saved” flash timer without re-render issues

**Data Model**

* A note is represented by:
* id (generated locally)
* title
* content
* tag
* updatedAt (timestamp used for sorting + grouping)

**Persistence**
* Notes are stored using browser localStorage under:
* STORAGE_KEY = "carelink_notes_v2"
* Notes auto-save whenever the notes array changes.

**Sorting + Grouping Logic**
* Notes are sorted by updatedAt (most recent first)
* Timeline groups are computed by converting timestamps into a day key (YYYY-MM-DD)

***
## Major Source Files

**Page**
* src/pages/Notes.tsx
* Main feature implementation: timeline, editor, create/update/delete, tags, persistence, grouping

**Reusable UI Components**
* src/components/ui/Button.tsx
* Shared button component used across the app
* src/components/ui/CustomSection.tsx
* Shared layout section component for consistent page structure

**Layout / Navigation**
* src/components/ui/SideBar.tsx
* Navigation links for all app pages (including Notes)
* src/components/Layout.tsx
* Wraps the application layout using the sidebar + routed content via Outlet

***
**Packages / Dependencies Used (Relevant)**
* react (core UI framework)
* react-router-dom (routing + navigation)
* bootstrap (styling via Bootstrap classes like btn, badge, list-group, grid, etc)

(Testing packages Vitest/Testing Library are documented under the test section of the repo)

***
**Planned Improvements for Iteration 2**
* Add author tracking (who wrote the note) for accountability in multi-caregiver environments
* Add filters/search (by tag, keyword, or date range)
* Add backend persistence so notes sync across users/devices
* Add tag summary (counts of Medical notes in last 24h)
* Add Multiple tags Option for each Note