## Overview
The Medication Tracker page supports the Medication Tracking & Adherence big user story. Its purpose is to help caregivers track scheduled medications and clearly indicate whether a medication has been taken. This reduces missed doses and improves visibility during shift changes.

The page is designed to be simple, clear, and easy to use in high-pressure care environments.

![alt](https://cdn.discordapp.com/attachments/1114409107835858955/1471318027696869457/image.png?ex=698e7f31&is=698d2db1&hm=caf2679256aee759a53bcc927a139a2be247c2c42047e12719bfc06c4d356493&)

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

### Reasoning
* A checkbox better represents a completed state
* It aligns with task completion patterns on other pages
* It improves visual consistency across the application
* It makes the UI more intuitive

### 2. Collapsible Sidebar
A sidebar was introduced to display active medications.

### Reasoning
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
* Conditional rendering used for visual state changes
* Sidebar implemented as a reusable component

## Features Implemented in Iteration 2
* No new features implemented in ITR2. Page will be updated in ITR3

## Planned Improvements (Iteration 2 & 3)

* Replace hardcoded data with customizable feature
* Add time-based reminders
* Add filtering by time of day
* Add medication history tracking
* Implement backend integration
