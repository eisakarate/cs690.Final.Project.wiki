## `User` and `TaskEntry` Classes

This project will create two classes: `User` and `TaskEntry`:

![Domain Model of `User` and `TaskEntry` Classes](https://github.com/user-attachments/assets/a3bb7f66-48a4-400b-b214-0ac742d8e2ca)

### Class: `User`

The application will have just one instance of the `User` class, per session.  The class will a reference to a list of `TaskEntry`-ies (i.e., `List<TaskEntry>`) in a one-to-many relationship.

### Class: `TaskEntry`

Each user will have one or more `TaskEntry` item associated with them.  It should be noted that `EntryId` is auto-assigned by the application.
