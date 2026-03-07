# **Overview**

***

The Notes page is built from Shift Handoff & Care Communication Big user story. The purpose is to support caregivers who work rotating shifts with little or no overlap. This page provides a lightweight care log where caregivers can write quick notes about what happened during a shift so the next caregiver has context, continuity, and clarity.

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/397dc89a-f34d-42c2-8bee-2a25754ce18c" />

The design is intentionally minimal and easy to learn, prioritizing fast entry, quick review, and strong visibility of what happened and when.

CareLink itself is designed as a lightweight coordination system for home-care environments where multiple caregivers collaborate around a shared patient workspace and need reliable shift communication.
***
## User Stories Supported:

From Big User Story 3: Care Communication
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
## Major Changes in Iteration 2:

Iteration 2 focused primarily on backend integration, database workflow, and improving data organization across the application, rather than introducing new user-facing features.

# Database Integration:

The Notes feature was updated to integrate with the shared backend database implemented during this iteration. Instead of relying only on browser localStorage, notes are now structured to support centralized persistence through the application database.

This enables:
* Shared access to notes across caregivers
* Consistent data storage across devices
* Alignment with the broader CareLink data model implemented by the backend 

# Tag Badge Changes:

In Iteration 1, tag badges were color-coded to visually differentiate note categories.

Due to database and data-model constraints during backend integration, the tag color system was removed for Iteration 2. Tags are still displayed, but they are now presented as standard text badges without color differentiation.

This change simplified the data structure and avoided inconsistencies between frontend rendering and stored database values.

# Code Structure Adjustments:

Some structural adjustments were made to better align with the project’s shared architecture and data model:
* Notes are now structured to match the shared Note data type
* Timestamp handling was aligned with database formatting
* Timeline grouping logic was slightly adjusted to ensure consistent ordering when notes are retrieved from persistent storage

These changes improve maintainability and ensure compatibility with backend persistence.

***

## Design Decisions:

1. Timeline Grouping by Day

Instead of one long list, notes are grouped into day sections (“Friday, February 13, 2026”).
* Caregivers often review notes by “what happened today / yesterday”
* Grouping improves scanning and avoids mixing unrelated days.

2. Two-Panel Layout: Timeline + Editor

The page is split into:
* Left panel: timeline view of notes (organized + searchable by scanning)
* Right panel: editor for creating and updating notes
* Users can quickly browse while keeping editing available without navigation
* Matches the “logbook” mental model: history on left, writing on right

3. Tag System for Quick Categorization

Tags such as Medical, Vitals, Mood, Nutrition, Activity, and General help caregivers quickly categorize shift information.

While color-coding was removed during Iteration 2, the tagging system still supports fast identification of note types.

***

## Technical Implementation:

Language & Frameworks Used
* Built using React + TypeScript
* Uses React hooks for state and lifecycle management
* useState for notes, selected note, and editor fields
* useEffect for persistence and editor syncing
* useMemo for efficient selection and timeline grouping
* useRef for managing the “Saved” flash timer without re-render issues

## Data Model:

A note is represented by:
* id (generated locally or by backend)
* title
* content
* tag
* updatedAt (timestamp used for sorting + grouping)

Persistence:

Iteration 1 used:
* localStorage
* STORAGE_KEY = "carelink_notes_v2"

Iteration 2 introduces support for:
* Database-backed persistence
* Notes retrieved through the shared backend service layer

Local storage may still be used temporarily for development or fallback purposes.

Sorting + Grouping Logic
* Notes are sorted by updatedAt (most recent first)
* Timeline groups are computed by converting timestamps into a day key (YYYY-MM-DD)

***

## Major Source Files

Page
* src/pages/Notes.tsx

Main feature implementation:
* timeline
* editor
* create/update/delete
* tags
* persistence
* grouping

# Reusable UI Components:

src/components/ui/Button.tsx
* Shared button component used across the app

src/components/ui/CustomSection.tsx
* Shared layout section component for consistent page structure


Layout / Navigation

src/components/ui/SideBar.tsx
* Navigation links for all app pages (including Notes)

src/components/Layout.tsx
* Wraps the application layout using the sidebar + routed content via Outlet

# Notes Feature Components:

The Notes feature was further modularized into smaller reusable components to improve maintainability and separation of concerns. These components handle different parts of the note creation, display, and timeline logic.

src/features/notes/CareTimelineContainer.tsx
* Main container responsible for organizing notes into timeline groups and rendering the timeline layout.

src/features/notes/NewNoteContainer.tsx
* Manages the creation workflow for new notes and connects the editor with the timeline.

src/features/notes/NoteForm.tsx
* Form component used for creating and editing notes (title, content, and tag fields).

src/features/notes/NoteItem.tsx
* Represents an individual note displayed inside the timeline.

src/features/notes/NoteList.tsx
* Renders the list of notes within each grouped timeline section.

src/features/notes/NoteHeader.tsx
* Displays metadata for a note including title, tag, and timestamp.

src/features/notes/noteUtils.ts
* Utility functions used for sorting notes, grouping by day, and formatting timestamps.

src/types/Note.ts
* Defines the TypeScript data structure used for a note across the application.

***

# Packages / Dependencies Used 
* react – core UI framework
* react-router-dom – routing + navigation
* bootstrap – styling via Bootstrap classes
* Testing packages (Vitest / Testing Library) 

***

## Issues Not Fully Resolved in Iteration 2:

Several planned improvements were not completed during this iteration due to time constraints and the focus on database integration:

* Tag badge color system could not be maintained during database transition
* Filtering and search features are not yet implemented

These limitations do not prevent basic note creation and viewing but will be addressed in future iterations.

***

## Planned Improvements for Iteration 3

Iteration 3 will focus on expanding functionality and improving UI features after the backend foundation established in Iteration 2.

Planned improvements include:
1. Author tracking (which caregiver wrote the note)
2. Search and filtering (by tag, keyword, or date)
3. Multiple tags per note
4. Tag activity summaries (e.g., number of medical notes in last 24h)
5. Improved multi-user synchronization
6. Additional UI enhancements to improve note scanning

Iteration 3 will prioritize usability improvements and feature expansion, now that core data persistence and architecture are in place.