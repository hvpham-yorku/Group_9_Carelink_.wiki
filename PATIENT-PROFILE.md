## Overview
The Patient Profile page supports the Patient Information & Care Coordination functionality of the CareLink system. Its purpose has evolved from simply displaying patient data to allowing caregivers to **view and edit key patient information directly within the interface**.

This page acts as a centralized hub for patient details, improving efficiency during daily care tasks by reducing the need to navigate across multiple pages. The final implementation emphasizes clarity, accessibility, and real-time interaction with patient data.

## User Story Supported
As a caregiver, I want to view and edit a patient's profile and personal information so that I can keep their details accurate and up to date for effective care.

## Features Implemented in Iteration 3

* Editable patient profile fields (name, date of birth, contact information)
* Dynamic age calculation based on date of birth
* Expanded patient details including:
  * Mobility
  * Dietary requirements
  * Physician specialty
* Improved Patient Info Banner with live-updating data
* Refactored layout to better match Figma design
* Reorganized sections for clearer hierarchy and readability
* Reusable component-based structure (CustomSection, Button, etc.)
* Improved UI consistency across sections
* Edit / Save / Cancel interaction flow for profile updates
* Continued integration with patient context for real-time updates
* Cleaner and more maintainable code through refactoring

## Design Decisions

### 1. Editable Patient Information
Patient details such as name and date of birth were made editable directly within the profile page.

### Reasoning
Allows caregivers to quickly update patient data without navigating elsewhere  
Improves workflow efficiency during care activities  
Ensures patient information remains accurate and current  


### 2. Dynamic Age Calculation
Age is automatically calculated based on the entered date of birth.

### Reasoning
Prevents inconsistencies between age and date of birth  
Removes the need for manual updates  
Ensures data accuracy over time  


### 3. Refactored Component Structure
The Patient Profile page was significantly refactored by breaking down a large, monolithic file (~900 lines) into smaller, reusable components for each section (e.g., contact info, medical info, additional details).

### Reasoning
Improves code readability by reducing the size and complexity of the main page  
Makes the codebase easier to maintain and debug  
Encourages separation of concerns by isolating logic per section  
Enables reuse of components across other parts of the application  
Aligns with best practices for scalable React application design  
Demonstrates intentional refactoring to improve both code quality and development workflow


### 4. Improved Layout
The layout was updated, which includes spacing, section order, and visual hierarchy.

### Reasoning
Creates a more polished and professional interface  
Improves usability by making key information easier to locate  
Demonstrates iterative design improvement and attention to UI detail  


### 5. Expanded Patient Information
Additional fields such as mobility, dietary requirements, and physician specialty were added.

### Reasoning
Provides a more complete patient profile for caregivers  
Supports better-informed care decisions  
Aligns the application more closely with real-world caregiving needs  


## Technical Implementation

Built using React.js functional components  
Uses `useState` for managing edit mode and form data  
Uses `useEffect` for syncing and loading patient data  
Integrated with patient context (`usePatient`) for selected patient tracking  
Data retrieved and updated through `patientService`  
Component-based architecture using reusable UI components (e.g., `CustomSection`, `Button`)  
Refactored code to improve readability, reduce redundancy, and support future scalability  

## Improvements from Iteration 2

* Transitioned from a **read-only profile** to a **fully interactive and editable interface**
* Replaced placeholder fields ("Not Available") with real, editable data inputs
* Improved UI structure to better match design specifications
* Introduced reusable components to reduce code duplication
* Enhanced user experience with clearer layout and better visual hierarchy
* Improved data consistency with dynamic calculations (e.g., age)

## Final Outcome

The Patient Profile page is now a **fully functional, editable, and well-structured interface** that supports both viewing and updating patient information. The implementation demonstrates strong alignment between design and development, improved usability, and a scalable component-based architecture suitable for future system expansion.