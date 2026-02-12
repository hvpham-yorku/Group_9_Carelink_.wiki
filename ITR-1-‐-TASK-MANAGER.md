# Overview

The Task Manager page is made from the Daily Care Task Management big user story. Its functionality is to provide required care that is tracked and completed throughout the day, on time, by the right person. This page provides a list of all daily tasks that are to be completed and helps organize and track tasks in a way so that tasks are not mistakenly repeated.  

The page was designed to be minimal, clean, simple and have a low learning curve for users to operate.
![Task Manager ITR1](https://github.com/user-attachments/assets/44045cf1-a7a9-4d6c-bc48-8c06b642d951)

## User Story Supported

- As a caregiver, I want to see a list of today’s tasks so that I know what needs to be done.
- As a caregiver, I want to mark a task as complete so that other caregivers know it is done.

## Features Implemented in Iteration 1

- Task form which allows the user to add a new task along with some details
- Task list which displays all tasks made
- Mark a task as complete which has a visual state change, crossing out the task

## Design Decisions

### 1. Overall Page Design

As of iteration 1, the overall design of the page is kept simple as functionality was prioritized during development.

### 2. Task Card

Tasks card that displays all relevant details, crossed out when marked as done.

### Reasoning:
- It is important to show important data to the user in a way that is not too compact.
- Task title and description are kept on the left side while the time (when a task is supposed to be done) and category on the right side.
- To properly indicate that a task has been completed, we decided to have a visual change to the task once marked as complete.

### 3. Big Task Form

Task form that allows the user to add a new task with details.

### Reasoning:
- Since this page is subject to change in the future, the form was made to dynamically resize itself based on the area available to it.
- The user may want to add a task that may not be there to the list, so a form was created to add as many as needed.

## Technical Implementation

### Language and FrameWorks used:
- Built using [React.js](http://react.js/) 

### Page:
- TaskManager.tsx uses react hooks such as: useState and useEffect; to update the list, mark tasks as done and save tasks locally when created.

### Components used:
- TaskCard.tsx, which is used to display task information
- TaskForm.tsx, which is responsible for rendering a form that allows users to create tasks
- TaskList.tsx, which is a reusable component that displays a list of items (TaskCards in this case)

## Planned Improvements (Iteration 2)

- Improved UI
- Add filtering based on task category
- Search bar to find tasks
- Edit a task after it has been created
- Delete tasks
- Record time when task is completed
