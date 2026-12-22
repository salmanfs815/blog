---
title: RPM Packaging for JMC
date: 2018-12-20
description: "Packaging JDK Mission Control as an RPM so it could ship in Fedora's official repository."
tags:
  - work
  - projects
  - open-source
  - redhat
  - java
  - jmc
---
When JDK Mission Control (JMC) was open-sourced, one of the main tasks for our team at Red Hat was to make it widely available to our developer community.
This meant packaging the application for Fedora.

Fedora is a distribution of Linux sponsored by Red Hat.
It is the bleeding edge of free software and the upstream source of Red Hat's flagship Enterprise Linux distribution, RHEL.

I was tasked with packaging an RPM for JMC.
This allowed me to take a deep dive into Maven, Eclipse RCP and RPM build tools.

Here's my [tutorial for how to package JMC as an RPM](/images/rpm-packaging.pdf).

The packaging work is preserved in two read-only repositories on Pagure: [jmc-rpm](https://pagure.io/jmc-rpm/), the RPM packaging I maintained, and [jmc-flatpak](https://pagure.io/jmc-flatpak/), a Flatpak build of JMC that I also worked on.
