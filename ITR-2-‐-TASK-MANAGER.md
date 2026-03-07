# Overview

The Task Manager page is made from the Daily Care Task Management big user story. Its functionality is to provide required care that is tracked and completed throughout the day, on time, by the right person. This page provides a list of all daily tasks that are to be completed and helps organize and track tasks in a way so that tasks are not mistakenly repeated.  

The page was designed to be minimal, clean, simple and have a low learning curve for users to operate.
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/14185b99-7f1b-4844-9e66-40a0f01df9f5" />


## User Story Supported

- As a caregiver, I want to see a list of today’s tasks so that I know what needs to be done.
- As a caregiver, I want to mark a task as complete so that other caregivers know it is done.

## Features Implemented in Iteration 2

You can now:
- Edit existing tasks
- Delete existing tasks
- Tasks now record time taken upon completion and who completed it

## Design Decisions

### 1. Overall Page Design

As of iteration 2, the overall design of the page is kept simple as functionality was prioritized during development.

### 2. Task Card

Tasks card that displays all relevant details, it has now received an update UI design, being marked as complete changes it to a soft green and also shows additional information (time it was completed and who completed it).

### Reasoning:
- It is important to show important data to the user in a way that is not too compact.
- Task title and description are kept on the left side while the time (when a task is supposed to be done) and category on the right side.
- To properly indicate that a task has been completed, we decided to have a visual change to the task once marked as complete.

### 3. New Task Form

Task form has received a rework and now has 2 versions, a form to add a new task and a form to edit an existing task. The task form is now hidden until a task is clicked or add a new task button is clicked, which then the form will appear on the left side.

### Reasoning:
- In ITR 1, the page looked weird having a huge form at the top, now only the task list appears and if the user chooses to add a new task or edit then the form will appear.

## Technical Implementation

### Language and FrameWorks used:
- Built using [React.js](http://react.js/) 

### Page:
- TaskManager.tsx is now connected to a database, displaying data fetched from the database.

### Components used:
- TaskCard.tsx, which is used to display task information
- TaskForm.tsx, which is responsible for rendering a form that allows users to create tasks
- TaskEditForm.tsx which is responsible for editing existing tasks
- TaskList.tsx, which is a reusable component that displays a list of items (TaskCards in this case)

## Planned Improvements (Iteration 3)

- Improved UI