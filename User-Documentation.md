## Running the application

Please follow the instructions provided in the (Deployment Documentation)[https://github.com/eisakarate/cs690.Final.Project/wiki/Deployment-Document].

## Using the application

### Log into the application

After starting up the application, you will be prompted to login.  You can enter a login.

1. If it's your first time logging in, the application will create an account file for you.
2. If you've logged in before, the application will load the account data from the file stored locally.

![Login Page](https://github.com/user-attachments/assets/ab24792e-089f-43d0-87e4-72018a7df4a3)

### Main page: Task Entry Listing

Your registered tasks will be displayed here (if you have them).

_Task Entry Listing_

![Task Listing](https://github.com/user-attachments/assets/fe02e78f-e392-474f-8428-c36bcf841e85)


From here, you can choose to perform your activities:

- Add Task
- Delete Task
- Purge Completed Tasks (Not implemented until Sprint 1)
- Sort Task View
- Update Task
- View Task Detail
- Log out
- Quit

_Options!_

![Activity Options](https://github.com/user-attachments/assets/2a355da7-2883-4c09-9c0c-5d64e652cc35)

### Adding a Task

You've selected to "Add Task".  The application is setup to be wizard like and will prompt you through each key data elements one by one. 

You will need to provide:

- A title (must be unique)
- a Due Date (day) in `mm/dd/yyyy` format
- a Due Date (time) in `hh:mm` format
- Select a Priority (`High`/`Med`/`Low`)
- a description (optional)
- a Project name (optional)
- a Material list

Once you've provided the above information, application will register a it.  Task Entry Id is automatically assigned, and the Status will default to `New`.  

### View Task Detail

You can view all the fields of the task through this option.  

1. Select a Entry Id of the task you are interested in.
2. Application will display the details to you.
3. You can choose additional actions from here:
    1. Update Task
    2. Delete task
    3. Go back to the Main page.

_Task Detail View_

![Task Detail View](https://github.com/user-attachments/assets/beeb1462-5a9f-4bb4-ab72-60da52f38f4e)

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

### Deleting a Task

You can delete a task through this feature.  

1. Select a Entry Id of the task you would like to delete.
2. Application will confirm
    1. If you choose "Y", then the task will be deleted.  **You can't undo this action!**
    2. If you choose "N", then the task will not be removed.
3. You return to the Main Page automatically.

### Purging Completed Tasks (Not implemented yet.  Will be done in Sprint 2)

You can purge (delete) all tasks with status of "Done".

1. Application will confirm your purge action.
    1. If you choose "Y", then "Done" tasks will be deleted.  **You can't undo this action!**
    2. If you choose "N", then the tasks will not be removed.
2. You return to the Main Page automatically.

### Logging out

You chose to log out!  Application will return to the login page.

Your data will be automatically saved, then purged from the application memory.

### Quit

You chose to quit the application.

We'll miss you!


