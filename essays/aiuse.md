---
layout: essay
type: essay
title: "AI SLOPPITY SLOP SLOP SLOP"
# All dates must be YYYY-MM-DD format!
date: 2026-12-14
published: true
labels:
  - AI
  - Software Engineering
  - ICS 314
---

<img width="600px" class="rounded float-start pe-4" src="../img/Screenshot_14-12-2026_15285_claude.ai.jpeg">

## I. Introduction

AI is now a normal part of how students learn not just programming, but anything in general. In software engineering it matters even more, because the job is not only writing code. It is also reading code, testing it, explaining it, and working with a team. An AI tool can help with every one of those, and it can also let you skip every one of them.

This semester I used AI in almost every part of ICS 314. My main tool was Claude (made by Anthropic). Most of my final project work used Claude Opus 5.5. I mainly used it to help guide me through the final project.

TLDR; AI made me much faster, and it let me build a final project that looks better than anything I could have made alone. But I learned the most when I used it to ask "why," and the least when I asked it to "just write everything."

## II. Personal Experience with AI

I have used AI in class this semester in the following areas:

### 1. Experience WODs (e.g., E18)

I used Claude on most Experience WODs. For the functional programming WODs (the green jobs data and the UH degrees data), I started by asking basic questions like **"what does acc mean?"** and **"can you use map to concat?"** Claude walked me through `reduce` step by step with a table, and that is the reason I understand `reduce` today. Later in the same WOD I got tired and asked it to "just write everything," and I pasted the result. Those functions I understand much less.

For the Next.js WODs (E48A delete button, E48B instructor field, and the Digits series), I usually had Claude check the assignment page and give me terminal commands that would commit and push the assignment in a very quick manner rather than typing each line manually. 

**Cost and benefit:** I finished WODs fast, but next time I want to finish faster without notes. When the AI does the typing, I can't repeat the WOD faster on my own, and repeating it faster is the whole point of a WOD.

### 2. In-class Practice WODs

For the `isUnique` practice WOD I used Claude in two different ways. The first time, it gave me the answer right away: `return new Set(s).size === s.length`. The second time, it acted like a tutor and only gave me hints. I wrote the code myself and hit real bugs: `return true` inside the loop, the `if/else` backwards, and a missing `seen.add(char)`. The tutor version was slower and more frustrating, but I actually learned how a `Set` makes the lookup faster. That is the version that helped me for the real WODs.

### 3. In-class WODs

[Fill in: say honestly whether you used AI during graded in-class WODs, and if so, how. If AI was not allowed or you chose not to use it, say why and how the earlier practice paid off or didn't.]
I used Claude during the in-class WODs and I chose to help guide me through them by having it write terminal commands such as commands that check whether I'm in the right spot before moving on or help pointing out the bugs.

For the in-class Murphy's Bar and Grill exercise, where we ported a React mockup into the Next.js template, I used Claude to look at my actual `murphys-react` repo and write commands based on the real component names instead of guessing. It also helped me fix a failed `npm install` step and a bad `git clone`. It saved a lot of time, but I was following steps more than designing anything.

### 4. Essays

I used AI on almost all of my essays. I used claude to organize the notes and related work that help with the essay and draft the essay with recommended headers and topics.


**Cost and benefit:** My essays came out cleaner and on time. The cost is that even though the writing is accurate, it doesn't always sound like me.

### 5. Final Project

This is where I used AI the most. I was the project manager and did most of the UI design for our UH Manoa Lost & Found site. My workflow was: describe what I wanted, have Claude create a sample build of it and run our tests in its own copy of the repo, check it on localhost, then apply the patch on an `issue-N` branch and open a pull request.

Some real prompts I used:

- **"Could you change the fonts to be all san serif style?"**
- **"Where do I change the look of the listings on the browse page"**
- **"Can you change the item description page to a modal rather than just going to a separate page?"**

AI built the item pop-up animation, the shared item cards, the splash page, photo previews on the report form, arrow buttons for multi-photo posts, and the Playwright tests that check them. It also figured out why "forgot password" worked locally but not on Vercel: the Gmail environment variables were never added to Vercel.

I rejected a lot too. I threw out a font I did not like, white backgrounds on the icon cards, and posts that I thought was a nice design choice but ended up looking ugly. Claude was good at building things, but the taste and the final call came from me.

Although I used AI to design some parts of the website's styling, I would much rather have a real, human UI designer to design the pages.

**Cost and benefit:** we shipped far more than we could have by hand. The costs were real: it gave me a wrong project board number once, so issues went to an old board; it once almost shipped a test-only version of our layout file in a patch; and I once pushed a change straight to `main` instead of a branch.

### 6. Learning a concept or tutorial

AI was most useful here. Claude explained `reduce` with a step-by-step table and compared it to a plain `for` loop. It explained why `find` returns `string | undefined`, and taught me TypeScript classes from scratch (constructors, union types, the Student and cornhole Round/Game classes). For the Next.js tutorial (E45), it mapped each chapter to my Windows setup.

### 7. Answering a question in class or in Discord

I did not answer questions in Discord using AI. Most of the questions were straightforward and did not need an AI to write a short and simple answer. If I did not know how to answer the question, I just did not answer as I thought I was not obligated to.
### 8. Asking or answering a smart-question

Like answering a question in Discord, I did not use AI to write smart questions. I ask questions by giving a short summary of what the problem is and what I have currently tried and if someone is interested, I can give them more details. I do not like the idea of writing so much information that it becomes overstimulating or boring to want to read. If I ask a question from people, it is genuine and don't need AI to write it.

### 9. Coding example e.g. "give an example of using Underscore .pluck"

I asked for examples a lot. For `isUnique` I asked for versions **without a Set** and got two: one using a plain object to track seen letters (still fast), and a nested loop (slow but uses no extra data structure). I also asked whether `map` could replace `reduce` for joining strings, and got an example of why it can't.

### 10. Explaining code

I often asked Claude to explain code it wrote or code I didn't understand: what `acc` means in `reduce`, whether a `const` arrow function is a variable or a function, and why Bootstrap's `nav-link` class has to go on the `<a>` tag instead of the `<li>` in my Banyans navbar. For the final project, I asked what each patch changed before I applied it.

### 11. Writing code

Most of the code I submitted this semester was drafted by AI and tested by me. For the final project, Claude wrote the code, ran lint and the Playwright tests, and sent me a patch. I ran it on localhost, asked for changes until it looked right, then committed it and waited for every GitHub check to pass before merging. I accepted most of the logic as written and changed most of the visual design.

### 12. Documenting code

I used AI for documentation that people outside the team read: the User Guide on our project home page (uhm-laf.github.io), the Digits project home page, issue descriptions, and pull request descriptions. Claude also wrote a Playwright script that took fresh screenshots of every page for the User Guide. I didn't use AI much for code comments. [Fill in: adjust if you did.]

### 13. Quality assurance (e.g., "What's wrong with this code <code>")

For the wind chill WOD I pasted my broken code and Claude found three bugs: I multiplied instead of raising to a power, my variable names didn't match the parameters, and I forgot `return`. I found something it didn't point out first: the warning chart in the assignment had overlapping ranges. For the final project, Claude wrote Playwright tests for new features (18 of 18 passing for the splash and photo preview patch), and I always ran `npm run lint` and waited for GitHub's checks before merging.

### 14. Other uses in ICS 314 not listed above

- **Portfolio debugging:** essays not showing up because of `published: false`, and broken image paths like `..img/` instead of `../img/`.
- **Git and GitHub help:** branches, PR checks, and fixing commands run in the wrong folder.
- **Project setup:** brainstorming our final project idea and its use cases.
- **Effort tracking:** setting up our team's effort estimation spreadsheet in the course format.
- **Security habits:** Claude gave me a PowerShell command that reads the database password without showing it on screen, and reminded me never to paste the database URL or the Gmail app password into chat.

## III. Impact on Learning and Understanding

AI helped my understanding when I used it as a tutor and hurt it when I used it as a typist. The clearest proof is `reduce`: I asked questions and I still remember it. The functions I had it "just write" I couldn't rewrite today without looking.

My skills changed more than they grew. I got much better at reading diffs, testing on localhost, using branches and pull requests, and describing exactly what I want, which are all real software engineering skills. I got less practice writing syntax from memory. For problem solving, AI was good at the "how" (how to animate a pop-up, why the reset email fails on Vercel), but deciding what to build and what looked right was still on me.

## IV. Practical Applications

Outside ICS 314 I use AI the same way. During my HDOT internship I used it to help build an HTML/JavaScript scoring tool for picking quick-build street safety projects. In EE496 I'm on a team testing how AI agents can be tricked by text hidden in the data they read (prompt injection). That research made me trust AI output less, not more. If an agent can be talked into the wrong action by one hidden sentence, then I should check what it hands me, which is why I tested every patch before merging.

## V. Challenges and Opportunities

**Challenges I ran into:**

- **Confident mistakes.** The wrong project board number looked just as sure as the right answers.
- **Default design.** Its first design ideas were generic. I had to reject a lot to get something I liked.
- **Losing context.** In long sessions it sometimes forgot earlier decisions, and I had to restate them.
- **Credit.** Code written with AI, or with teammates at my computer, all shows up under one GitHub account. That makes it harder to show who did what.
- **Over-reliance.** It is very easy to stop thinking and just paste. Usually due to close deadlines

**Opportunities:** AI could be used more for writing tests, reviewing pull requests before a human does, and quickly trying several design options. The course could teach these on purpose instead of leaving students to figure them out.

## VI. Comparative Analysis

**Engagement:** AI kept me moving. With the traditional approach (readings, screencasts, and doing WODs by hand) I got stuck and stayed stuck. With AI I almost never stayed stuck, which kept me working but also meant I didn't struggle long enough to learn some things.

**Knowledge retention:** The traditional approach wins when AI writes the code. Things I typed and debugged myself (the `isUnique` tutor session, `reduce`) stuck. Things AI typed for me mostly didn't.

**Practical skills:** AI wins for building real things. I learned branching, pull requests, CI checks, environment variables, and deployment because AI let us build a project big enough to need them.

## VII. Future Considerations

AI tools are moving from chat windows to agents that can run code, run tests, and open pull requests. I already used that on our final project. Software engineering classes will have to grade differently, because "did the code work" no longer shows whether the student understands it. Explaining code, reviewing it, and catching what the AI got wrong will matter more. The open problems are honesty and credit: knowing who actually did the work and how much was AI.

## VIII. Conclusion

AI was the biggest tool I used in ICS 314. It made me faster and let our team ship a site I'm mostly proud of. It also showed me that understanding only comes from doing part of the work myself.

**My recommendations for future classes:**

1. Have students do the first attempt of each practice WOD without AI, then allow it for review.
3. Teach students to use AI as a tutor ("explain why") and not only as a code generator.
4. Teach checking AI work on purpose: run it locally, write tests, and wait for CI before merging.

---

*AI use: Claude was used to organize my notes and draft me the essay skeleton. I made sure to review, edited, and filled in the parts only I could answer.*
