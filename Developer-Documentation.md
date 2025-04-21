## Technologies Needed : For Visual Studio Code

This documentation assumes that you are developing using `Visual Studio Code` via cloned repository or through GitHub Codeespace.  Visual Studio Community, Professional, and Enterprise editions are not in scope of this documentation.

- Visual Studio Code
- Add-ins:
  - `Coverage Gutters` for viewing coverage statistics
- Packages:
  - `Spectre.Console`: used in implementation of more robust CLI experience
    - Installation: 
      - `dotnet add package Spectre.Console`
      - `dotnet add package Spectre.Console.Cli`
  - `Coverlet`: used to generate unit test coverage statistics.
    - Installation: `dotnet add package coverlet.collector`

## Clone Path

Clone path via HTTPS is: `https://github.com/eisakarate/cs690.Final.Project.git`

## Unit Tests<a id="unitTests"></a>

The Unit Test project for this solution is `TaskTracker.Test`.  In this project a set of unit tests have been provided to test the following assemblies:

- `TaskTracker.Models`
- `TaskTracker.Processors`

The main CLI application from the main `TaskTracker` is not Unit Tested (as authoring of this documentation, the techniques required for said unit tests are beyond the limitations of the class, i.e., time).

### Unit Test: Organization

Unit Tests are organized as follows:

- `ConsoleOutputProcessorTest.cs`
  - Test extension methods used to express `TaskTracker.Model` classes for CLI display.  Corresponding implementation can be found in `TaskTrackerProcessors/ConsoleOutputProcessor.cs`
- `IOOperationTest.cs`
  - Test Input-Output (IO) operations, primarily file I/O.  Corresponding implementations can be found in `TaskTrackerProcessors/IOOperations.cs`
- `LoginProcessorTest.cs`
  - Tests Login/Logout operations.  Corresponding implementations can be found in `TaskTrackerProcessors/LoinProcessor.cs`
- `TaskEntryProcessorTest.cs`
  - Tests `TaskEntry` oriented unit tests. Corresponding implementations can be found in `TaskTrackerProcessors/TaskEntryProcessor.cs`
- `TaskEntryTest.cs`
  - Tests `TaskEntry` and `UserModel` components.  Corresponding implementations can be found in `TaskTracker.Models` project; with heavy emphasis on `TaskEntry.cs` and `UserModel.cs`.

### Unit Test: Executing the Unit Tests

To run the unit tests, navigate to the root folder for the main solution, then execute one of the following commands:

- To run tests only:
  - `dotnet test`
- To run tests with coverage (note: threshold have been set to `80 %`):
  - `dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=lcov /p:CoverletOutput=./lcov.info /p:threhold=80`

## Maintenance: Automated Tests during Pull-Request

This repository is configured to automatically execute Unit Tests and Coverage Statistics during merge-requests.

## Application Code Structure

The application is organized into four projects:

- [`TaskTracker`](#TaskTracker)
  - The main application.  UI application flow is implemented in this project.
- [`TaskTracker.Models`](#TaskTrackerModels)
  - Contains models (i.e., classes used to hold data) for the `User` (i.e., [`UserModel`](#userModel)) and their `Tasks` (i.e., [`TaskEntries`](#taskEntry)).
- [`TaskTracker.Processors`](#TaskTrackerProcessors)
  - Contains business logics (i.e., internal operations) of the application, including IO operations and Model-based operations.
- [`TaskTracker.Test`](#TaskTrackerTest)
  - Contains all the unit tests.

### Project: TaskTracker<a id="TaskTracker"></a>

Contains the main application and associated UI application flow control code are implemented therein.

- `ConfigurationSettings.cs`
  - Contains settings for UI.  Primarily color settings for the console in `ConfigurationsSettings.ConsoleTextColors`.  This allows for a single source of color control throughout this project.
- `Program.cs`
  - The main use to startup the application.  Contains the initial welcome screen implementation (`showWelcomePage()`) and the login prompt (`promptForLogin()`).
- `mainLandingPage.cs`
  - Contains methods for facilitate operations for the Main page including:
    - Display the render of currently registered Tasks
    - Display of user action options and calling the appropriate actions
- `userActions.TaskOperations.cs`
  - Wires up Task-Entry related operations (actual implementations are provided in `TaskTracker.Processors` project):
    - Purge Tasks
    - Delete Task Item
    - Delete Task
    - View Task Detail
- `userActions.UpdateTaskOperations.cs`
  - Wires up Task Entry property update operations:
    - Implementations provided wires up user responses to Task Entry properties.
    - Add additional code there when new properties are added to the `Task Entry` class.    
- `userActions.cs`
  - Implements major user actions, including Sort, Add, Logout, and Quit:

### Project: TaskTracker.Models<a id="TaskTrackerModels"></a>

Contains the models (data storage classes) along with a few `enum` definitions relevant to the models.

- `TaskEntry.cs`
  - Contains the Task Entry class use to store a task's information, such as Title, Due Date, Status, etc..
- `UserModel.cs`
  - Contains the User's information, including the registered Task Entries.
  - **IMPORTANT** `EntryId` is auto-assigned during registration.  
- Enum:`TaskEntryPriority.cs`
  - Contains enum definition for the Priorities.
- Enum: `TaskEntryStatus.cs`
  - Contains enum definition for the Status.

#### Class: Task Entry<a id="taskEntry"></a>

Task Entry (`TaskEntry`) class is used in the application to house a registered Task.  

Task Entry consists of the following properties, they are implemented using a `property` pattern rather than `'field pattern`.

- `int EntryId`
- `string Title`
- `TaskEntryStatus Status`
- `TaskEntry Priority`
- `DateTime DueDate`
- `string Description`
- `string Project`
- `string Material`

A few additional implementations are provided to aid searching, filtering, and rendering:

- `string TitleForCLI`
  - Provides a render for the `Title` with formatting based on over-due status [See FR.11 for additional detail.](https://github.com/eisakarate/cs690.Final.Project/issues/11)
  - `string StatusForTable`
  - Provides a render for the `Status` with formatting per [FR.11 for additional detail.](https://github.com/eisakarate/cs690.Final.Project/issues/11)
  - `string PriorityForCLI`
    - Provides an English render of the enum for display purposes.
  - `string DueDateAsString`
    - Provides a string version of the `DueDate`.
  - `bool IsCompleted`
    - Returns `true` is `Status` is `Done`, otherwise returns `false`.
  - `bool IsOverdue`
    - Returns `true` is `today` is after`DueDate`, otherwise returns `false`.

#### Class: User Model<a id="userModel"></a>

A main data storage class, functioning as a Session state.  Properties are:

- `string UserName`
  - User's login name
- `List<TaskEntry> TaskEntries`
  - The list of registered `Task Entries` for a current user.

The `UserModel` instance is declared as a `static` field `CurrentUser` in `TaskTracker.Processors.LoginProcessor` class.  The Login Processor defines a new instance of the `UserModel` for each login. 

Note: If a user attempts to login while an instance of `UserModel` exists, the login process will throw an exception.

### Project: TaskTracker.Processors<a id="TaskTrackerProcessors"></a>

This project contains most of the application flow implementations:

- `ConsoleOutputProcessor.cs`
  - Contains `Extension Methods` to facilitate CLI output of `UserModel` and `TaskEntry`.
- `IOOperations.cs`
  - Contains file I/O implementations (class `IOOperationsHelper`).
- `LoginProcessor.cs`
  - Contains login and logout implementations.
- `TaskEntryProcessor.cs`
  - Contains `Extension Methods` that operate against the `UserModel` to facilitate Task-Entry operations such as Add, Delete, and Update.
- `TaskTableSortOptions.cs`
  - Enum definitions of sort options.

The methods contains are numerous and is out of scope of this documentation, high-level details will be provided.

#### Class: ConsoleOutputProcessor

Contains `Extension Methods` used to render the `UserModel` and `TaskEntry` for display purposes.

If additional renders are needed in future development, add needed implementations here.

#### Class: IOOperationsHelper

Performs file I/O of the `UserModel`.  The `UserModel` is stored a JSON using Serialization and loaded into memory using Deserialization.  

Serialization/Deserialization will act against the `UserModel` as a whole, thus no change should be needed when `UserModel` or `TaskEntry` properties are updated.

#### Class: LoginProcessor

This class is used to perform the Login and Logout process, and hold an instance of the `UserModel`.  Only one instance of `UserModel` is currently permitted.

Login process:

1. Checks to see if the user can login (i.e., User Model is NULL, meaning there is no active user)
2. Loads the user's information into memory using the `IOOperationsHelper` class methods.

Logout process:

1. Stores the current user's information using the `IOOperationsHelper` class methods.
2. Destroys the current instance of the UserModel (i.e., set it to `null`).

Future development to login process should be implemented here.

### Project: TaskTracker.Test<a id="TaskTrackerTest"></a>

Contains unit tests.  See [`Unit Tests`](#unitTests) for details.
