# Bills and districts

Each legislator represents one district. So the app's most important job is showing each bill to the people whose districts matter for that vote, and letting URC decide who they are.

## Two lists, two purposes

<p align="center"><img src="../../images/statehouse.png" width="280" alt="Statehouse tab with two lists of bills"></p>

| List | Who sees a bill there |
| --- | --- |
| **Priority Legislation** | People in the districts URC chose, or everyone if URC assigns it to all |
| **Bills in Session** | Everyone |

Someone outside the target districts can still read a bill and contact their legislator. It just isn't marked as a priority for them.

## The matching rule

A bill becomes a priority for someone if **any** of these is true:

- It's assigned to everyone.
- Their **House** district is on the bill's House list.
- Their **Senate** district is on the bill's Senate list.

```mermaid
flowchart TD
    A[Person saves their address] --> B[Account stores<br/>House and Senate districts]
    C[URC adds a bill] --> D[Bill lists its districts]
    B --> E{Match, or assigned<br/>to everyone?}
    D --> E
    E -->|Yes| F[Priority Legislation<br/>and a push alert]
    E -->|No| G[Bills in Session only]
```

## Keeping it current

People move, and URC changes its targets. So the backend rechecks instead of matching once:

- when someone opens their bills,
- when someone saves new districts, and
- for everyone at once, when URC is ready to send a bill out.

Each check changes only what's different:

| What it finds | What it does |
| --- | --- |
| A new match | Adds the bill, and sends an alert if the person has them on |
| A bill that no longer matches, or was deleted | Removes it |
| A match that hasn't changed | Leaves it alone, so it doesn't set off another alert |

## The right person to contact

Each bill also says which chamber it's in. That decides who **Call** and **Email** reach:

| Bill is in | Buttons reach |
| --- | --- |
| The House | The person's representative |
| The Senate | The person's senator |
| Both | Either one, with a switch to choose |

To see how URC sets all of this, read [Building a bill page](building-a-bill-page.md).
