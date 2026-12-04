---
layout: essay
type: essay
title: "Lost and Found: Patterns I Didn't Know We Were Using"
# All dates must be YYYY-MM-DD format!
date: 2026-12-02
published: true
labels:
  - Software Engineering
  - Design Patterns
  - Next.js
---

<img class="img-fluid rounded mx-auto d-block" src="../img/design-patterns/laf-patterns.svg" alt="Diagram of the design patterns in the UH Manoa Lost and Found app">

## Every Lost and Found Box Looks the Same

Go to any lost and found on campus and you'll see the same stuff like water bottles, headphones, jewelry, keys, etc. Different building, different times, same items. People lose the same things over and over.

Software is like that too. Different apps, different teams, but the same problems keep showing up. How do I make sure there's only one of something? How do I keep my teammates from having to learn the whole database? How do I tell people when something changes?

My team spent the last few weeks building a lost and found website for UH Manoa. Somewhere along the way I realized we had been solving these same old problems the whole time, and other programmers already had names for our solutions. Those names are called **design patterns**.

## What Is a Design Pattern?

A design pattern is a named, reusable solution to a problem that keeps coming up in software design. The idea became popularized in 1994 when four authors (the "Gang of Four") published *Design Patterns*, a book that described 23 of them.

A pattern isn't code you copy and paste. It's more like a shape. A shape can be made of different materials but will end up with a similar result. In programming terms, two programmers can write a Singleton in two different languages and the code will look nothing alike, but the idea is the same. That's why patterns are useful: they give programmers a shared vocabulary. If I tell a teammate "just put a facade (a design pattern) in front of it," they know what I mean without me drawing a diagram.

Here are the patterns I found in our project, which runs on Next.js, React, Prisma, and PostgreSQL.

## Found Item #1: Only One Database Client (Singleton)

The **Singleton** pattern makes sure a program only has one instance of something, and gives everyone the same way to reach it. Our app talks to the database through a `PrismaClient`, and this is the entire file that creates it:

```typescript
// src/lib/prisma.ts
import { PrismaPg } from "@prisma/adapter-pg";
import { PrismaClient } from "@prisma/client";

const connectionString = `${process.env.DATABASE_URL}`;

const adapter = new PrismaPg({ connectionString });
const prisma = new PrismaClient({ adapter });

export { prisma };
```

There's no fancy class here. The trick is that Node only runs a module once and then caches it. Every file that writes `import { prisma } from '@/lib/prisma'` gets the exact same client. That matters because each client opens its own pool of database connections. If every page made its own, we would run out of connections fast.

To be honest, it isn't a "textbook" Singleton. Nothing stops someone from typing `new PrismaClient()` in another file. It works because the team agrees to import this one instead. That's a pattern too: sometimes the rule lives in the team, not the code.

## Found Item #2: A Front Desk for the Database (Facade)

A **Facade** is a simple front for something complicated. Think of the front desk at a lost and found. You don't dig through the bins yourself. You say "black wallet, lost Tuesday," and the person at the desk handles the rest.

For our second milestone, I took the issue to add an `Item` table to the database. My teammates were building the Browse page and the Item Details page at the same time, and I didn't want them to have to learn Prisma's query syntax just to show a list. So I wrote `items.ts`:

```typescript
// src/lib/items.ts
import { prisma } from '@/lib/prisma';

/** Every item, newest first (Browse page). */
export async function getAllItems() {
  return prisma.item.findMany({ orderBy: { postedAt: 'desc' } });
}

/** One item by its id, or null if it does not exist (Item Details page). */
export async function getItemById(id: number) {
  if (!Number.isInteger(id)) return null;
  return prisma.item.findUnique({ where: { id } });
}
```

Now a page just calls `getItemById(5)`. It doesn't care about `findUnique`, `where` clauses, or what happens with a bad id. If we ever change how items are stored, we change this one file and every page keeps working.

I did the same thing for the Report page. The form calls one function, `createItem()`, and that function checks that you're logged in, validates every field, and saves the item. The form doesn't know any of that is happening.

## Found Item #3: "We Found a Possible Match!" (Observer)

The **Observer** pattern lets one object (the subject) notify a list of other objects (the observers) whenever something changes, without the subject needing to know what those observers do with the news. A YouTube subscription works this way: the channel uploads once, and every subscriber gets a notification.

My teammate Riki added a notification system on top of my `createItem()` function, and it follows the same idea. When someone posts an item, the app looks for active posts of the opposite type in the same category and notifies each of their owners:

```typescript
// src/lib/itemActions.ts (shortened)
const oppositeType = type === 'lost' ? 'found' : 'lost';

const potentialMatches = await tx.item.findMany({
  where: { type: oppositeType, category: input.category, status: 'active' },
});

for (const match of potentialMatches) {
  await tx.notification.create({
    data: {
      recipient: match.owner,
      type: 'possible_match',
      title: 'A possible match was posted!',
      itemId: newItem.id,
    },
  });
}
```

So if you lost your keys and posted about it, you're basically "subscribed" to the Keys category. When someone posts that they found keys, you get notified. The difference from the textbook version is that nobody clicks a subscribe button. Having an active post *is* the subscription.

React works the same way on a smaller scale. When the Report page calls `setReportType('found')`, React notices the state changed and redraws every part of the page that depends on it. The buttons, the labels, and the form all update without me telling each one to.

## Found Item #4: Stand-Ins and Swappable Parts (Proxy and Strategy)

A **Proxy** is a stand-in that sits in front of the real thing and controls access to it. Fun fact: Next.js 16 literally renamed its "middleware" file to `proxy.ts`. Ours is one line:

```typescript
// src/proxy.ts
export { auth as proxy } from "@/lib/auth"
```

Every request passes through the proxy first, which looks up who is logged in before the page ever runs.

The login itself uses the **Strategy** pattern, where you can swap one algorithm for another without changing the code that uses it. NextAuth takes a list of `providers`, and each provider is a different strategy for proving who you are. We use email and password:

```typescript
// src/lib/auth.ts (shortened)
export const { auth, signIn, signOut, handlers } = NextAuth({
  providers: [
    Credentials({
      async authorize(credentials) {
        // look up the user and compare the hashed password
      },
    }),
  ],
});
```

If we wanted students to sign in with their UH Google accounts instead, we would add a Google provider to that list. The sign-in page, the proxy, and `createItem()` wouldn't change at all. They only ask "who is this?" and don't care how the answer was found.

## Why the Names Matter

None of us sat down and said "today we will implement the Observer pattern." We just had problems and solved them. But knowing the names changed how I see the code. When I read `items.ts` now, I don't see three random functions. I see a facade, and I know what belongs in it and what doesn't.

The names also matter outside of class. If an interviewer asks "what is a design pattern?", my answer is: *a proven, named solution to a problem that keeps coming up, so developers don't have to reinvent it and can talk about it in one word.* Then I can point to a real project where I used one.


## AI Use

I used Claude to help me research what design patterns are, find the design patterns in my team's code, give sample sections and organize this essay, and make the diagram at the top. I reviewed the code examples against our repository and edited the essay in my own words.
