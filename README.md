# Utah Rivers Council App

**A mobile app that helps Utahns act on the water bills that matter in their district.**

Mobile app, backend, and website widget for [Utah Rivers Council](https://utahrivers.org), a nonprofit that works to protect Utah's rivers · February 2026 – present

<table>
  <tr>
    <td align="center" width="33%"><img src="images/statehouse.png" width="240" alt="Statehouse tab with priority legislation cards"><br><b>Bills for your district</b></td>
    <td align="center" width="33%"><img src="images/bill-top.png" width="240" alt="Bill page reading Vote NO on 2nd Sub HB 501, with Call and Email buttons"><br><b>What it means, who to call</b></td>
    <td align="center" width="33%"><img src="images/learn.png" width="240" alt="Learn tab with Liquid Courage videos"><br><b>Short videos</b></td>
  </tr>
</table>

> This is a case study of the project and my work on it. The source code is private. If you'd like to see the code or ask about repo access, email me at [email4khushiushah@gmail.com](mailto:email4khushiushah@gmail.com). Sharing it depends on Utah Rivers Council's approval.

## The problem

Calling your legislator about a bill takes several steps: hear about the bill, understand it, work out which districts you live in, find the right person, and look up their number. Each one is a chance to give up.

This app shortens that to one address and one tap.

## What it does

| | |
| --- | --- |
| **Find** | Enter an address once to find your state representative and senator |
| **See** | Priority bills chosen for your district, and every bill URC is tracking |
| **Understand** | A one-page summary of each bill, with URC's position and key points |
| **Act** | Call or email the right legislator from the bill's page |
| **Learn** | URC's Liquid Courage video series |
| **Hear about it** | A push notification when a new priority bill is assigned to you |

URC staff add bills and choose which districts see them without changing any code. A small lookup widget offers the same legislator search on the web.

## My role

I'm the app's only developer. I work directly with URC on what it should do, and I built:

- **The mobile app:** sign-up, legislator lookup, bills, videos, alerts, and account settings, in Flutter
- **The backend:** an API in Python and FastAPI that checks sign-ins, matches bills to people, and combines data from four outside services
- **District targeting:** the matching that decides who gets each bill and alerts them
- **The website widget:** a standalone legislator lookup
- **The cloud setup:** Google Cloud Run, Firestore, Firebase sign-in, and push notifications
- **The handoff:** setup, content, and deployment guides, so URC isn't dependent on me

Some early code was adapted from AirWise, my team's senior capstone at the University of Utah.

## How it fits together

```mermaid
flowchart LR
    A[Mobile app<br/>Flutter] --> C[Backend API<br/>FastAPI]
    B[Website widget<br/>HTML] --> C
    A --> G[Firebase sign-in]
    C --> D[(Firestore)]
    C --> E[Push notifications]
    C --> F[Google Geocoding]
    C --> H[OpenStates]
    C --> I[Utah Legislature data]
    C --> J[YouTube]
```

| Area | Tools |
| --- | --- |
| Mobile | Flutter, Dart, GetX |
| Backend | Python, FastAPI, Pydantic |
| Data and accounts | Firestore, Firebase Authentication |
| Notifications | Firebase Cloud Messaging |
| Hosting | Google Cloud Run, Docker |

## Explore the project

**Start here**

| Page | What's in it |
| --- | --- |
| [A walk through the app](docs/walkthrough.md) | Every main screen, from signing up to calling a senator |
| [Timeline](docs/timeline.md) | From the first commit to now |

**The features in depth**

| Page | What's in it |
| --- | --- |
| [Finding your legislators](docs/features/legislator-lookup.md) | How an address becomes two people you can call |
| [Bills and districts](docs/features/bills-and-districts.md) | How the app decides who sees what |
| [Building a bill page](docs/features/building-a-bill-page.md) | The guide URC staff use to write, target, and publish a bill |
| [Videos](docs/features/videos.md) | How URC's YouTube series appears in the app |
| [Accounts and alerts](docs/features/accounts-and-alerts.md) | Sign-up, settings, notifications, and deleting an account |
| [The website widget](docs/features/website-widget.md) | The same lookup, without the app |

**Engineering**

| Page | What's in it |
| --- | --- |
| [How it's built](docs/how-its-built.md) | The app, the backend, and how a request travels between them |
| [Data model](docs/data-model.md) | What's in the database, and what isn't |
| [The API](docs/api.md) | Everything the backend can do |
| [Problems I worked through](docs/problems-solved.md) | The harder parts, and how I handled them |
| [Running and handing over](docs/running-and-handoff.md) | Hosting, updates, and the guides I wrote for URC |
| [Status and what's next](docs/status.md) | What works, what's left before launch, and known limits |

## Where it stands

The app works on Android and isn't in the app stores yet. The backend is live. Next up are the remaining launch steps, an iPhone version, and new features as URC decides what it needs.

---

The bill summaries and positions in these screenshots are Utah Rivers Council's. Screenshots are from a test account.
