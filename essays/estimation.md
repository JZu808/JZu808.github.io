---
layout: essay
type: essay
title: "Estimating and Tracking Effort on UH Manoa Lost & Found"
# All dates must be YYYY-MM-DD format!
date: 2026-12-13
published: true
labels:
  - Time tracking
  - Software Engineering
  - Teamwork
---

<img width="200px" class="rounded float-start pe-4" src="../img/LaF.png">

# Estimating and Tracking Effort on UH Manoa Lost & Found

For the ICS 314 final project, my team of four (Riki Sanehira, Sammie Lin, Ethan Kirkham, and me) built UH Manoa Lost & Found, a Next.js site where students post lost and found items around campus. I was the project manager: I wrote most of our issues, assigned them, and kept the M1, M2, and M3 boards up to date. In M3 I also did a lot of the user interface work, including the campus map picker, the reward system, forgot password, the Report slide-out panel, the item pop-up, and the card and splash-page redesigns.

This essay covers how we estimated and tracked effort, and what I learned from doing it badly at first.

## How I made my estimates

For most of the project, I did not write down estimates. Our boards had no effort fields until the very end of M3, so issues were created, worked on, and closed without a recorded estimate. I am not going to fill those in after the fact, because an estimate written after the work is done is not an estimate.

Starting with issue #108 (splash page first and photo previews), I typed my estimate into the issue when I created it, along with a "Started" comment with the time. My basis was how long similar changes had taken earlier in M3. A small visual change, like making the posters sit straight or removing a pin icon, usually took 10 to 30 minutes once I knew what I wanted. A new feature with its own page and tests, like the campus map or forgot password, took much longer.

[Fill in: my estimate for #108 and #110, and how long they actually took.]

## Did estimating in advance help?

Even with only a couple of real estimates, writing one down changed how I planned the work. For #108 I first wanted to fix three things at once: the splash page, photo previews, and the forgot password bug. Estimating made me notice that forgot password was not a code problem at all. It was two missing settings in Vercel, so I split it out and fixed it in a few minutes instead of folding it into a code change.

It also showed me that my "small" design requests were rarely small. A change I would have guessed at 15 minutes often turned into several rounds of looking at screenshots and adjusting before I was happy with it.

## How I tracked actual effort, and how accurate it was

Because we did not track time with a timer, the only real data I have for most of my M3 issues is GitHub's record of when each issue was opened and closed:

| Issue | Work | Minutes open |
|---|---|---|
| #67 | Pick the location on a campus map | 31 |
| #69 | Approximate map pins for older items | 8 |
| #71 | Map search box and parking picker | 35 |
| #73 | Reward system for lost items | 11 |
| #75 | Forgot password | 29 |
| #82 | Report slide-out panel | 7 |
| #84 | Hover pop-outs on navbar and Browse | 17 |
| #86 | Browse cards as posters | 6 |
| #102 | Welcome splash page and Home page | 8 |
| #104 | Dashboard matches the rest of the site | 9 |

These numbers are a lower bound, not my real effort. In most cases I opened the issue only after the design was settled, right before applying the change, testing it, and opening the pull request. The design back-and-forth that came before it is not counted. For example, the Report panel shows 7 minutes, but deciding how it should slide out, what the close button looked like, and where the floating Report button should sit took much longer than that.

From #108 on, I used "Started" and "Finished" comments on each issue, which is more accurate but still only covers the last few issues.

## Was tracking useful?

Yes, mostly because of what it exposed. Looking at the open-to-close times next to how long the work actually felt, it was clear that the coding and testing part was fast, and the time went into design decisions and reviewing results. That changed how I worked near the end. Instead of opening a new issue for every small visual tweak, I tried to settle the design first and then ship it as one change.

Tracking also showed me a project management problem I would not have noticed otherwise. While setting up the effort fields, I found that for most of M3 I had been adding new issues to an old, closed duplicate M2 board instead of the real M3 board. I moved them over, but it meant our board had been wrong for days without anyone noticing.

## Pair programming on my computer

Several M3 issues were pair or group programmed with my teammates on my computer. Because we used my laptop and my GitHub account, the commits and pull requests for that work show only JZu808, even though more than one of us worked on it. In our effort spreadsheet, those issues list both names under Implementors, and the Team tab has a note explaining why.

The issues we worked on together were #50 and #53/#54 with Ethan, #73, #86, and #111 with Sammie, and #75 and #102 with Riki. Working this way was faster for design-heavy changes, because we could look at the page together and decide on the spot. The downside is that it hides who contributed from the commit history, which is something I would handle differently next time.

## AI use

I used Claude to guide me through M3 design choices 
- "when clicking a post, instead of going to a separate page, i want it to be a modal"
- "get rid of that pin looking circle at the top of each post. make this look like cards"
- "lets change some fonts. are we able to keep the fonts here consistently serif?"
- "fix the forgot password thing. it says this: Password reset emails aren't set up yet."

I did not ask claude to do the work, rather show me what to change in order for the website to better reflect me and my teammate's design choices.

I also used claude to help organize this essay from my notes and our project history.

## What I would change next time

1. Add the effort fields to every board on day one, and record an estimate and an estimator the moment each issue is created.
2. Use a real timer instead of reconstructing time from GitHub, and count design discussion as non-coding effort.
3. Log AI time separately: prompting, waiting, and checking results.
4. When pair programming, add the other person to the commit with a `Co-authored-by` line, so the history shows everyone who worked on it.
5. Check that new issues land on the right board, so the board always matches what the team is actually doing.

The biggest lesson for me is that the hard part of this project was never typing code. It was deciding what we wanted, and that is exactly the part none of our tracking caught.
