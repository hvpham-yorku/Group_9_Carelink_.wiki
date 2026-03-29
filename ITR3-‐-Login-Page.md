## Overview
The Login Page falls under the Boundaries big user story. It's function is to provide security for each patient's information. This ensures accountability and prevents hackers from gaining access to any patient's personal information.

For iteration 3, their were new features added to the Login page.

## Big User Story Supported
* Boundaries
> * As a user I want to be able to keep my account secure by logging in to my account with a username and password

## Small User Stories Supported
> * As a user I want to be able to see the password I typed or hide it so that it's not visible.
> * As a user I want an option to sign in, in case I forget my password.
> * As a user I want to see when Caps Lock is on when I am typing the password.
> * As a user I want to see a loading bar when the next page is loading after I click the "Login" button.

## Features Implemented in Iteration 3
* Show password feature
* Forgot password link
* Caps Lock detection
* Once the "Login" button is clicked, their is a loading bar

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
* TypeScript (Language)
* React.js (Framework)
* Bootstrap (Formatting and Design)
* Vitest (Tests)
* Supabase (Database)

### Components Used
* LoginText.tsx, which is the heading at the top of the page directing users to login to the website
* LoginTextBox.tsx, which is the reusable textbox component of the Login Page
* Button.tsx, which is a reusable button component used as the "Login" button which directs users to the main Dashboard of the website
* Login.tsx, which is the main Login page component