# CS.690 Final Project - A Day in the Life of Daniel

## Introduction

Welcome to a BSU CS 690 Final Project: A Day in Life of Daniel.  Here you will find: assigned scenario, business requirement, and use cases. Functional requirements and non-functional can be found in the `Issues`.

The use case and functional requirements will be limited to development tasks that are feasible within a reasonable timeframe of this project.  UI will be kept at a minimum, yet fun, and features to be implemented will be focused on highest priority tasks.  This ensures that Version 2.0 goal of "All of the Functional Requirements" are implemented to be achievable.

## Assigned Scenario: A Day in the Life of Daniel

- Morning
   - Daniel notices a dripping faucet in the kitchen as he prepares his morning coffee. “Didn’t I just fix this a few months ago?” he wonders, trying to remember when he last did any plumbing repairs. He jots it down in his phone’s notes app but feels like he’s forgetting other pending tasks.
- Late Morning
   - While working from home, Daniel gets a call from his neighbor, reminding him about the annual gutter cleaning. “Thanks for the reminder,” Daniel says, realizing he hasn’t even thought about it since last year’s rainy season.
- Lunch
   - During lunch, Daniel browses online for advice on improving home efficiency. He finds an article suggesting seasonal maintenance tasks like checking the HVAC system. “I should add that to my to-do list,” he mutters, but his list is already cluttered with unrelated tasks.
- Afternoon
   - After a quick trip to the hardware store, Daniel realizes he’s bought supplies for several home repairs but hasn’t prioritized what needs to be done first. “It’s like I’m buying things for problems I haven’t even decided to fix yet,” he says, frustrated by his lack of organization.
- Evening
   - Daniel reflects on his day, staring at a calendar filled with random scribbles about repairs and chores. “If I could track everything and set reminders, I’d feel a lot more in control,” he thinks, vowing to get more organized.

## Business Requirement

- BSR.1: Daniel needs a task tracking with a reminder mechanism.

> “If I could track everything and set reminders, I’d feel a lot more in control,” - Daniel

## Use Cases

- UC.1: Add a to-do item (`entry`)
- UC.2: Add a reminder to an `entry`
- UC.3: View the registered `entries`(description, priority, status, due-date/reminder)
  - Sort options: by priority, due-date, date-registered, alphabetically
- UC.4: Update an `entry`'s property (description, priority, status, due-date/reminder)
- UC.5: Remove an `entry`
- UC.6: Purge all `completed` `entries`
- UC.7: Get reminder list

Capturing data for non-repudiation would be helpful however that is out-of-scope of this project.

## Functional Requirements Draft

- FR1: User shall login
- FR2: User will provide their login
- FR3: User will be add a new Entry
- FR4: User will be list registered Entries
- FR5: Application will store the registered entries in a text-file
- FR6: Application will load the registered entries on user login
- FR7: Each entry will be assigned an Entry Id number
- FR8: User will be able to call up details of an Entry by an Entry Id
- FR9: User will be able to update an status on an Entry
- FR10: Available Status are: New, In Progress, Done
- FR11: Users will be able to filter registered entry by Status
- FR12: Users will be able to purge all Entries that are "Done"
- FR13: Users will be able to delete an Entry (regardless of status)
- FR14: Users will be able to set a reminder date/time
- FR15: Users will be able to view Entries that are due within an hour
- FR16: More than one user can use this tool
- FR17: Stored task list will be paired to a user by their login name (e.g., [username]_todos.txt)
- FR18: A "here is a reminder" will be displayed to the user on login.
- FR19: To Do entry will consist of: ID Number, Title, Status, Due Date and Time, and Description
- FR20: Reminder List will display ID Number, Title, Status, and Due Date/Time.
- FR21: Delete action will confirm prior to removal action
- FR22; Purge action will confirm prior to execution
- FR23: New Entry requires Title and Due Date
- FR24: Entry ID is automatically assigned
- FR25: Entry ID is incremented from the highest entry
- FR26: Duplicate titles are not allowed

## Nonfunctional Requirements Draft

- NFR1: UI should be fun to use
- NFR2: It should be easy to get to reminders
- NFR3: Application should take in as much entries as needed
- NFR4: It should be easy to get to a To Do Entry
- NFR5: It should be easy to clear out items that are done