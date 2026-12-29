<div align="center">

# Gibbs

**Finds the bugs that only show up when several people use your app at the same moment.**

It makes a private copy of a web app, uses it like real people do, breaks it on purpose,<br>and reports a bug as proven only when it happens **5 out of 5 times**.

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-16211d?style=flat-square)](LICENSE)
[![Status: early preview](https://img.shields.io/badge/status-early%20preview-b92a1c?style=flat-square)](#status)
[![Live demo report](https://img.shields.io/badge/demo-open%20the%20report-16211d?style=flat-square)](https://gibbs-check.github.io/gibbs/demo/)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js%2022+-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Linux](https://img.shields.io/badge/Linux%20sandbox-FCC624?style=flat-square&logo=linux&logoColor=black)
![Tokio](https://img.shields.io/badge/Tokio-3B3B3B?style=flat-square&logo=rust&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)
![Zod](https://img.shields.io/badge/Zod-408AFF?style=flat-square&logo=zod&logoColor=white)
![Model Context Protocol](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)

<br>

<a href="https://gibbs-check.github.io/gibbs/demo/"><img src="docs/report.png" width="860" alt="The report of a real check: 9 proven breaks, 182 tries held, 9 things not checked. Under it, every step of the visit, with a red stroke where the app broke."></a>

<sub>A real report from our practice app. <a href="https://gibbs-check.github.io/gibbs/demo/">Open it</a> and click through the bugs.</sub>

</div>

---

## The problem

Two people buy the last seat in the same second, and both get it. Somebody presses **Pay** twice, and the money leaves twice. The server restarts in the middle of a transfer, and 300 are gone.

Most tests click through an app like **one** careful person, so they never see this. Real life is several people, slow networks and bad timing.

## What Gibbs does

```
npx gibbs check
```

<img src="docs/terminal.png" width="860" alt="The terminal during a check: the network is closed, then the first proven breaks appear after 26 seconds.">

1. **Copies** your app into a closed room, with an empty database of its own and made-up people.
2. **Uses** it like those people: they sign up, sign in, make things, share them and delete them.
3. **Breaks** it on purpose, at the exact moment that hurts.
4. **Proves** each bug 5 times, each time from fresh data.
5. **Explains** it in plain words, with the file and line, and one command to see it again.

Your own project is only read. Your real database is never touched.

## What a bug looks like

<img src="docs/find.png" width="860" alt="One proven bug: 350 leaves the jar twice after two quick presses. The page shows what happened, what should have happened, and a timeline of both presses.">

Every bug comes with a timeline you can walk through, step by step, and a command that makes it happen again:

```
npx gibbs replay press-twice.pay-invoice.8a32
```

After you repair it, the same command tells you whether the repair holds.

## What it tries

| Try | The question behind it |
|---|---|
| **Two at once** | Two people do the same thing in the same moment. Does one of them get lost? |
| **Press twice** | Somebody double-clicks. Is it done once or twice? |
| **Stop halfway** | The app or the database line dies in the middle. Is half of it saved? |
| **"Done!"** | The app says it worked. Is it really saved? |
| **A stranger reads** | Somebody changes the address. Do they see another person's data? |
| **A stranger changes** | Can they delete or edit what isn't theirs? |
| **Typed text** | Does something you type turn into a database command? |
| **Secrets** | Does an answer hold a password hash or a token? |
| **More rows** | Does a page ask the database again for every single row? |

## How it works

```mermaid
flowchart LR
  A[Your project] -->|read only| B[Private copy]
  B --> C[A visit<br/>by made-up people]
  C --> D{Break it<br/>on purpose}
  D -->|5 of 5 times| E[Proven bug<br/>with file and line]
  D -->|not sure| F[A question,<br/>never called proven]
  D -->|holds| G[Counted as held]
```

The hard part is timing. Gibbs puts a small **Rust program between the app and its database**. It can hold one single save for a moment, let another request pass, or cut the line at that point. So a bug that is rare in real life happens every time here, and you can repeat it.

After each try, everything goes back to exactly how it was. That's why "5 out of 5" means something.

## Built with

| Part | Made with | Why |
|---|---|---|
| Command, visits, checks, report | **TypeScript** on **Node.js** | The apps we check are written in it too |
| Between the app and the database | **Rust**, **Tokio** | Exact timing |
| Databases | **PostgreSQL**, **MongoDB** | The two we can check today |
| The closed room | **Linux**, **bubblewrap** | Keeps the copy away from the real internet |
| Pictures of the pages | **Playwright** | A real browser |
| Checking our own data | **Zod** | Clear errors instead of silent ones |
| For AI coding tools | **Model Context Protocol** | An assistant can start a check and read the result |

**No AI decides what is a bug.** AI can read code and give hints, but only the engine may say "proven".

## Honest numbers

| | |
|---|---|
| Practice app with 9 planted bugs | **9 of 9 found**, in under 2 minutes |
| The same app, repaired | **0 false alarms** |
| Open-source projects whose code it has read | **1,998** |
| Open-source apps it has checked from start to end by itself | **532** |
| 60 of its finds, picked at random from apps we never tuned on, judged by a separate AI that read the code | **53 true**: 32 that matter, 21 small ones |
| Automated tests of Gibbs itself | **1,800+** |

**What these numbers don't say:** in the last big test it tried 1,187 apps, and it can check about 490 of them today. The others don't start, or it finds no way to sign in. 7 of the 60 finds were no real bug, and how serious a bug is was right in 37 of 60. The judge was one AI, not a person.

## What it can't do yet

- It checks **Node.js** apps with **PostgreSQL** or **MongoDB**. Other languages and databases come later.
- It needs Linux on x64. On Windows it runs through WSL.
- It can't get into apps where people sign in only with Google or a similar service.
- It is weak on everyday mistakes, like a wrong sum, a wrong date or a list that leaves something out. That is what we build next.
- It tries what its visit opens. When it finds nothing, that is **not** a promise that there are no bugs. The report always lists what was not checked.

## Status

Early preview. This repository holds the documentation and the demo report. The engine's source code isn't published yet, and neither is the npm package.

**Next steps**

- [ ] Fewer false alarms on real apps, and small bugs called small
- [ ] First release on npm
- [ ] **Gibbs Check**, a GitHub App that checks every pull request

## Why the name?

*Gibbs sampling* is a well-known method in statistics and machine learning. It never trusts one try: it draws again and again until the picture is clear. We borrowed the name and the idea, not the method.

## License

Everything in this repository is under the [Apache License 2.0](LICENSE).

<div align="center"><br><sub>Built by <a href="https://github.com/manishguptha188">manishguptha188</a>, with the help of AI coding agents.</sub></div>
