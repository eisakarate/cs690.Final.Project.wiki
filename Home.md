# CS.690 Final Project - A Day in the Life of Daniel

## Introduction

Welcome to a BSU CS 690 Final Project: A Day in Life of Daniel.  Here you will find: assigned scenario, business requirement, and use cases. Functional requirements and non-functional can be found in the `Issues`.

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

> “If I could track everything and set reminders, I’d feel a lot more in control,”
> - Daniel

## Use Cases

- UC.1: Add a to-do item (`entry`)
- UC.2: Add a reminder to an `entry`
- UC.3: View the registered `entries`(description, priority, status, due-date/reminder)
   - Sort options: by priority, due-date, date-registered, alphabetically
- UC.4: Update an `entry`'s property (description, priority, status, due-date/reminder)
- UC.5: Remove an `entry`
- UC.6: Purge all `completed` `entries`