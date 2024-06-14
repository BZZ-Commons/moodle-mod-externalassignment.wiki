# Settings
This page explains the settings for the External Assignment activity.

## General
## Assignment name
This is the name of the assignment in Moodle, e.g. "Python exercise 01".

### External Assignment
The name of the assignment in the external system, e.g. "python-ex-01".
The web service will use this name to search for the activity in Moodle.

### Assignment link
The link for your students to the assignment in the external system.

### Always show link
If this option is set, the link will always be displayed on the course page and on the page for this activity.
If this option is **not** set the link will only be displayed when the Allow Submissions From time is reached.

### Description
The description of this assignment.

### Always show description
If this option is set the description will always be displayed on the course page and on the page for this assignment.
If this option is **not** set, the description will only be displayed when the Allow Submissions From time is reached.

## Availability
### Allow submission from
Controls the display of the link and description if "Always show link" or "Always show description" is disabled.

### Due date
If the external system calls the web service to update a grade after this date, it will be marked as **delayed**.
This feature is still in development.

### Deadline
If the external system calls the web service to update a grade after this date, it will be ignored and the grade/feedback will remain unchanged.
This feature is still in development.

## Grade
The _total grade_ for a student is the sum of the external grade and the manual grade.

### External Grade Max.
The maximum number of points for the grade from the external system. If the external system sends a different maximum grade to the web service, the grade will be scaled to this setting.

#### Example
- The "external grade max" setting in the Moodle activity is set to 100.
- The external system calls the web service to update a student's grade with
  - grade: 15
  - max: 20

The student's grade in Moodle will be `15/20*100=75`. This avoids conflicts between grading in the external system and grading in Moodle.

### Manual grade max.
The maximum number of points that can be assigned manually.

### Percentage to pass
A student must achieve this percentage of the total grade to pass the assignment. Only useful if auto-complete is selected.
