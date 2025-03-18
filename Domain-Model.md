## `User` and `TaskEntry` Classes

This project will create two classes: `User` and `TaskEntry`:

_Figure: Domain Model for `User` and `TaskEntry` classes_

![Domain Model of `User` and `TaskEntry` Classes](https://github.com/user-attachments/assets/f5a69da8-4980-4b3c-9e3e-774fd752e948)

### Class: `User`

The application will have just one instance of the `User` class, per session.  The class will a reference to a list of `TaskEntry`-ies (i.e., `List<TaskEntry>`) in a one-to-many relationship.

### Class: `TaskEntry`

Each user will have one or more `TaskEntry` item associated with them.  It should be noted that `EntryId` is auto-assigned by the application.

> IMPORTANT: `Title` will be set as read-only, can only be set during instantiation.  This is because of [FR.21: Duplicate Titles are not allowed ](https://github.com/eisakarate/cs690.Final.Project/issues/21)
>
> Users could update the underlying text-file manually.  This will result in the application being unable to load their data.

The following properties are autocalculated:

- `bool IsCompleted`: based on if `status` is `Completed`.
   - Purpose of this property: This is more modular than re-writing the full `if` statement.  Code will be easier to read too.
- `bool IsOverdue`: based on Today's date/time and `DueDate` property.
   - Purpose of this property: This is more modular than re-writing the full `if` statement.  Code will be easier to read too.
