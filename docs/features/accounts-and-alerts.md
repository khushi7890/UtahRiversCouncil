# Accounts and alerts

## Signing up

People register with a name, email, and password. Before the account is ready, they confirm their email from a link. The app waits on the sign-up screen and moves on by itself once they've clicked it.

Passwords need at least eight characters, with upper and lower case, a number, and a symbol. Firebase Authentication handles them, so URC's server and database never see them.

A new user's first login leads straight to the address form, because the app is most useful once it knows their districts.

## Profile and settings

<table>
  <tr>
    <td align="center" width="50%"><img src="../../images/profile.png" width="240" alt="Profile with districts and alert switches"><br><b>My Profile</b></td>
    <td align="center" width="50%"><img src="../../images/menu.png" width="240" alt="Menu with My Profile, My Legislators, Settings and Logout"><br><b>Menu</b></td>
  </tr>
</table>

The profile shows saved districts, when the person joined, and their alert settings. District numbers are blurred here.

## Alerts

When a new priority bill is assigned to someone, their phone gets a notification:

> **New Legislation to Act On**
> You have 1 new piece of priority legislation.

- If several bills are assigned at once, it's one alert with the total.
- People can turn these off in their profile or settings.
- There's also a switch for **Event Alerts**. The choice is saved, and sending them is [still to come](../status.md).

## Deleting an account

People can delete their account from **Settings**, after confirming. This removes both their saved information and their sign-in.
