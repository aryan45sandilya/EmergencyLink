# Walk through an application with demo accounts

For the code path behind this check, see the [walkthrough](request-applications.md).

1. Use a disposable local database. Follow the README setup and open the app as the demo organization.
2. Create a sample emergency request and note its title and location. Use an invented location and avoid entering contact details from a real incident.
3. In a separate browser session, open the request as a volunteer and express interest. Go back to the organization session and inspect the resulting application.
4. Respond to the application and reopen the request and volunteer views. Record which statuses changed.

## Expected result

The organization request, volunteer application and organization response should refer to the same sample request through the different role views.

## References

- [Demo database setup](../scripts/init_db.py)
- [Application endpoints](../routes/emergency.py)
