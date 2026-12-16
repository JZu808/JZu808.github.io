---
layout: essay
type: essay
title: "Beyond the Browser: What ICS 314 Taught Me About Software Engineering"
# All dates must be YYYY-MM-DD format!
date: 2026-12-15
published: true
labels:
  - Software Engineering
  - Agile Project Management
  - Configuration Management
  - Ethics
---

## More Than Websites

On paper, ICS 314 is a web development class. We wrote TypeScript, built pages with React and Bootstrap, stored data in Postgres, and deployed everything to Vercel. By the end, our team had built a working campus lost and found site.

But I'm an Computer Engineering student, and most of my other projects or interests have nothing to do with websites or apps. I'm working on a NASA RASC-AL rover concept, a voice-controlled wheelchair prototype on an Arduino, an operating systems class where we write C for Pintos, and an ECE496 research project on AI agents that control a power grid. Looking back, the most useful things I got from ICS 314 weren't web skills. They were ways of working that I can take to any of those projects. Three of them stand out: **Agile project management**, **configuration management**, and **ethics in software engineering**.

## Agile Project Management and Issue Driven Project Management

### What it is

**Project management** is how a team decides what to work on, who does it, and how they know when it's done. The old style, often called "waterfall," plans the whole project up front and then follows the plan step by step. That works when nothing changes, but software projects change all the time.

**Agile project management** is the opposite approach. Instead of one big plan, the team works in short cycles. Each cycle produces something that works, the team looks at the result, and then they plan the next cycle based on what they learned.

**Issue Driven Project Management (IDPM)** is the version of Agile we used in ICS 314. Every piece of work is written as an **issue**, a small task on GitHub that one person can finish in a few days. Each issue gets assigned to someone, gets its own branch, and closes when its pull request is merged. The issues are grouped into **milestones**, and each milestone has a project board that shows what is not started, in progress, and done.

### How I used it

For our lost and found project, I was the project manager. I wrote most of the issues and assigned them across three milestones. What surprised me was how much the rules helped. When an issue was too big ("make the site look good"), it sat on the board forever. When it was small and specific ("show photo previews before posting"), it got done in a day. Writing good issues turned out to be a skill. I learned to split work until each piece had a clear finish line.

The board also made problems visible. At any time I could see who was blocked, which issues had sat too long, and what was left before the deadline. That's hard to see when the plan only lives in people's heads or a group chat.

### Beyond web apps

I can see IDPM working on my non-web projects, especially the team ones. For our RASC-AL rover, my part is the sensing and control side of the rover's movement. That breaks down naturally into issues like "pick a sensor that detects loose regolith," "write the trigger logic for expanding the wheels," and "test the trigger on a bench setup." Each has an owner and a clear finish line, and the mechanical team's issues could live on the same board, so we can see where my part depends on theirs.

The same goes for the voice-controlled wheelchair. Even working alone, splitting it into issues like "get the voice module to recognize five commands," "stop the motors when the ultrasonic sensor sees an obstacle," and "wire the kill switch" would keep me from trying to build everything at once and debug it all together. IDPM isn't really about software. It's about making work small, visible, and owned by someone, and that fits any project with more than a few moving parts.

## Configuration Management

### What it is

**Configuration management** means keeping track of every change to a project's files over time: who changed what, when, and why. It also means being able to go back to any earlier version when something breaks. The main tool for this is a **version control system**. In ICS 314 that was **Git**, with our code hosted on **GitHub**.

A few Git ideas matter most:

- A **commit** is a saved snapshot of the project with a message describing the change.
- A **branch** is a separate line of work. You can make changes on a branch without touching the main version everyone else depends on.
- A **pull request** is a request to merge a branch back into the main version. Teammates can review it first.
- **Continuous integration (CI)** runs automatic checks, such as lint and tests, on every pull request before it can be merged.

### How I used it

At the start of the semester, Git felt like extra steps between me and my code. By the final project, it was the thing that kept four people from wrecking each other's work. Our rule was one issue, one branch, one pull request, and no merging until every check passed. When a change broke something, we could see exactly which commit did it and undo just that commit.

I also learned what happens when you skip the process. I once pushed a change straight to the main branch instead of making a branch. Nothing broke that time, but it skipped the review and the checks that every other change went through. After that, I understood why teams lock the main branch.

### Beyond web apps

Configuration management already matters in my other classes. In ECE 468, our Pintos operating system code lives in a Git repository. In an OS project, one wrong line can make the whole system fail to boot, so being able to compare against the last version that worked is a lifesaver.

It mattered in my ECE496 project too. Our team's job was to attack another team's power grid agent, and both teams worked on the same shared server. Instead of editing their copy, I set up my own separate copy and confirmed it reproduced their baseline results before changing anything. That is configuration management even without a pull request: know exactly which version you're running, and never change someone else's working setup by accident.

For hardware projects like the wheelchair, the same idea applies to Arduino code, wiring notes, and even design files. Being able to say "the version from Tuesday worked, and here's what changed since" turns a mystery into a search.

## Ethics in Software Engineering

### What it is

**Ethics in software engineering** is about the responsibility engineers have to the people affected by what they build. The ACM/IEEE Software Engineering Code of Ethics lists eight principles, and the first one is to act in the public interest. Put simply, if your software can hurt someone, that is your problem, not just your user's.

### Why it matters beyond web apps

A lost and found website has fairly low stakes. If it breaks, someone waits a little longer for their wallet. Most of my other projects have much higher stakes, and that's where ethics stops being a class topic and becomes a design requirement.

The clearest example is my ECE496  Project. We studied how an AI agent that manages a power grid can be tricked by text hidden in the data it reads, a kind of attack called **prompt injection**. A website bug is an inconvenience. A grid agent that gets fooled into a bad action could affect power for real people. Our job was to find those weaknesses before someone else did, and report them honestly, including how often the attacks failed.

The wheelchair is another one. A voice-controlled wheelchair that misunderstands a command, or doesn't stop for an obstacle, can injure the person sitting in it. That is why the design has an ultrasonic sensor and a physical kill switch. It is a requirement that a person can always stop the chair, no matter what the software thinks it heard.

ICS 314 also taught me a quieter kind of ethics: honesty about your own work. When we tracked how long our issues took, the course was clear that made-up numbers would be caught and would defeat the purpose. The same rule applies to research data, test results, and saying how much of your work was done with AI. If the numbers aren't real, nothing built on them can be trusted.

## Conclusion

I came into ICS 314 expecting to just learn how to build websites or apps. But the parts I'll keep using are the ones that have nothing to do with the browser. Issue Driven Project Management taught me to break work into small pieces that someone owns. Configuration management taught me to never lose track of what changed. Ethics reminded me that the higher the stakes, the more my choices matter to people I'll never meet. Whether I end up in robotics, hardware, or software, I expect to use all three.

---

*AI use: I used Claude to organize the notes, check grammar, and stylize the format for this essay. I reviewed and edited the final version.