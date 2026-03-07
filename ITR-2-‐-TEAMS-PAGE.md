# Overview

The Teams page is made from the Oversight, Visibility and Boundaries big user story. Its functionality is to provide required information about which caregivers are on the team and what patients are on the team.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/c3bf186f-e2df-4ab0-9974-0cbc90009fb3" />

## Features Implemented in Iteration 2

- Join a Team by entering the team code
- Team Members list
- Patients list
- Add a Patient to the team

## Design Decisions

### 1. Overall Page Design

As of iteration 2, the overall design of the page is kept simple as functionality was prioritized during development.

### 2. Member Lists

Team Members and Patients list were added to display caregivers and patients currently in a team

### Reasoning:
- It is important to show how is on a team, for better communication

### 3. Join A Team

This section is designed to allow a caregiver to join any team, so long as they have the code for the team

### Reasoning:
- In order for caregivers to coordinate and work together on patients, a team system was developed

### 4. Add Patient

This section is designed to allow a caregiver to create a patient profile and add them to the team.

### Reasoning:
- Caregivers will need to look after patients, which is one of the core functionalities for this website

## Technical Implementation

### Language and FrameWorks used:
- Built using [React.js](http://react.js/) 

### Page:
- Teams.tsx is now connected to a database which dynamically displays the information on that specific team

### Components used:
- JoinTeam.tsx
- PatientForm.tsx
- PatientList.tsx 
- TeamList.tsx

## Planned Improvements (Iteration 3)

- Improved UI
- Ability to switch teams