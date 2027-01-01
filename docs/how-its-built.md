# How it's built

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

## The backend sits in the middle

The app and the widget never read the database or call the data services themselves. Everything goes through one API. That means:

- The private keys for those services stay on the server.
- The rules for matching bills and finding legislators live in one place.
- The app gets one tidy answer, even when the data came from three services.

## The mobile app

Every screen has the same three parts:

| Part | Its job |
| --- | --- |
| **View** | Draws the screen |
| **Controller** | Holds the screen's data and decides what happens |
| **Binding** | Connects the two when the screen opens |

Views update on their own when their controller's data changes, and they never call the backend directly.

Around the screens are a few shared pieces:

- One file that makes every call to the backend and attaches the person's sign-in token
- A notification service
- Shared colors, text styles, and widgets
- A small text formatter that lets staff use bold, red, and green on bill pages

## The backend

The backend has three layers:

| Layer | Its job |
| --- | --- |
| **Routes** | Receive requests, grouped by feature |
| **Helpers** | Hold the shared logic, such as checking sign-ins, matching bills, and fetching videos |
| **Models** | Describe the shape of each piece of data, and check it |

## Following one request

Here's what happens when someone opens the Statehouse tab:

```mermaid
sequenceDiagram
    participant App
    participant API as Backend
    participant Auth as Firebase sign-in
    participant DB as Firestore
    App->>API: Show my bills, with sign-in token
    API->>Auth: Is this token valid?
    Auth-->>API: Yes, and who it belongs to
    API->>DB: Get this person's districts and all bills
    API->>API: Compare districts
    API->>DB: Save any changes
    API-->>App: Their priority bills
```

If a new bill matched, the backend also sends the alert at this point.

## Tools

| Tool | What it does here |
| --- | --- |
| **Flutter and Dart** | The mobile app, from one codebase that can also target iPhone |
| **GetX** | Screen data and moving between screens |
| **Python and FastAPI** | The backend, with interactive API documentation generated from the code |
| **Pydantic** | Checks data coming in and going out |
| **Firestore** | Accounts, bills, and playlist settings |
| **Firebase Authentication** | Sign-up, login, and email confirmation |
| **Firebase Cloud Messaging** | Push notifications |
| **Google Cloud Run and Docker** | Hosting for the backend and the widget |
