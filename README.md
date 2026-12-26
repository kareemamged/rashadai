# Rashad AI

A health assistant in Arabic and English. You write what you feel, or add a photo, and it answers with general information and tells you when a doctor should see it.

It was my graduation project for the React Frontend track of the Digital Egypt Pioneers Program (DEPI), sponsored by Egypt's Ministry of Communications and Information Technology, in May 2025. I led the team and wrote the code.

**[Open the demo](https://rashadai.vercel.app/)**. It needs no account.

![A sample chat in the Rashad AI demo, in English](images/chat.webp)

It gives general information only. It is not a medical device, and it does not replace a doctor.

## Two minutes in the demo

1. Pick one of the four questions, then change the language from the globe. The whole page turns around.
2. Write a comment under an article in the blog. Nobody sees it yet.
3. Press **Admin panel** at the top and approve it. Now it is under the article.

The demo is the same app with made-up data that stays in your browser. No AI runs behind it: the four answers were prepared in advance, and any other question gets a reply that says so. In the original, Google Gemini answers and Supabase keeps the data.

## What people do on it

A visitor creates an account and asks. They can edit a question, ask for the answer again, rate it or save it for later, and export their chats to a file. There is also a health blog where readers comment. The team works from a panel: articles, comments, reviews, members, permissions and the look of the site.

![Articles in the admin panel, in Arabic](images/panel.webp)

## What I used, and why

| Part | Tool | Why this one |
|---|---|---|
| Screens | React 18, TypeScript, Vite | It was the React track, and the panel alone has 24 components. Types show me what breaks when I change one of them. |
| Style | Tailwind CSS | The chat, the blog and the panel share the same spacing and colours. |
| Shared state | Zustand | The chat, the login and the language each have a store of their own, and any screen can read them. |
| Two languages | i18next | More than 1,100 texts in each language, and the page turns right to left with Arabic. |
| Answers | Google Gemini | It takes a photo and a question together, and it can answer in Arabic or English. |
| Data and login | Supabase (PostgreSQL) | Accounts, articles and comments sit in one place, so there is one backend to look after. |
| Email | A small Node.js service | Confirmation and password messages go out from the site's own mailbox. |

## Three decisions I would talk about in an interview

**The model gets its limits first.** Before any question, it is told to stay with health topics, give general information, never say what illness you have, and send you to a doctor for advice. The same line stays on the screen under the box where you type.

**Nothing from a visitor goes live alone.** A comment on an article waits until someone from the team approves it.

**Arabic is a full version.** The chat and the panel turn around, down to the side the buttons sit on.

![The same chat in Arabic](images/chat-arabic.webp)

## What I would change today

I built this in 2025, and I would do two things differently now. Questions would pass through my own server, so I can limit how much each person uses and switch the model without a new release. And chats would be saved in the account, because today the list stays on the device you used.

## In this repository

- [`structure/folders.md`](structure/folders.md): how the project is organised.
- [`structure/flows.md`](structure/flows.md): the road of one question, and of one comment, step by step.

If you are hiring and want to see the code itself, write to me and I will open it on a call.

Kareem Amged, [kareemamgad.com](https://kareemamgad.com), kareem@kareemamgad.com
