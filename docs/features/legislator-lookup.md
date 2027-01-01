# Finding your legislators

Many people don't know who represents them in the state legislature. The app answers that with one address.

<table>
  <tr>
    <td align="center" width="50%"><img src="../../images/address-search.png" width="240" alt="Address form"><br><b>Enter an address</b></td>
    <td align="center" width="50%"><img src="../../images/legislators-senate.png" width="240" alt="State senator with contact details"><br><b>See who represents you</b></td>
  </tr>
</table>

## What happens after "Find my district"

```mermaid
flowchart LR
    A[Address] --> B[Google Geocoding<br/>finds the point on the map]
    B --> C[OpenStates<br/>finds the House and Senate<br/>members for that point]
    C --> D[Utah Legislature data<br/>adds photos and<br/>missing contact details]
    D --> E[Two legislators,<br/>ready to contact]
```

For each legislator, the app shows:

- Name, party, chamber, and district
- Photo
- District and Capitol phone numbers
- Email and office address

Any detail that isn't available is left off the screen.

## Combining the sources

OpenStates and the Utah Legislature each know things the other doesn't. The backend matches them by chamber and district number, then fills each gap:

| Detail | First choice | Backup |
| --- | --- | --- |
| Photo | Utah Legislature | OpenStates |
| Email and phone | OpenStates | Utah Legislature |
| Office address | Utah Legislature | None |

## Coming back later

If the person saves their result, the app stores the two **district numbers** with their account, along with each legislator's name, phone, and email. The street address isn't saved to the account.

On the next visit, the app looks legislators up by district number, so nobody has to retype an address. Those two numbers also decide [which bills they see](bills-and-districts.md).

## Keeping the app and website the same

The app and the [website widget](website-widget.md) use the same lookup in the backend. A fix in one place reaches both.
