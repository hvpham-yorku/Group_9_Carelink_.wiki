## Overview
The Login Page falls under the Oversight, Visibility & Boundaries big user story. It's function is to provide security for each patient's information. This ensures accountability and prevents hackers from gaining access to any patient's personal information.

For iteration 1, the page is designed to be simple, clear and minimal.

## User Story Supported
* Oversight, Visibility & Boundaries
> * As a user I want to be able to keep my account secure by logging in to my account with a username and password

## Features Implemented in Iteration 1
* User can type in their username
* User can type in their password
* User can click on the "Login" button
* Once the "Login" button is clicked, the page navigates to the main dashboard.

## Design Decisions

### 1. Centered Design
> The Login Page is centered so that everything appears in the middle of the page.

### Reasoning
> This is so that everything on the page is clear and easy to read.

### 2. Square border
> There is a square border around the main Login components.

### Reasoning
> This is for the aesthetics of the Login page. This design also follows simplicity and minimalism and makes the important components of the Login Page easy to see.

## Technical Implementation

### Language and FrameWorks used:
* Built using React.js
* Formatting and design uses Bootstrap

### Components Used
* LoginText.tsx, which is the heading at the top of the page directing users to login to the website
* LoginTextBox.tsx, which is the reusable textbox component of the Login Page
* Button.tsx, which is a reusable button component used as the "Login" button which directs users to the main Dashboard of the website
* Login.tsx, which is the main Login page component

## Planned Improvements (Iteration 2 & 3)
* Improved UI
* User accounts
* Show password feature
* Loading bar
* Forgot password link
* Limits on number of sign in attempts