UI Design for CLI-based UI.

## 1. Application Launch

1. Start up application: `$ Enter User Name or Type "Quit Now" to terminate the application: _`
   1. If `Quit Now` (case insensitive check)
      1. Terminate the application
   2. Otherwise
      1. Check if the user's file exists
         1. If not, create it.
      2. Load user data
      3. Proceed to `2.`

## 2. Task Entry Listing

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
   1. `Add Task`
   2. `View Task Detail`
   3. `Update Task`
   4. `Delete Task`
   5. `Purge Completed Tasks`
   6. `Log out`
   7. `Quit`

## 3. User Actions

1. Select > `Add Task`
   1. `$ Enter a Task Title: _`
   2. `$ Enter a Due Date (mm/dd/yyyy): _`
   3. `$ Enter a Due Time (hh:mm): _`
   4. `$ Enter a Project name (ok to leave blank): _`
   5. `$ Enter Material List (ok to leave blank): _`
   6. Save Data
      1. Status is automatically set to `New`
   7. Return to `2.`
2. Select > `View Task Detail`
   1. Enter an Entry Id: _
   2. Full detail of the Entry is displayed on screen
   3. Select an Action:
      1. Select > `Exit`, returns to (`2.`).
      2. Select > `Update Task`, goes to (`3.ii`)
      3. Select > `Delete`, goes to (`3.ii`)
3. Select > `Update Task`
   1. `$ Enter an Entry Id: _`
   2. Full detail of the Entry is displayed on screen
   3. Select an attribute to update:
      1. Select > `Update Title`
           1. `$ Enter new title: _`
           2. Save data
           3. Return to (`3.iii.b`)
      2. Select > `Flag as In-Progress`
         1. Save data
         2. Return to (`3.iii.b`)
      3. Select > `Flag as Done`
         1. Save data
         2. Return to (`3.iii.b`)
      4. Select > `Update Due Date`
         1. `$ Enter new title: _`
         2. Save data
         3. Return to (`3.iii.b`)
      5. Select > `Update Description`
         1. `$ Enter new Description: _`
         2. Save data
         3. Return to (`3.iii.b`)
      6. Select > `Update Project`
         1. `$ Enter new Project: _`
         2. Save data
         3. Return to (`3.iii.b`)
      7. Select > `Update Material List`
         1. `$ Enter new Material List: _`
         2. Save data
         3. Return to (`3.iii.b`)
      8. Select > `Delete`
         1. Remove entry
         2. Return to (`3.iii.b`)
      9. Select > `Exit`
         1. Return to `3.ii`
4. Select > `Delete Task`
   1. `$ Enter an Entry Id: _`
   2. `$ Are you sure you want to delete Task {Entry Id}: {Title}? [Y or N]:`
      1. If `Y`
         1. Delete the entry
         2. Save data
         3. Return to `2.`
      2. If `N`
         1. Return to `2.`
5. Select > `Purse Completed Tasks`
   1. `$ Are you sure you want to purge the tasks (x number of items will be removed)? [Y or N]: _`
      1. If `Y`
         1. Remove all items flagged as `Done` from the `User Model`
         2. Save data
         3. Return to `2.`
      2. If `N`
         1. Return to `2.`
6. Select > `Logout`
   1. Return to `1.`
7. Select > `Quit`
   1. Terminates the application.
