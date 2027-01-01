# Data model

The database has three collections.

| Collection | One entry per | What it holds |
| --- | --- | --- |
| **Users** | Person | Name, email, districts, assigned bills, alert settings |
| **One-sheets** | Bill | Everything on the bill's page, plus its target districts |
| **Playlists** | Group of videos | Which YouTube playlist to show, and whether it's visible |

```mermaid
erDiagram
    USER ||--o{ ASSIGNMENT : has
    ONE_SHEET ||--o{ ASSIGNMENT : "is assigned through"
    USER {
        string name
        string email
        string house_district
        string senate_district
        boolean alerts_on
    }
    ONE_SHEET {
        string title
        string action
        string description
        list house_targets
        list senate_targets
        boolean assign_all
        boolean active
    }
    ASSIGNMENT {
        string one_sheet_id
        boolean completed
    }
```

Assignments are stored on each person's account, as a list of bill IDs. Each assignment has room to mark a bill as done, which the app doesn't use yet.

## What isn't in the database

- **Passwords.** Firebase Authentication handles them.
- **Street addresses.** Accounts keep only the resulting district numbers.
- **A copy of every legislator.** Lookups are live. Only the person's own two legislators' contact details are saved, so the bill page can use them.
- **Videos.** They stay on YouTube.

## Changing it safely

Firestore doesn't enforce a structure, so the backend does. New fields get a default value, which keeps older entries working. The order matters too: add a field to the code first, then to the data. To remove one, take it out of the code first.
