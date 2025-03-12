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

- BR.1: Daniel needs a task tracking with a reminder mechanism.

> “If I could track everything and set reminders, I’d feel a lot more in control,” - Daniel

## Use Cases

- UC.1: User will login
  - [FR.1: User must login](https://github.com/eisakarate/cs690.Final.Project/issues/1)
  - [FR.5: Registered entries will be loaded when a user logs in](https://github.com/eisakarate/cs690.Final.Project/issues/5)
  - [NFR.6: User privacy should be maintained.](https://github.com/eisakarate/cs690.Final.Project/issues/27)
- UC.2: Add a to-do item (`entry`)
  - [FR.2: User can add a new Entry](https://github.com/eisakarate/cs690.Final.Project/issues/2)
  - [FR.4: Application will store the registered Entries in a text-file](https://github.com/eisakarate/cs690.Final.Project/issues/4)
  - [FR.6: Each entry will be assigned an Entry Id number](https://github.com/eisakarate/cs690.Final.Project/issues/6)
  - [FR.9: Entry status options are: New (Default), In-Progress, and Done](https://github.com/eisakarate/cs690.Final.Project/issues/9)
  - [FR.17: Entry list will be stored using a users' login name (e.g., [username]_todos.txt)](https://github.com/eisakarate/cs690.Final.Project/issues/17)
  - [FR.18: FR.18: Entry will consist of ID, Title, Status, Due Date and Time, Description, Project, Material](https://github.com/eisakarate/cs690.Final.Project/issues/18)
  - [FR.21: Duplicate Titles are not allowed](https://github.com/eisakarate/cs690.Final.Project/issues/21)
  - [NFR.3: Application should take as many items are the users need](https://github.com/eisakarate/cs690.Final.Project/issues/24)
- UC.3: View the registered `entries`(description, priority, status, due-date/reminder)
  - [FR.3: User will be provided with a view of registered Entries on login](https://github.com/eisakarate/cs690.Final.Project/issues/3)
  - [FR.10: Users will be able to call up a list of registered Entries](https://github.com/eisakarate/cs690.Final.Project/issues/10)
  - [FR.11: In the list view, Entries will be color coded based on Reminder date/time](https://github.com/eisakarate/cs690.Final.Project/issues/11)
  - [FR.12: Entry list view will be sortable](https://github.com/eisakarate/cs690.Final.Project/issues/12)
  - [NFR.2: It should be easy to get to Entries and see the reminders](https://github.com/eisakarate/cs690.Final.Project/issues/23)
  - [NFR.4: It should be easy to tell if an entry is overdue, about to be overdue](https://github.com/eisakarate/cs690.Final.Project/issues/25)
  - [NFR.5: UI should be colorblind friendly](https://github.com/eisakarate/cs690.Final.Project/issues/26)
- UC.4: Update an `entry`'s property (description, priority, status, due-date/reminder)
  - [FR.7: User will be able to call up details of an Entry](https://github.com/eisakarate/cs690.Final.Project/issues/7)
  - [FR.8: User will be able to update an status and reminder for an Entry](https://github.com/eisakarate/cs690.Final.Project/issues/8)
- UC.5: Remove an `Entry`
  - [FR.14: Users will be able to delete an Entry](https://github.com/eisakarate/cs690.Final.Project/issues/14)
  - [FR.19: Delete action will confirm the action prior to removal action](https://github.com/eisakarate/cs690.Final.Project/issues/19)
- UC.6: Purge all `Done` `entries`
  - [FR.13: Users will be able to purge all Entries that are "Done"](https://github.com/eisakarate/cs690.Final.Project/issues/13)
  - [FR.20: Purge action will confirm the action prior to execution](https://github.com/eisakarate/cs690.Final.Project/issues/20)
- UC.7: More than one user can use it
  - [FR.15: More than one user can use this tool](https://github.com/eisakarate/cs690.Final.Project/issues/15)
  - [FR.16: User can see their own Entries only.](https://github.com/eisakarate/cs690.Final.Project/issues/16)
  - [NFR.6: User privacy should be maintained.](https://github.com/eisakarate/cs690.Final.Project/issues/27)

_Note for future development: Capturing data for non-repudiation would be helpful however that is out-of-scope of this project._

## Constraints

1. Use dotnet version 8 
2. Produce a console project as the user interface.

## Prototype
