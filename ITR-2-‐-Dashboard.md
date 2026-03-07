#ITR2:

# Overview

Iteration 2 focused on connecting the Dashboard to the backend and transitioning the page from mock UI data to real application data.

In Iteration 1, the dashboard was a UI-only implementation that displayed static mock data to demonstrate the layout and user interface. During Iteration 2, the dashboard was updated to retrieve and display real data from the backend database.

This allows the dashboard to reflect real caregiver activity such as tasks, medications, and care notes, making the page functional instead of purely visual.

The dashboard continues to serve as the central hub of the CareLink application, providing caregivers with a quick overview of patient care activity and navigation to other modules of the system.

## Features Implemented

### 1. Backend Data Integration

The dashboard now retrieves real data from the backend database instead of using mock values.

This includes:

- Task completion data
- Medication tracking data
- Care notes data
- Patient information

The dashboard statistics cards update automatically based on data stored in the database.

### 2. Patient Information Banner

The patient banner now loads real patient information instead of hardcoded values.

Displayed information includes:

- Patient name
- Age
- Medical conditions (when available)
- Emergency contact information

The patient data is retrieved from the backend when the dashboard loads.

### 3. Statistics Cards

The statistics cards now display real data instead of mock values.

Cards include:

- Today’s Tasks
- Medications
- Next Appointment
- Care Notes

Each card calculates its values based on data retrieved from the backend database.

### 4. Recent Activity

The Recent Activity section now reflects real caregiver actions stored in the system.

Examples include:

- Completed tasks
- Logged medications
- Newly created care notes

This helps caregivers quickly see recent updates to patient care.

### 5. Today’s Medication Schedule

The medication schedule now displays real medication data linked to the Medication Tracker.

Each medication entry shows:

- Medication name
- Scheduled time
- Status (taken or not taken)

The schedule updates automatically based on database data.

### 6. Upcoming Appointments

The dashboard includes a section for upcoming patient appointments.

If appointments exist in the database, they will be displayed here. Otherwise, the dashboard displays a placeholder message.

### 7. Quick Actions

Quick action buttons provide shortcuts to major system modules:

- Task Manager
- Medication Tracker
- Patient Profile

These buttons allow caregivers to quickly navigate to frequently used features.

## Navigation

Routing continues to be handled using React Router.

Available routes include:

- /dashboard
- /task-manager
- /medication-tracker
- /notes
- /patient-profile

The dashboard serves as the primary landing page after login.

## Technical Stack

- React (Vite)
- TypeScript
- Bootstrap
- React Router
- Supabase (PostgreSQL backend)
- Vitest (unit testing)

## Testing

Testing was performed using Vitest.

Test coverage includes:

- Rendering of dashboard components
- Rendering of statistics cards
- Rendering of quick action buttons
- Rendering of medication schedule section
- Rendering of patient information banner

## Improvements from Iteration 1

Compared to Iteration 1, the dashboard now includes:

- Backend database integration
- Real data replacing mock data
- Dynamic statistics cards
- Real medication schedule display
- Real activity updates
- Improved component structure

These improvements transition the dashboard from a prototype UI into a functional system component.

## Future Improvements (Iteration 3)

- Add real-time updates for tasks and medications
- Improve dashboard responsiveness
- Add loading and error states
- Expand appointment scheduling functionality
- Implement role-based access control

## Author

Neha  
Dashboard – Group 9 CareLink
#ITR1: 
# Overview

The Dashboard serves as the central hub of the CareLink application.
It provides caregivers with a high-level overview of patient information, care activity, and navigation to other core modules of the system.

This version is UI-only and uses mock data. No backend or persistent storage is connected in Iteration 1.

<img width="1281" height="893" alt="image" src="https://github.com/user-attachments/assets/bae21319-9555-4cfd-afe4-d0ec535114ae" />
<img width="1291" height="827" alt="image" src="https://github.com/user-attachments/assets/60ff1423-a479-4862-a737-636381f251b6" />

## Features Implemented

### 1. Page Header
- Application title: CareLink
- Subtitle: Home Care Dashboard
- Displays caregiver name and role

### 2. Patient Information Banner
- Patient name
- Relationship and age
- Medical conditions (visual badges)
- Emergency contact information

### 3. Statistics Cards
- Today’s Tasks
- Medications
- Next Appointment
- Care Notes

Each card displays summary data using mock values.
Certain cards are clickable and route to their respective pages.

### 4. Quick Actions

Provides shortcut navigation to:
- Task Manager
- Medication Tracker
- Patient Profile

### 5. Recent Activity Section

Displays mock recent actions:
- Completed tasks
- Medication logs
- Appointments
- Care notes

### 6. Today’s Plan

Includes:
- Medication schedule (checkbox UI)
- Upcoming appointments

These elements are static in Iteration 1.
- Navigation

- Routing is handled using React Router.

### Clickable routes include:
- /task-manager
- /medication-tracker
- /notes
- /patient-profile

## Technical Stack
- React (Vite)
- TypeScript
- Bootstrap (styling)
- React Router
- Vitest (unit testing)

## Testing

Unit tests were created using Vitest.

### Test coverage includes:
- Rendering of main title
- Rendering of subtitle
- Rendering of Quick Actions section
- Rendering of Today’s Med Schedule section

## Future Improvements (Iteration 2)
- Connect dashboard to shared state
- Replace mock data with backend data
- Add real-time updates
- Improve responsiveness
- Add role-based access control
- Add loading and error statesAuthor

Neha
Dashboard – Group 9 CareLink