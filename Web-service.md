# Web Service
To update grades from an external system, a web service is required. This web service must contain the function `mod_externalassignment_update_grade`.

## Request
The external system sends an HTTP POST request to the RESTful web service.

### URL
To call the web service you will need the Moodle security token (see https://docs.moodle.org/403/en/Web_services).
`https://YOURMOODLE.TLD/webservice/rest/server.php/?wstoken=TOKEN&wsfunction='mod_externalassignment_update_grade`.

### Data
The external system sends the data as a JSON object in the body of the POST request.

#### assignment_name: string
The assignment_name is used to search for the external assignment in Moodle. If no assignment is found, a warning will be displayed.

#### user_name: String
The user_name is used to search for the Moodle user. If no user with this username is found, a warning message will be displayed.

#### points: Floating point
The number of points the user has earned for this assignment.

#### max: Floating point
The maximum number of points that can be earned.

#### feedback: String
The feedback from the external assignment in plain text or [Moodle markdown](https://docs.moodle.org/404/en/Markdown). You **must** [URL Encode](https://www.w3schools.com/tags/ref_urlencode.ASP) the feedback.

## Response
Unless an internal server error occurs, the web service will always respond with HTTP status code 200.

Warnings are included in the response as a JSON array.