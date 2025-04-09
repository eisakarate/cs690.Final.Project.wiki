## Running the application

Please follow the instructions provided in the (Deployment Documentation)[https://github.com/eisakarate/cs690.Final.Project/wiki/Deployment-Document].

## Using the application

### Log into the application

After starting up the application, you will be prompted to login.  You can enter a login.

1. If it's your first time logging in, the application will create an account file for you.
2. If you've logged in before, the application will load the account data from the file stored locally.

![Login Page](https://github.com/user-attachments/assets/cdb245ec-2437-4287-80f4-d2c29ac7d33f)

### Main page: Task Entry Listing

Your registered tasks will be displayed here (if you have them).

_Task Entry Listing_

![Task Listing](https://github.com/user-attachments/assets/f3e737be-5ac4-4cf0-b331-91a4d63c5d05)

From here, you can choose to perform your activities:

- Add Task
- Delete Task
- Purge Completed Tasks (**New in Version 2.0.0**)
- Sort Tasks View (**New in Version 2.0.0**)
- Update Task
- View Task Detail
- Log out
- Quit

_Options!_

![Activity Options](https://github.com/user-attachments/assets/fef1d707-9f2a-4318-958d-bb767a87c8e2)

### Adding a Task

You've selected to "Add Task".  The application is setup to be wizard like and will prompt you through each key data elements one by one. 

You will need to provide:

- A title (must be unique)
- a Due Date (Month)
- a Due Date (Day)
- a Due Date (Year)
- a Due Date (Hour)
- a Due Date (Minutes)
- Select a Priority (`High`/`Med`/`Low`)
- a description (optional)
- a Project name (optional)
- a Material list (optional)

Once you've provided the above information, application will register a it.  Task's `Entry Id` is automatically assigned, and `Status` will default to `New`.  

### Deleting a Task

You can delete a task through this feature.  

1. Select a Entry Id of the task you would like to delete.
2. Application will confirm
    1. If you choose "Y", then the task will be deleted.  **You can't undo this action!**
    2. If you choose "N", then the task will not be removed.
3. You return to the Main Page automatically.

### Purging Completed Tasks (**New in Version 2.0.0**)

You can purge (delete) all tasks with status of "Done".

1. Application will confirm your purge action.
    1. If you choose "Y", then "Done" tasks will be deleted.  **You can't undo this action!**
    2. If you choose "N", then the tasks will not be removed.
2. You return to the Main Page automatically.

### Sort Task View (**New in Version 2.0.0**)

You can now sort the task view on the main page:

- Sort by Due Date (Ascending) - default
- Sort by Due Date (Descending)
- Sort by Title (Ascending)
- Sort by Title (Descending)

![Sort Options](https://github.com/user-attachments/assets/4c118087-ed6d-4c0b-9d6e-8e414804637d)

### Updating a Task

You can update a task through this feature.  

1. Select a Entry Id of the task you are interested in.
2. Application will display the details to you.
3. You can:
    1. Set the status as `In-Progress`
    2. Set the status as `Done`
    3. Update the Due Date
    4. Update the Priority
    5. Update the Description
    6. Update the Project designation
    7. Update the Material List
    8. Return to the Main Page.

Each time you perform any of the above actions, the application will save your changes to disc.

### View Task Detail

You can view all the fields of the task through this option.  

1. Select a Entry Id of the task you are interested in.
2. Application will display the details to you.
3. You can choose additional actions from here:
    1. Update Task
    2. Delete task
    3. Go back to the Main page.

_Task Detail View_

![Task Detail View](https://github.com/user-attachments/assets/6262773e-c739-48a7-a5c7-875c910fa897)

### Logging out

You chose to log out!  Application will return to the login page.

Your data will be automatically saved, then purged from the application memory.

### Quit

You chose to quit the application.

We'll miss you!


