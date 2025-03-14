## `User` and `TaskEntry` Classes

This project will create two classes: `User` and `TaskEntry`:

_Figure: Domain Model for `User` and `TaskEntry` classes_

![Domain Model of `User` and `TaskEntry` Classes](https://github.com/user-attachments/assets/49c024cc-d1d8-4990-87e9-b8349f7065f4)

### Class: `User`

The application will have just one instance of the `User` class, per session.  The class will a reference to a list of `TaskEntry`-ies (i.e., `List<TaskEntry>`) in a one-to-many relationship.

### Class: `TaskEntry`

Each user will have one or more `TaskEntry` item associated with them.  It should be noted that `EntryId` is auto-assigned by the application.
