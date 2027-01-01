# Engineering notes

## How it's organized

**The backend sits in the middle.** The app and the widget both talk to one API, which reads the database and calls the outside services. The keys for those services stay on the server, and the lookup logic lives in one place.

**Each app screen has three parts:** a view for what's on screen, a controller for its data, and a binding that connects them. All calls to the backend go through one file, which attaches the person's sign-in token.

**Content lives outside the app.** Bills are in the database and videos are in a YouTube playlist, so URC can update both without a new release.

## Problems I worked through

### No single source knew everything about a legislator

Turning an address into two people with photos and phone numbers takes three services:

1. Google turns the address into a point on the map.
2. OpenStates returns the legislators for that point.
3. The Utah Legislature's data adds photos and missing contact details.

The backend matches the last two by chamber and district number, then fills each gap from whichever source has the answer. It also keeps the last good copy of the Legislature's data, in case that site is down.

### The Legislature's file wasn't in the format I expected

It uses an older text encoding, Windows-1252, rather than UTF-8. It also wraps the list of legislators inside another object. The backend handles both before matching anyone.

### Keeping bills and districts in step

People move, and URC changes its targets during a session. Rather than assigning a bill once, the backend compares both sides each time and applies only the differences.

### Small differences in hand-entered data

Because people type the database entries, field names can vary, such as `what-it-is` and `what it is`. The backend accepts both. One bad entry is skipped and logged, so the rest of the list still loads.

## What I'd improve

- **Automated tests**, starting with the district matching
- **An admin page**, so staff don't need to work in the database directly
- **A separate test database**, so changes can be tried before they go live

## What's next

- Finish the Action Items tab
- Launch on Google Play
- Set up and test on iPhone
- Alerts for URC events
