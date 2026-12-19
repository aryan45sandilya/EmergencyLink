# Emergency request and application flow

The emergency blueprint handles creating and listing requests, recording interest, and responding to applications. For a code walkthrough, follow the request ID from creation to the interest endpoint, then follow the resulting application ID into the response endpoint.

Keep the request state and the application state separate when debugging. A request describes a need. An application describes one volunteer's response to that need. The organization and volunteer routes provide the role-specific entry points around this workflow.

## Source files

- [Emergency request and application routes](../routes/emergency.py)
- [Organization routes](../routes/organization.py)
- [Volunteer routes](../routes/volunteer.py)
- [SQLite access](../models/database.py)

## Approval and role-specific visibility

New requests are created in `pending` status with approval off. The volunteer listing selects approved or active requests. The organization view can include its own requests across statuses. When a newly created request is missing from a volunteer's list, check its approval and status before investigating the location or category filters.

Follow the insert and role-specific list queries in the [emergency blueprint](../routes/emergency.py), then find the organizer and administrator controls in the [organization](../routes/organization.py) and [admin](../routes/admin.py) blueprints.
