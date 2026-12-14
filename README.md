# Learning GitHub Projects

A guide to how I use a **GitHub Project** (the task board) to track my Fall 2026 assignments.

## What the board is

Each assignment is a GitHub **issue** that is added to a Project. The Project shows those issues as a table or board and adds custom fields like class, priority, and due date. Opening the Project gives a quick view of what is due and what is done.

## Fields on the board

| Field | Type | Purpose |
|-------|------|---------|
| Title | Issue title | Name of the assignment |
| Status | Single select | Ready, In progress, Done, Late, Incomplete |
| Priority | Single select | How urgent the assignment is |
| Class | Multi-select | ACCT 200, ECON 210, ISBA 217, ISBA 300, ISBA 410 |
| Due date | Date | The day it is due |
| Time Due | Text | Time due, written like `11:59 PM` |
| Assignees | Issue assignees | Who is working on it |

## Adding an assignment

1. Open the Project and click **+ Add item** at the bottom of the table (or board column).
2. Type `#` and pick the repo to create a new issue, or pick an existing issue.
3. Write the assignment name as the title.
4. Fill in Status, Priority, Class, Due date, and Time Due.
5. Press Enter to save.

## Updating an assignment

- **Change a field:** click the cell in the table view and pick a new value.
- **Board view:** drag the card to another Status column (for example Ready → In progress → Done).
- **Open details:** click the title to see the issue, add notes, checklists, or links.
- **Finished work:** set Status to Done. Do not delete the item so there is a record of it.

## Views

A Project can have several saved views of the same data:

- **Table:** every assignment with all fields, like a spreadsheet.
- **Board:** Kanban-style columns grouped by Status.
- **Roadmap:** a timeline based on Due date.

Use **Filter** to narrow the list (for example `class:"ACCT 200"` or `status:Ready`), **Group by** to split by Class or Status, and **Sort** to order by Due date. Click **+ New view** to save a layout.

## Tips

- Always set a Due date and Time Due so the board sorts correctly.
- Use one issue per assignment; put sub-steps in a checklist inside the issue.
- Use Priority to decide what to do first when several assignments are due the same day.
- Check the board at the start of each week and move overdue items to Late.

## Syncing with Notion

The board is synced with my Notion assignments database by the [assignment-sync](https://github.com/Wespiseb/assignment-sync) repo. Changes made in either place are copied to the other, so the field names and options above need to stay the same. If both sides change the same field, the sync reports a conflict instead of overwriting it.

## Learn more

- [GitHub Docs: About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)
- [GitHub Docs: Quickstart for Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/quickstart-for-projects)

## Author

Ben Wespiser ([@Wespiseb](https://github.com/Wespiseb))
