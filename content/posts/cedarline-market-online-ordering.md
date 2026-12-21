---
title: "Cedarline Market: Online Ordering for a Multi-Location Grocer"
date: 2026-12-21
description: "Online ordering and in-store fulfillment for a multi-location grocer: a site audit, a Shopify-based solution design and a clickable prototype."
tags:
  - projects
  - shopify
  - e-commerce
  - systems design
  - prototyping
---

Online ordering and in-store fulfillment for a multi-location grocer, from a site audit to a clickable prototype.

## The situation

Cedarline Market is a grocery store with several locations. Customers could already place orders through its website, but the site took no payment. Staff followed up on every order by email or phone, then collected payment by e-transfer or invoice before arranging pickup or delivery.

## What I found

I started with an audit of the existing site:

- **No HTTPS**, so browsers showed a "Not Secure" warning.
- **Slow to load on mobile.**
- **Broken links** across the site.
- **Unclear delivery fees**, so customers couldn't see a final price before ordering.
- **A chatbot that promised a human reply** but led only to a contact form.

Taken together, the site didn't look trustworthy enough for a time-sensitive grocery order.

## The goal

A simple, curated online shop with clear final prices, online payment, delivery or pickup time slots, and live order updates. Staff can fulfil orders from the store floor using their phones.

## The solution

A Shopify storefront for customers, plus a custom mobile web app for staff and the owner. Every order moves through three views.

**Customer**

- A mobile-first shop with a curated catalogue.
- A delivery area check by postal code.
- Delivery or pickup time slots.
- A choice of what happens if an item is out of stock: suggest a swap, call, or skip it and refund.
- Text updates with live courier tracking.

**Staff**

- An alert as soon as an order comes in.
- A pick list grouped by store area.
- Out-of-stock swaps that the customer approves by text.
- A final check of every item before packing.
- One-tap courier booking with Uber Direct.

**Owner**

- Price and catalogue management, including bulk price updates.
- A daily summary of sales, basket size, and delivery fees compared with courier costs.

## Key decisions

- **Shopify instead of a fully custom build.** A standard checkout covered the store's needs and cut both cost and time to launch.
- **A mobile web app for staff instead of native apps.** Staff open it in their phone's browser, so there are no app store builds or reviews to wait on.
- **A phased rollout.** Fix the existing site first, launch at one location, then add the rest.

## Prototype

{{< prototype src="/prototypes/cedarline-market-prototype.html" title="Cedarline Market ordering prototype" label="Interactive prototype: concept demo, sample data" >}}
Switch between the Customer, Staff and Owner views at the top, and follow the guided steps to take one order from the basket to the customer's door.
{{< /prototype >}}

## My role

Site audit, requirements gathering with the owner, solution architecture, the proposal and the prototype.
