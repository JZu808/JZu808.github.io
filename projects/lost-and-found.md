---
layout: project
type: project
image: img/lost-and-found/lost-and-found-browse.png
title: "UH Manoa Lost & Found"
date: 2026-12-14
published: true
labels:
  - Next.js
  - React
  - TypeScript
  - PostgreSQL
  - Prisma
  - Bootstrap
  - Team Project
summary: "A campus lost and found website for UH Manoa, built by a team of four for ICS 314. I was the project manager and led the UI design."
---

<img class="img-fluid" src="../img/lost-and-found/lost-and-found-browse.png">

## Overview

UH Manoa Lost & Found is a website where students and staff can post things they lost or found on campus. Instead of checking a dozen front desks or scrolling through group chats, everything goes in one place that you can search.

We built it as our final project for ICS 314 (Software Engineering) in Fall 2026. The team was Riki Sanehira, Sammie Lin, Ethan Kirkham, and me.

- **Live site:** [lost-and-found-eight-flax.vercel.app](https://lost-and-found-eight-flax.vercel.app)
- **Project home page:** [uhm-laf.github.io](https://uhm-laf.github.io)
- **Source code:** [github.com/uhm-laf/lost-and-found](https://github.com/uhm-laf/lost-and-found)

## What it does

- **Browse:** every active post shows as a card with a photo, where it was lost or found, and when. You can search by keyword and filter by type, category, and location.
- **Item pop-up:** clicking a card opens the full details in a pop-up that grows out of the card, so you never leave the page.
- **Report an item:** a form for posting a lost or found item, with photo previews before you post and a map to mark the spot.
- **Rewards:** people who lost something can offer a reward, which shows as a gold badge on the card.
- **Dashboard:** your own posts and saved items in one place.
- **Accounts:** sign up with a @hawaii.edu email, plus working "forgot password" emails.

<img class="img-fluid" src="../img/lost-and-found/lost-and-found-browse-filter.png">
<p class="text-center"><em>Filtering the browse page to show only lost items.</em></p>

<img class="img-fluid" src="../img/lost-and-found/lost-and-found-browse-popup.png">
<p class="text-center"><em>The item pop-up that opens when you click a card.</em></p>

## My role

I was the **project manager**. I wrote most of the issues, assigned them, and kept our three milestone boards (M1, M2, M3) up to date. Every change went through an issue, its own branch, and a pull request that had to pass GitHub's checks before merging.

I also **led the UI design**, especially in Milestone 3. The look comes from UH Manoa green with black and white, heavy block titles, and bold "poster" cards. Things I built or redesigned:

- The browse page cards and the item pop-up animation
- The splash page and the Home page
- The dashboard redesign to match the rest of the site
- Photo previews on the report form and arrow buttons for posts with more than one photo
- Fixing "forgot password" on the live site (the email settings were never added to Vercel)

Earlier, I deployed the app to Vercel, changed the template branding, and built the database table for items and the report form that saves to it.

## What I learned

- **Working as a team on one codebase.** Issues, branches, and pull requests felt slow at first, but they kept four people from breaking each other's work.
- **Full-stack basics.** I connected a React front end to a Postgres database through Prisma and deployed it with environment variables on Vercel.
- **Design takes many rounds.** The browse page went through several versions: different fonts, tilted cards, a pin on each card, and different colors, before landing on what you see here.
- **Testing before shipping.** Automated Playwright tests and lint checks caught problems before they reached the live site.

## AI use

I used Claude (Anthropic) throughout this project to write and test code, try out design ideas, and help write this page. I made the design decisions, tested every change on my own computer, and reviewed each pull request before merging.
