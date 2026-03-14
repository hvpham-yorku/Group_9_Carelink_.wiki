## Overview
The Medication Tracker page supports the Medication Tracking & Adherence big user story. Its purpose is to help caregivers track scheduled medications and clearly indicate whether a medication has been taken. This reduces missed doses and improves visibility during shift changes.

The page is designed to be simple, clear, and easy to use in high-pressure care environments.

<img width="1900" height="942" alt="image" src="https://github.com/user-attachments/assets/5dfffcd4-a2eb-4be2-9756-565af74e9790" />

## User Story Supported
As a caregiver, I want to view scheduled medications and mark them as taken so that I can ensure proper medication adherence and communicate completion to other caregivers.

## Features Implemented in Iteration 1
* Hardcoded medication schedule for demonstration 
* Checkbox to mark medication as “taken”
* Visual state change when medication is marked as taken (green indicator)
* Collapsible sidebar displaying all active medications
* Responsive layout consistent with the overall site theme

## Design Decisions
### 1. Replacing the “Taken” Button with a Checkbox
Originally, a button was used to mark medication as taken. During development, this was replaced with a checkbox.

**Reasoning**
* A checkbox better represents a completed state
* It aligns with task completion patterns on other pages
* It improves visual consistency across the application
* It makes the UI more intuitive

### 2. Collapsible Sidebar
A sidebar was introduced to display active medications.

**Reasoning**
* Improves visibility of all medications at once
* Reduces clutter on the main page
* Prepares the structure for future filtering and sorting features

### 3. State-Based Styling
When a medication is marked as taken:
* The row changes colour (green)
* The completion state is visually reinforced

This supports quick scanning and reduces cognitive load for caregivers.

## Technical Implementation
* Built using React.js functional components
* Used React state to manage medication completion
* Conditional rendering is used for visual state changes
* Sidebar implemented as a reusable component

## Features Implemented in Iteration 2
* Integrated medication data with the backend database so medications load dynamically for the selected patient
* Added the ability to add new medications through a medication form modal
* Implemented editing functionality allowing caregivers to update existing medication information
* Displayed detailed medication information, including dosage, frequency, and scheduling details
* Improved the medication list layout to better organize active medications and schedules
* Added component testing to ensure medication components render correctly and respond to user interaction

## Design Decisions
### 1. Using a Modal for Adding and Editing Medications
Instead of navigating to a separate page, medication creation and editing were implemented using a modal.

**Reasoning**
* Keeps the caregiver within the medication page workflow
* Reduces navigation steps when managing medications
* Allows quick updates without disrupting the user’s context
* Maintains a cleaner interface by keeping forms hidden until needed

### 2. Reusable Medication Components
The medication interface was divided into multiple reusable components, including:

* ActiveMedicationCard
* MedicationDetailsCard
* MedicationScheduleItem
* MedicationFormModal

**Reasoning**
* Improves code organization and readability
* Makes components reusable across different medication views
* Simplifies future feature additions, such as filtering or reminders
* Allows individual components to be tested independently

### 3. Database-Driven Medication Data
Medication information is now retrieved from the backend database rather than being hardcoded.

**Reasoning**
* Ensures medication data is consistent across the application
* Allows caregivers to dynamically add and update prescriptions
* Prepares the system for future features such as medication logs and reminders

## Technical Implementation
* Connected the medication page to the prescriptions table in Supabase
* Used React hooks (useState, useEffect) to manage medication state and data loading
* Implemented form handling for adding and editing medications
* Added component-level tests using Vitest and React Testing Library
* Tested rendering and interaction behaviour for medication UI components

## Planned Improvements (Iteration 3)

* Replace hardcoded data with a customizable feature
* Add time-based reminders
* Add filtering by time of day
* Add medication history tracking
