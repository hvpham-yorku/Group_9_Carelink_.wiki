## Overview
The Medication Tracker page supports the Medication Tracking & Adherence big user story. Its purpose is to help caregivers track scheduled medications and clearly indicate whether a medication has been taken. This reduces missed doses and improves visibility during shift changes.

In this final iteration, the page was expanded from a basic tracker into a more complete medication management system. The focus was on improving usability, aligning with the Figma design, and refactoring the code to support a cleaner, more scalable structure.

## User Story Supported
As a caregiver, I want to view scheduled medications and manage medications so that I can ensure proper medication adherence and maintain accurate patient records.

## Features Implemented in Iteration 1
* Hardcoded medication schedule for demonstration 
* Checkbox to mark medication as “taken”
* Visual state change when medication is marked as taken (green indicator)
* Collapsible sidebar displaying all active medications
* Responsive layout consistent with the overall site theme

## Features Implemented in Iteration 2
* Integrated medication data with the backend database so medications load dynamically for the selected patient
* Added the ability to add new medications through a medication form modal
* Implemented editing functionality allowing caregivers to update existing medication information
* Displayed detailed medication information, including dosage, frequency, and scheduling details
* Improved the medication list layout to better organize active medications and schedules
* Added component testing to ensure medication components render correctly and respond to user interaction

## Features Implemented in Iteration 3

* Refactored Medication Tracker layout to align with Figma design
* Structured page using reusable components (CustomSection, StatCard, etc.)
* Implemented full medication schedule using MedicationScheduleItem
* Added support for multiple dose times and clearer schedule display
* Improved visual states for medications (Taken, Pending, Overdue)
* Enhanced toggle behaviour for marking medications as taken/un-taken
* Expanded Medication Details panel with additional fields (purpose, instructions, prescribed by, warnings, start date)
* Improved add/edit medication flow using MedicationFormModal
* Added archived medications view accessible from the UI
* Introduced 7-day adherence overview for tracking medication completion
* Cleaned and simplified page logic through refactoring

## Design Decisions

### 1. Replacing the “Taken” Button with a Checkbox
Originally, a button was used to mark medication as taken. During development, this was replaced with a checkbox.

**Reasoning**
* A checkbox better represents a completed state  
* It aligns with task completion patterns across the application  
* Improves usability and interaction clarity  


### 2. Reusable Medication Components
The medication interface was structured using reusable components such as:

* ActiveMedicationCard  
* MedicationDetailsCard  
* MedicationScheduleItem  
* MedicationFormModal  

**Reasoning**
* Improves code organization and readability  
* Enables reuse across different parts of the application  
* Simplifies testing and future feature additions  


### 3. Refactoring for Maintainability
The Medication Tracker page was refactored to reduce complexity and ensure consistent use of shared UI components.

**Reasoning**
* Improves readability and reduces file size and duplication  
* Makes the code easier to maintain and extend  
* Aligns with best practices for scalable React development  


### 4. UI Improvements
The layout and structure were updated, including improved spacing, hierarchy, and simplified sections.

**Reasoning**
* Creates a more polished and professional interface  
* Improves usability in high-pressure care environments  
* Ensures consistency across the application  

## Technical Implementation

* Connected the medication page to backend data using Supabase  
* Used React hooks (useState, useEffect) to manage medication state and data loading  
* Implemented reusable components for all major sections  
* Integrated add/edit/archive functionality through service layer  
* Added component tests using Vitest and React Testing Library  

## Improvements from Iteration 2

* Expanded from basic tracking to a more complete medication management system  
* Improved UI consistency and alignment with design  
* Added adherence tracking and archived medications  
* Refactored codebase for better maintainability and scalability  
* Enhanced user interaction with clearer visual feedback  

## Final Outcome

The Medication Tracker page is now a **functional, interactive, and well-structured interface** that supports medication tracking, management, and adherence. The final implementation demonstrates improved usability, strong alignment with design, and a clean, component-based architecture.