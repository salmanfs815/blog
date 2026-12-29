---
title: "From Batch to Near Real Time: A Salesforce Account Integration"
date: 2025-11-30
pinned: true  # shown first on the Posts page, marked with a pin
description: "A MuleSoft integration for Salesforce's internal CRM, rebuilt from a scheduled batch job into an event-driven flow on Kafka to meet a 15-minute SLA."
tags:
  - projects
  - work
  - mulesoft
  - salesforce
  - kafka
  - integration
---

From May 2024 to November 2025, I worked with Salesforce through NTT DATA, on a Business Technology team that owns integrations around the Account object in Salesforce's internal CRM.
For about a year of that engagement, I was the primary developer on one integration: keeping business unit company records, and their links to Accounts, correct and up to date.

## My role

- Wrote the API contracts and integration logic, following the team's architecture templates.
- Coordinated with the teams that own the systems upstream and downstream of the integration.
- Led UAT support, release coordination and production deployment when the senior client engineer was unavailable.
- Stayed the engineering point of contact after launch, for production issues and improvements.

## The original design: a scheduled batch

The first version was a Mule app that ran on a schedule. Each run:

1. Read the time of the last successful run from the Watermark API.
2. Asked the Business Entity API for the activities since then, and for the related accounts.
3. Transformed the data, upserted company records in Salesforce and updated the Account associations.
4. Sent any failed records to the Error Hospital API and emailed a summary of the run.
5. Saved the new watermark.

![Architecture of the scheduled batch integration: a scheduler triggers the Company BU integration, which reads and saves its last run time with the Watermark API, gets activities and accounts from the Business Entity API, upserts companies and updates accounts in Salesforce, and reports failures to the Error Hospital API and a summary through an SMTP service.](/images/salesforce-account-integration/batch-architecture.png)

![Sequence diagram of one batch run, in the order of the steps above.](/images/salesforce-account-integration/batch-sequence.png)

## Built to fail safely

Several teams depended on this data, so a failure couldn't lose or duplicate records.

- **State:** the watermark only moved forward after a run finished end to end, so a crash or partial failure meant the next run picked up the same changes.
- **Transient errors:** outgoing calls were retried, and processing was idempotent, so running the same records twice was safe.
- **Failure capture:** each error was recorded with where and why it failed, and marked as retryable or not.
- **Isolation:** one bad record never blocked the rest. Failed records had automated retries and a path for manual fixes.

## A new requirement: 15 minutes

The business then asked for company updates and Account associations to be complete within 15 minutes of an Account changing in Salesforce.

A faster schedule wasn't enough. The Business Entity API didn't guarantee that recent changes would be visible right away, so a run could miss a change that had already happened. We needed a reliable signal that a change had occurred.

## The change: event-driven

I moved the integration from scheduled batches to a near-real-time, event-driven flow:

- Account changes in Salesforce are captured as change events and published to Kafka.
- The integration consumes those events, so it reacts to each change instead of polling for it.
- Kafka buffers the events, which decouples the integration from bursts of changes and short outages.

That removed the scheduler, the Watermark API and the polling for activities. The account lookup, transformation, Salesforce updates, Error Hospital reporting and summary emails stayed as they were.

![What changed: Kafka replaces the scheduler, and the Watermark API and the activities call to the Business Entity API are removed.](/images/salesforce-account-integration/batch-to-nrt-changes.png)

![Architecture of the near-real-time integration: Kafka feeds the Company BU integration, which gets accounts from the Business Entity API, updates Salesforce, and reports to the Error Hospital API and the SMTP service.](/images/salesforce-account-integration/nrt-architecture.png)

## Results

- The event-driven flow met the 15-minute SLA consistently.
- There were no critical (P0) or major (P1) incidents after launch.
- The change-capture and Kafka pipeline stayed stable under the expected load.

Retries and timeouts for downstream APIs, and logging and traceability across services, took some iteration after launch.

## What I'd do differently

- Clean up redundant logging and add structured end-to-end tracing earlier.
- Build replay tooling for Kafka messages from the start, so reprocessing a batch of events is a routine task.
