UI Design for CLI-based UI.

## <a name="appLaunch"></a>1. Application Launch

1. Start up application: `$ Enter User Name or Type "Quit Now" to terminate the application: _`
   1. If `Quit Now` (case insensitive check)
      1. Terminate the application
   2. Otherwise
      1. Check if the user's file exists
         1. If not, create it.
      2. Load user data
      3. Proceed to ([`2. Task Entry Listing`](#taskEntryListing)).

## <a name="taskEntryListing"></a>2. Task Entry Listing

1. Display currently registered `TaskEntry` items (this is the default view) (using `Spectre.Console - Table`)
   1. Items are color coded based on status and due-date
      1. Due-Date colors:
         1. `White`: default
         2. `Yellow`: due in 15 min
         3. `Red`: overdue
      2. Status colors:
         1. `New` -> `White`
         2. `In-Progress` -> `Yellow/Orange`
         3. `Done` -> `Green`
2. Provide user with action options (using `Spectre.Console - Selection`)
   1. `Add Task` [see 3.1](#addTask)
   2. `View Task Detail` [see 3.2](#viewTaskDetail)
   3. `Update Task` [see 3.3](#updateTask)
   4. `Delete Task` [see 3.4](#deleteTask)
   5. `Purge Completed Tasks` [see 3.5](#purgeCompletedTasks)
   6. `Log out` [see 3.6](#logOut)
   7. `Quit` [see 3.7](#quit)

## 3. User Actions

### <a name="addTask"></a>3.1 Add Task

User: Select > `Add Task`:

   1. `$ Enter a Task Title: _`
   2. `$ Enter a Due Date (mm/dd/yyyy): _`
   3. `$ Enter a Due Time (hh:mm): _`
   4. `$ Enter a Project name (ok to leave blank): _`
   5. `$ Enter Material List (ok to leave blank): _`
   6. Save Data
      1. Status is automatically set to `New`
   7. Return to [`2. Task Entry Listing`](#taskEntryListing)

### <a name="viewTaskDetail"></a>3.2: View Task Detail

User: Select > `View Task Detail`:

   1. Enter an Entry Id: _
   2. Full detail of the Entry is displayed on screen
   3. Select an Action:
      1. Select > `Exit`, returns to ([`2. Task Entry Listing`](#taskEntryListing)).
      2. Select > `Update Task`, goes to [`3.3`](#updateTask)
      3. Select > `Delete`, goes to [`3.4`](#deleteTask)

### <a name="updateTask"></a>3.3: Update Task

User:  Select > `Update Task`:

   1. `$ Enter an Entry Id: _`
   2. <a name="displayFullDetail"></a>Full detail of the Entry is displayed on screen
   3. Select an attribute to update:
      1. Select > `Flag as In-Progress`
         1. Save data
         2. Return to [step 2 - full detail display above](#displayFullDetail)
      2. Select > `Flag as Done`
         1. Save data
         2. Return to [step 2 - full detail display above](#displayFullDetail)
      3. Select > `Update Due Date`
         1. `$ Enter new Due Date (mm/dd/yyyy): _`
         2. `$ Enter new Due TIme (hh:mm): _`
         3. Save data
         4. Return to [step 2 - full detail display above](#displayFullDetail)
      4. Select > `Update Description`
         1. `$ Enter new Description: _`
         2. Save data
         3. Return to [step 2 - full detail display above](#displayFullDetail)
      5. Select > `Update Project`
         1. `$ Enter new Project: _`
         2. Save data
         3. Return to [step 2 - full detail display above](#displayFullDetail)
      6. Select > `Update Material List`
         1. `$ Enter new Material List: _`
         2. Save data
         3. Return to [step 2 - full detail display above](#displayFullDetail)
      7. Select > `Done`
         1. Return to [step 2 - full detail display above](#displayFullDetail)

### <a name="deleteTask"></a>3.4: Delete Task

User: Select > `Delete Task`:

   1. `$ Enter an Entry Id: _`
   2. `$ Are you sure you want to delete Task {Entry Id}: {Title}? [Y or N]:`
      1. If `Y`
         1. Delete the entry
         2. Save data
         3. Return to [`2. Task Entry Listing`](#taskEntryListing)
      2. If `N`
         1. Return to [`2. Task Entry Listing`](#taskEntryListing)

### <a name="purgeCompletedTasks"></a>3.5: Purge Completed Tasks

User: Select > `Purse Completed Tasks`:

   1. `$ Are you sure you want to purge the tasks (x number of items will be removed)? [Y or N]: _`
      1. If `Y`
         1. Remove all items flagged as `Done` from the `User Model`
         2. Save data
         3. Return to [`2. Task Entry Listing`](#taskEntryListing)
      2. If `N`
         1. Return to [`2. Task Entry Listing`](#taskEntryListing)

### <a name="logOut"></a>3.6: Log out

User: Select > `Logout`:

   1. Return to [`1. Application Launch`](#appLaunch)

### <a name="quit"></a>3.7: Quit

User: Select > `Quit`:

   1. Terminates the application.

