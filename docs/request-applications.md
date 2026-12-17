# Emergency request and application flow

The emergency blueprint handles creating and listing requests, recording interest, and responding to applications. For a code walkthrough, follow the request ID from creation to the interest endpoint, then follow the resulting application ID into the response endpoint.

Keep the request state and the application state separate when debugging. A request describes a need. An application describes one volunteer's response to that need. The organization and volunteer routes provide the role-specific entry points around this workflow.

## Source files

- [Emergency request and application routes](../routes/emergency.py)
- [Organization routes](../routes/organization.py)
- [Volunteer routes](../routes/volunteer.py)
- [SQLite access](../models/database.py)
