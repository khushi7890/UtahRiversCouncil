# Status and what's next

*As of January 2027*

## Working now

- Sign-up with email confirmation, login, and account deletion
- Legislator lookup by address, with saved districts
- Priority bills matched to districts, and every bill in session
- Bill pages with Call and Email
- Liquid Courage videos
- Alerts for new priority bills
- The website widget

## Before launch

- Finish or hide the **Action Items** tab, which is a placeholder
- Add password reset
- Connect the last few links on the sign-up and login screens
- Keep people signed in between visits
- Set up the Google Play listing and release signing

## After launch

- **iPhone.** The code supports it, but it needs its own setup and testing
- **Event alerts.** People can already choose them, and sending them is next
- **Marking a bill as done**
- **An admin page,** so staff don't need to work in the database directly

## Known limits

- **No automated tests yet.** I'd start with the district matching, because a mistake there sends a bill to the wrong people.
- **No separate test database.** Changes go straight to the live one, so the staff guide has people build pages hidden first.
- **Saved contact details can go stale.** After an election, people need to look up their legislators again to refresh them.
- **Legislator data has gaps.** Some lookups come back without an email or office address.
