# Overview

The Task page is apart of the Daily Care Task Management Big User story. The main functionality of this page is to provide a centralized area to view, edit and remove daily tasks in a team.

The goal for iteration 3 was to improve the UI, which was achieved. 

## User Story Supported

- As a caregiver, I want to see a list of today’s tasks so that I know what needs to be done.
- As a caregiver, I want to mark a task as complete so that other caregivers know it is done.

## Improvements in Iteration 3

- Complete Task Card UI rework
- Status Cards detailing extra information based on the tasks

## Design Decisions

1. Stats Cards

4 Status cards can be found at the beginning of the task page. 

Reason: Those are there to provide useful information about the team's tasks.

2. Task Card UI

The task card UI has been reworked to provide a more cleaner modern look

Reason: This was reworked to provide UI consistency throughout the website as the old version of the task card looked out of place.

Cut Design features:

* Adding multiple tags to 1 task
* Adding a search bar for tasks
* Adding a filter option for tasks

## Technical Implementation

### Language and FrameWorks used:
* React + Typescript
   * Bootstrap (layout + styling)
* Lucide React (icons)

### Components used:
* TaskCard.tsx, which is used to display task information
* TaskForm.tsx, which is responsible for rendering a form that allows users to create tasks
* TaskEditForm.tsx which is responsible for editing existing tasks
* TaskList.tsx, which is a reusable component that displays a list of items (TaskCards in this case)