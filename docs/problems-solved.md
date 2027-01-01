# Problems I worked through

## No single source knew everything about a legislator

Turning an address into two people with photos and phone numbers takes three services. Google knows where the address is. OpenStates knows who represents that point. The Utah Legislature has the photos and some contact details.

**What I did:** the backend asks OpenStates and the Legislature at the same time, matches the results by chamber and district number, and fills each gap from whichever source has the answer. The app only ever sees one finished result.

## The Legislature's file wasn't in the format I expected

It uses an older text encoding, Windows-1252, instead of UTF-8. It also wraps the list of legislators inside another object.

**What I did:** the backend handles both before it tries to match anyone. It loads the file when it starts and keeps the last good copy, so a short outage on that site doesn't break the lookup.

## Assignments go out of date

Assigning a bill to people once sounds simple. Then someone moves, or URC adds a district halfway through the session, and the list is wrong.

**What I did:** the backend compares districts each time instead of trusting an old answer, and saves only the differences. New matches arrive, old ones leave, and nothing else changes.

## Alerts shouldn't repeat

Because that check runs often, a careless version would send the same alert again and again.

**What I did:** only newly added bills count toward an alert. If several arrive together, the person gets one notification with the total.

## People type the data by hand

Bill entries come from a form, not a program, so small differences creep in. Some entries say `what-it-is` and others say `what it is`.

**What I did:** the backend accepts both spellings. When an entry in the list is missing something important, it's skipped and logged, and the rest still load.

## Staff needed formatting without a full editor

Long explanations need emphasis, but a whole formatting language is a lot to ask of someone writing a bill summary.

**What I did:** I wrote a small formatter that understands three things: bold, red, and green.
