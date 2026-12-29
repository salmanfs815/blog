---
title: "AI Job Application Assistant, Part 2: Finding the Jobs"
date: 2026-12-29
description: "The assistant now watches company job boards, shows new postings that match, and tracks applications. How I connected a Java service to it, and two bugs I hit."
images:
  - /images/ai-job-application-assistant/feed.png
tags:
  - projects
  - web development
  - integration
  - java
  - postgresql
  - python
  - fastapi
  - react
  - openai
  - azure
---

In July I wrote about [the first version of my AI Job Application Assistant](/posts/ai-job-application-assistant/). You gave it a resume and a job description, and it suggested changes and drafted a cover letter. You still had to find the job description yourself, which usually means checking the same careers pages over and over.

The finished version does that part too. You pick the companies to watch and set your criteria, and new postings that match show up in a feed. From there you can score a posting against a saved resume, tailor the resume, draft a cover letter, and track the application through to an offer.

![The job feed, with a banner saying there are 3 new postings since the last visit, filters, and a list of matched postings. One is marked "No longer listed".](/images/ai-job-application-assistant/feed.png)

*The feed, with demo data. The company and postings are fictional.*

This post covers how a posting gets from a company's job board into that feed, where I used the LLM and where I didn't, and two bugs I ran into along the way.

## Two services instead of one

Many companies run their careers pages on Greenhouse, Lever or Ashby, and all three have public APIs for job listings. Checking those on a schedule is a different kind of work from serving a web app, so I put it in a separate service: the [job posting watcher](https://github.com/salmanfs815/job-posting-watcher), written in Java with Spring Boot.

```text
Greenhouse, Lever, Ashby
        |
        v
Job posting watcher (Java, every 3 hours)
        |
        +--> PostgreSQL: known postings, changes to send
        |
        v
Assistant API (FastAPI)
        |
        +--> Cosmos DB: postings, matches, applications
        |
        v
React web app
```

The watcher isn't an always-on server. It starts every three hours, checks each board, sends what changed and exits. Nothing needs to call it, so there's no reason to pay for it to sit idle.

The two services don't share a database. The watcher asks the assistant which boards people are watching, then sends new, updated and closed postings to its API. Both repositories keep a copy of the same OpenAPI contract and test against it.

This means posting data is stored twice. In return, I can change either service's database without touching the other one.

## Not losing a posting

The watcher has to do two things with a new posting: save it, and tell the assistant about it. If it saved the posting and then crashed, the next run would see a posting it already knew about, and the assistant would never hear of it.

So the watcher saves the posting and a "to send" row in the same database transaction. This is the transactional outbox pattern. A separate step sends the rows that are waiting. If the assistant is down, they stay in the table and a later run tries again, up to eight times before a row is marked as failed.

The watcher can also crash after sending a row but before recording that it was sent, so the same change can arrive twice. Each one has an ID, and the assistant skips the IDs it has already processed.

A message broker was the other option, but it would have been one more thing to host. It also has the same gap: saving to a database and publishing to a broker are still two separate steps.

## Knowing when a job is closed

None of the three APIs tells you that a posting was closed. It just stops being listed.

The simple rule is to close anything that's missing, but that goes wrong when a response is incomplete. A board that was only partly read would look like it had closed a lot of jobs. So the watcher only closes postings after it has read the whole board. If one posting can't be parsed, it still saves the others but doesn't close anything on that board in that run. If the request itself fails, it leaves the board alone until the next run.

The same problem came back when I added conditional requests. Greenhouse and Ashby can answer `304 Not Modified` when a board hasn't changed, which saves downloading it again. But a 304 has no postings in it. If the code treated it as an empty list, it would close every job on that board.

To prevent that, "not modified" is its own kind of result, and asking it for postings throws an error:

```java
@Override
public List<Posting> postings() {
  if (notModified) {
    throw new IllegalStateException(
        "A 'not modified' result has no listing to read");
  }
  return postings;
}
```

If I ever get this wrong somewhere else in the code, that board fails for the run and no jobs are closed by mistake.

## Where I didn't use the LLM

Matching postings to people doesn't use AI at all. It checks keywords, locations and whether the job is remote, hybrid or on-site. That means no AI cost per posting. It also gives the same answer every time, and makes it easy to see why a posting is in your feed.

Keyword rules can't tell you whether a job is a good fit, and that's what the score is for. It runs only when you ask for it. The result is saved for that version of the posting and that version of your resume, so looking at it again doesn't cost another call.

The Insights page follows the same idea. It lists skills that your matched postings ask for and your resume doesn't mention, using a fixed list of 75 skills. Some of those names are also ordinary words, so "Go" only counts when it's capitalized, and "Go to market" doesn't count. A skill that isn't on the list won't show up, and the page says that it matches by keyword.

![The Insights page, with totals for postings matched, applications and median days to applied, a chart of matches per week, and a chart of how far applications got.](/images/ai-job-application-assistant/insights.png)

*Insights, also with demo data.*

## Keeping a public demo cheap

Anyone can try the original resume and cover letter tool without an account. That also means anyone could run up my OpenAI bill, so there are three limits:

- **Per IP address:** a rate limit on requests.
- **Per person:** 3 generations a day for guests, counted by IP address, and 20 with an account.
- **For everyone together:** about $1 a day of OpenAI usage, estimated from token counts. After that, AI features stop until midnight UTC and the rest of the app keeps working.

Hosting cost shaped other choices too. The API scales down to zero when nobody is using it, the watcher's PostgreSQL database is on a free plan, and Cosmos DB is billed by use, which I expect to come to cents a month.

It even decided how the two services authenticate. The plan was to use OAuth client credentials, but Microsoft charges extra for that in the identity service I'm using. Instead, the watcher signs each request with a shared secret (HMAC), and the assistant rejects any request with a bad signature or a timestamp more than five minutes off.

## Two bugs worth mentioning

**The feed that stayed empty.** I cleared my match criteria and still saw nothing. Postings were only matched when they arrived from the watcher, and the watcher only sends changes. Anything filtered out the first time was never looked at again. Now, saving your criteria checks all the stored postings again right away.

**Signed in, then signed out.** Sometimes the app would say the session had expired right after signing in. I fixed several real problems in the frontend before finding one in the API. To check a token, the API needs Microsoft's public signing keys, which it downloads and caches. The API shuts down when it's idle, so it often starts up with no keys. The app sends several requests at once after sign-in. The first one started the download, and the others were checked before it finished, so valid tokens were rejected. Now they wait for the download.

The API also wasn't logging why it rejected a token, so all I could see was a 401. It logs the reason now.

## What it doesn't do

- It only covers companies on Greenhouse, Lever and Ashby.
- New postings can take up to three hours to show up.
- The end-to-end tests use a local sign-in, so I still have to check the real Microsoft sign-in by hand.

You can [try it here](https://agreeable-field-0639e271e.7.azurestaticapps.net/) without an account, though the feed needs one. The code for [the assistant](https://github.com/salmanfs815/ai-job-app-assist) and [the watcher](https://github.com/salmanfs815/job-posting-watcher) is on GitHub, along with notes on why I made each of the bigger decisions.
