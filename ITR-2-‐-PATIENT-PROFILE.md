## Overview
The Patient Profile page supports the Patient Information & Care Coordination functionality of the CareLink system. Its purpose is to allow caregivers to quickly view key patient information in one place. This includes basic personal details and important profile information needed during daily care activities.

The page is designed to be clear and organized so caregivers can easily locate patient details without navigating through multiple screens. This helps improve efficiency and ensures caregivers always have access to accurate patient information.

## User Story Supported
As a caregiver, I want to view a patient's profile and personal information to easily access the details needed to provide care.

## Features Implemented in Iteration 2

* Displays selected patient information
* Patient profile information loads dynamically based on the selected patient
* Integration with patient context to update profile when switching patients
* Structured layout displaying patient details clearly
* Patient information banner for quick identification
* Responsive layout consistent with the overall site theme
* Connected patient profile to backend data retrieval

## Design Decisions

### 1. Patient Context Integration
The patient profile page was connected to the patient context system.

### Reasoning
Ensures the correct patient information loads automatically
Allows caregivers to switch patients without reloading the page
Improves usability when managing multiple patients

### 2. Structured Patient Information Layout
Patient information is organized into clear sections.

### Reasoning
Makes information easier to scan quickly
Reduces clutter on the page
Improves readability for caregivers during busy care shifts

### 3. Handling Missing Features
Sections that are not yet implemented display “Not Available”.

### Reasoning
Prevents confusion from unfinished placeholders
Maintains transparency about available system functionality
Ensures the interface remains consistent and professional

## Technical Implementation

Built using React.js functional components
Uses React state and useEffect for loading patient data
Integrated with the patient context (usePatient) to detect selected patients
Data retrieved using the patientService
Reusable UI components used for layout and patient information display

## Planned Improvements (Iteration 3)

* Add editable patient information fields
* Implement insurance information integration
* Add care notes linked to the notes section
* Expand patient details with medical history and care preferences