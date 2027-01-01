# Building a bill page

URC calls each bill page a **one-sheet**. Staff write one and choose its districts by filling in a form in the Firebase console. It takes no code and no app update.

This page is adapted from the guide I wrote for them.

## Staff fill in a form, and the app builds the page

This is a real entry, and the page it creates. Matching numbers are the same thing.

**What staff fill in**

<img src="../../images/database-entry.png" width="640" alt="Database entry for a bill with numbered fields">

**What people see**

<img src="../../images/bill-page-numbered.png" width="640" alt="Two views of the bill page with matching numbers">

| # | Field | What it does |
| --- | --- | --- |
| 1 | `title` and `action` | Together they become the headline, such as **Vote "NO" on 2nd Sub HB 501**: green for yes, red for no |
| 2 | `what-it-is` | The first short paragraph |
| 3 | `what-it-does` | The second paragraph, in bold |
| 4 | `image` | The picture, also used on the bill's card |
| 5 | `description` | The summary, also used on the bill's card |
| 6 | `key-points` | The bullet points |
| 7 | `house` and `senate` | Who the Call and Email buttons reach |
| 8 | `assign-to-house`, `assign-to-senate`, `assign-all` | Who gets the bill as a priority |
| | `subtitle` | The orange banner under the headline |
| | `markdown` | A longer explanation at the end, with bold, red, and green text |
| | `active` | Hides or shows the bill |

## Choosing districts

| To reach | Staff set |
| --- | --- |
| One Senate district | `assign-to-senate`: 9 |
| Several House districts | `assign-to-house`: 24, 42 |
| A mix of House and Senate | Both lists. A person needs to match only one |
| Everyone | `assign-all`: true |
| Nobody in particular | None of them. The bill still appears under **Bills in Session** |

Two choices work together here. The **assign** fields pick the people, and **house** and **senate** pick the legislator those people contact.

## Publishing

1. Create the entry with `active` set to `false`, so nobody sees a half-finished page.
2. Fill in the text, and upload the picture.
3. Set `active` to `true`.
4. Add the districts.
5. Send it out. Everyone who matches gets the bill, and those with alerts on are notified.
6. Check it on a test account in one of the districts.

Districts come last on purpose, so nobody is alerted about a page that isn't ready.

## Changing it later

| To | Staff do this | What happens |
| --- | --- | --- |
| Fix the wording | Edit the field | People see it the next time they open the page, with no new alert |
| Add a district | Add it to the list | People there get the bill, and an alert if theirs are on |
| Remove a district | Delete it from the list | The bill leaves their priority list |
| Retire a bill | Set `active` to `false` | It's hidden, and URC keeps a copy |
