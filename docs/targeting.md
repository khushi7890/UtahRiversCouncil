# Putting bills in front of the right people

Each legislator represents one district. So the app's most important job is showing each bill to the people whose districts matter for that vote, and letting URC decide who they are.

## Staff fill in a form, and the app builds the page

Each bill is one entry in the database. This is a real entry, and the page it creates. Matching numbers are the same thing.

**What staff fill in**

<img src="../images/database-entry.png" width="640" alt="Database entry for a bill with numbered fields">

**What people see**

<img src="../images/bill-page-numbered.png" width="640" alt="Two views of the bill page with matching numbers">

| # | What it controls |
| --- | --- |
| 1 | URC's position, which becomes the headline: green for yes, red for no |
| 2, 3 | The short explanation |
| 4 | The picture |
| 5 | The summary, also used on the bill's card |
| 6 | Key points |
| 7 | Whether people contact their representative, their senator, or either |
| 8 | The districts that get it as a priority |

Changes appear the next time someone loads the page. They don't need an app update.

## Who gets a bill

```mermaid
flowchart TD
    A[Person saves their address] --> B[Account stores<br/>House and Senate districts]
    C[URC adds a bill] --> D[Bill lists its districts]
    B --> E{Match, or assigned<br/>to everyone?}
    D --> E
    E -->|Yes| F[Priority Legislation<br/>and a push alert]
    E -->|No| G[Bills in Session only]
```

Staff can target one district, several, a mix of House and Senate, or the whole state.

The backend rechecks the match whenever someone loads their bills:

- New matches are added, and people with alerts on are notified.
- Bills that no longer match are removed.
- Matches that haven't changed are left alone, so they don't set off another alert.
