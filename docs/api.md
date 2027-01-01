# The API

The backend has 15 endpoints. This is what each one does, grouped by feature.

**Accounts**

| The app can | Sign-in needed |
| --- | --- |
| Get the person's profile | Yes |
| Create their profile after sign-up | Yes |
| Save their districts and legislators, then update their bills | Yes |
| Save their phone's notification token | Yes |
| Turn bill alerts on or off | Yes |
| Turn event alerts on or off | Yes |
| Delete their information | Yes |

**Bills**

| The app can | Sign-in needed |
| --- | --- |
| Get the person's priority bills, after rechecking their districts | Yes |
| Get every active bill | No |
| Get the full page for one bill | Yes |

**Legislators**

| The app or widget can | Sign-in needed |
| --- | --- |
| Find legislators by address | No |
| Find legislators by district number | No |

**Everything else**

| What it does | Who can use it |
| --- | --- |
| Get the videos in a playlist | Signed-in users |
| Match bills to everyone at once, and send alerts | URC only |
| Check that the server is running | Monitoring |

## How sign-in works

The app signs in with Firebase and gets a token that expires after an hour. It sends a fresh one with its requests. The backend checks the token with Firebase and reads the person's ID from it, so nobody can ask for someone else's account by changing an ID.

## When something goes wrong

| Situation | What happens |
| --- | --- |
| Expired or invalid sign-in | The request is refused |
| Address not found | The app shows a message, and the person can try again |
| One bill has a mistake in it | That bill is skipped and logged, and the rest still load |
| Videos can't be reached | The Learn tab shows that none are available |
| The Legislature's site is down | The last good copy of its data is used |
