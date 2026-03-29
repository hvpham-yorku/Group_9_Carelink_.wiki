# ITR3 ‐ Account Settings Page

## Overview
The Account Settings Page falls under the Boundaries big user story. Its function is to provide users with their personal account information when they access the application. The page gives users a good overview of their personal information that is on the website.

For Iteration 3, the page is designed to be simple allowing users to quickly navigate and use the page.

---

## User Story Supported

> - Boundaries

> As a user, I want to be able to see my information that is being used on the website.

---

## Features Implemented in Iteration 3

- User can view their first name, last name, username, password, email, phone number and job title on the Account Settings page

---

## UI Design Decisions

### 1. Card-Based Layout

The interface uses a single centered card layout to:

* Keep the user focused
* Provide a clean, minimal structure

Content is grouped into different sections using borders.

### 2. Clear Visual Hierarchy

The page is structured to guide the user naturally:

1. Header
2. Profile summary
3. Personal details
4. Contact & role
5. Danger zone

**Reasoning:**

* Most important actions (saving) are always visible at the top
* Less frequently used or destructive actions are at the bottom

### 8. Soft Visual Styling

The design uses:

* Light backgrounds
* Rounded corners
* Minimal shadows

**Reasoning**

* Friendly, approachable interface
* Avoids harsh contrasts

### 10. Danger Zone Isolation

The Delete Account section is:

* Visually separated (light red background)
* Color-coded (red icon and text)
* Positioned at the bottom

**Reasoning**

* Prevents accidental interaction
* Clearly signals risk
* Follows common UX safety patterns

### 12. Minimalism & Focus

The UI avoids unnecessary elements:

* No sidebars or distractions
* Limited color palette
* Clean typography

**Reasoning**

* Faster task completion

This UI design emphasizes **clarity, simplicity, and easy user navigation**, ensuring users can quickly update their information.

---

### Components Used
* AccountSettings.tsx, which is the main Account Settings page component

---

## Technical Implementation

### Language and FrameWorks used:
* TypeScript (Language)
* React.js (Framework)
* Bootstrap (Formatting and Design)
* Vitest (Tests)
* Supabase (Database)