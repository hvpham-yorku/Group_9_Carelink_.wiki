# Overview

The Teams page is made from the Oversight, Visibility and Boundaries big user story. Its functionality is to provide required information about which caregivers are on the team and what patients are on the team.

The goal for iteration 3 was to add the feature to switch between multiple teams and improve UI.

## Features Implemented in Iteration 3

- Ability to switch between team (incase the user is apart of more than 1 team).
- Edit Team Details (Primary Caregivers only)
- Improved UI 

## Design Decisions

1. Overall Page

The entire page UI was redesigned.

Reason: To provide UI consistency throughout the website, before the teams page would look out of place compared to the other pages in the website.

2. Stat Cards

4 Stat Cards that can be found at the beginning of the page, displaying: Amount of Team Members and Patients, User Role and Team Join code.

Reason: Before it was made clear that finding this information was tedious for the user, so the cards were added for ease of use.

3. Teams List and Patients List

Teams and Patient list both were redesigned, to display important team information.

Reason: Keep consistency throughout the website

4. Edit Team Details

We noticed while developing the teams page that the user should have the ability to edit their team, so a modal containing options to edit: Team name, roles, remove member and add tags was made.

Reason: The editing options made the page even longer, so the editing part was turned into a button that displays a modal with all the options when clicked.

## Technical Implementation

### Language and FrameWorks used:
* React + Typescript
   * Bootstrap (layout + styling)
* Lucide React (icons)

### Components used:
* JoinTeam.tsx
* PatientForm.tsx
* PatientList.tsx 
* TeamList.tsx
* EditTeam.tsx