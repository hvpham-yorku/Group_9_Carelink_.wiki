The Notes page is part of the Shift Handoff & Care Communication big user story and serves as a lightweight communication system between caregivers working rotating shifts.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/d19d836c-c643-4e2b-9b6f-7118d35d6627" />

Iteration 3 focused on finalizing the feature set, improving usability, and enhancing UI clarity, building on the backend integration completed in Iteration 2.

The goal of this iteration was to transform the Notes page from a basic logging system into a more structured, interactive, and visually guided care communication tool.

The system now better supports:

	* Prioritization of important information (urgent notes)
	* Faster navigation through notes
	* Improved visibility of daily activity
	* A more intuitive editing workflow

CareLink continues to function as a collaborative caregiving platform, where multiple caregivers interact with shared patient data in a clear and efficient way.

******

## User Stories Supported

From Big User Story 3: Care Communication

	As a caregiver, I want to write notes so the next caregiver has context
	As a caregiver, I want notes to be time-stamped
	As a caregiver, I want to quickly identify important (urgent) notes
	As a caregiver, I want to filter and search notes to find relevant information faster

*******

### Major Improvements in Iteration 3

1. Stats Dashboard (New)

Two key summary cards were introduced:

Today’s Notes: Displays number of notes created today, Clicking filters timeline to today’s notes
Urgent Notes: Displays number of urgent notes, Clicking prioritizes urgent notes at the top of the timeline

This provides quick situational awareness without scanning the full timeline.


2. Urgent Notes System 

A new isUrgent property was introduced.

	* Notes can be marked as urgent (UI-level support implemented)
	* Urgent notes are:
	* Prioritized at the top when toggled
	* Highlighted visually (soft orange styling)


3. Search & Time Filtering (New)

Added:

	* Search bar
	* Filters notes by title, content, category, or caregiver name
	* Time filter dropdown
	* Today
	* Past week
	* Past month
	* Past year

This significantly improves usability when the number of notes grows.

4. Side-by-Side Editor Layout (Major UX Upgrade)

Instead of a modal popup:

	 Timeline shifts to the left
	 Editor opens on the right

Benefits:Users can read existing notes while writing

	 No context switching
	 Matches real-world “logbook” behavior

When editor closes Layout returns to full-width timeline



5. Improved Visual Design

Several UI improvements were introduced:

	* Soft color palette (green/blue tones)
	* Highlighted search + filter inputs
	* Enhanced spacing and readability
	* Cleaner typography hierarchy
	* Icon-based stat cards using Lucide icons

The design now aligns more closely with the Figma vision while remaining simple and accessible.

******

### Design Decisions (Iteration 3)

1. Urgent Notes as a Priority System

Instead of filtering out non-urgent notes:

	* Urgent notes are sorted to the top
	* Other notes remain visible

Reasons: 

Caregivers still need full context
Avoids hiding potentially important information


2. No Multiple Tags 

Final decision: Not implemented

Reasons: Required database schema changes
	 Increased complexity in UI and filtering logic
	 Not essential for core functionality

Conclusion: Single category per note is sufficient for current scope


3. Stats Cards Instead of Complex Dashboards

Instead of heavy analytics Lightweight stat cards were used

Reasons: Faster to scan
         Easier for non-technical users
	 Matches real caregiver workflow

*******

# Technical Implementation

## Framework & Tools
	* React + TypeScript
        * Bootstrap (layout + styling)
	* Lucide React (icons)
	* React hooks:
	* useState
	* useEffect
	* useMemo
	* useRef


## New State Additions
	* isUrgent → controls urgent note behavior
	* sortMode → toggles urgent prioritization
	* timeFilter → controls time-based filtering
	* searchTerm → controls text filtering
	* isEditorOpen → controls layout shift


## Filtering & Sorting
	* Notes filtered by: search input & selected time range
	* Urgent sorting: urgent notes first then sorted by newest


## Layout Behavior

Dynamic layout:
	* Normal → full-width timeline
	* Editing → split layout (timeline + editor)

### Page
	* src/pages/Notes.tsx
	* Main logic (state, filtering, layout, stats)


### Existing Components (Updated)

    * Supports urgent highlighting (UI logic)
	* NewNoteContainer.tsx
	* Converted from modal → side panel editor
	* NoteForm.tsx
	* Supports urgent flag (UI-ready)
	* NoteItem.tsx
	* CareTimelineContainer.tsx
	* Works with sorted/filtered notes


## Packages / Dependencies
	* react
	* react-router-dom
	* bootstrap
	* lucide-react
	* vitest / testing-library

*****
Iteration 3 focused on turning a functional feature into a usable product.

Key achievements:
	* Strong separation of components
	* Clean and scalable structure
	* UI aligned with real-world caregiver workflow
	* Balance between simplicity and functionality

Biggest learning points:

	* UI/UX decisions are just as important as backend logic
	* Building frontend-ready features helps parallel team development
	* Consistency across pages is critical for a professional product

Overall, the Notes feature successfully evolved into a core communication tool within CareLink, supporting clarity, continuity, and efficiency in caregiving workflows.

******

## Future Improvements (Post-Project)
* Real-time updates across users
* Notifications for urgent notes
* Advanced filtering (by caregiver, category combinations)
* Mobile optimization
