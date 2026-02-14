<img width="2940" height="1612" alt="image" src="https://github.com/user-attachments/assets/61eeff7c-cac4-44d4-a7af-7b46624369ee" />

CareLink – Dashboard (Iteration 1)

Overview

The Dashboard serves as the central hub of the CareLink application.
It provides caregivers with a high-level overview of patient information, care activity, and navigation to other core modules of the system.

This version is UI-only and uses mock data. No backend or persistent storage is connected in Iteration 1.

Features Implemented

1. Page Header
	•	Application title: CareLink
	•	Subtitle: Home Care Dashboard
	•	Displays caregiver name and role
2. Patient Information Banner
	•	Patient name
	•	Relationship and age
	•	Medical conditions (visual badges)
	•	Emergency contact information
3. Statistics Cards
	•	Today’s Tasks
	•	Medications
	•	Next Appointment
	•	Care Notes

Each card displays summary data using mock values.
Certain cards are clickable and route to their respective pages.
4. Quick Actions

Provides shortcut navigation to:
	•	Task Manager
	•	Medication Tracker
	•	Patient Profile
5. Recent Activity Section

Displays mock recent actions:
	•	Completed tasks
	•	Medication logs
	•	Appointments
	•	Care notes
6. Today’s Plan

Includes:
	•	Medication schedule (checkbox UI)
	•	Upcoming appointments

These elements are static in Iteration 1.
Navigation

Routing is handled using React Router.

Clickable routes include:
	•	/task-manager
	•	/medication-tracker
	•	/notes
	•	/patient-profile
Technical Stack
	•	React (Vite)
	•	TypeScript
	•	Bootstrap (styling)
	•	React Router
	•	Vitest (unit testing)
Testing

Unit tests were created using Vitest.

Test coverage includes:
	•	Rendering of main title
	•	Rendering of subtitle
	•	Rendering of Quick Actions section
	•	Rendering of Today’s Med Schedule section

All tests pass successfully.
Future Improvements (Iteration 2)
	•	Connect dashboard to shared state
	•	Replace mock data with backend data
	•	Add real-time updates
	•	Improve responsiveness
	•	Add role-based access control
	•	Add loading and error statesAuthor

Neha
Dashboard – Group 9 CareLink