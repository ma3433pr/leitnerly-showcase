# Leitnerly

**A Persian-first web app for learning English with spaced repetition, stories and games.**

[Open the app](https://leitnerly.ir) · [What's new in 2.0.0](CHANGELOG.md) · [نسخه‌ی فارسی](README.fa.md)

![Leitnerly dashboard with today's reviews and daily quests](screenshots/desktop-home.png)

> This repository presents the product. The source code and learning content are private.

## What it does

Leitnerly helps Persian speakers build lasting English vocabulary. Each word moves through five Leitner boxes: words you know come back later, and words you forget come back sooner. Short lessons, stories and quests give learners a reason to return each day.

- **Review:** the English sentence first, then the meaning and translation, with pronunciation and keyboard shortcuts
- **Word bank:** more than 1,700 graded words with search and a self-test mode, plus synonyms, antonyms and word forms for many of them
- **Placement test:** an adaptive test from A1 to C1 with a review plan
- **Stories and travel English:** interactive scenes in which the learner makes choices
- **Grammar and songs:** Persian explanations with short checks, and lessons built around well-known songs
- **Motivation:** streaks with freezes, two daily quests, a weekly league, numbered badges for special days and profiles with avatars

## Screens

| Review card | Word bank |
| --- | --- |
| ![Review card showing the word generous, its meaning and a sentence](screenshots/desktop-review.png) | ![Word bank cards with synonyms and antonyms](screenshots/desktop-word-bank.png) |

<p align="center">
  <img src="screenshots/mobile-home.png" width="19%" alt="Dashboard on a phone">
  <img src="screenshots/mobile-progress.png" width="19%" alt="Daily quests, level and learning path on a phone">
  <img src="screenshots/mobile-review.png" width="19%" alt="Review card on a phone">
  <img src="screenshots/mobile-word-bank.png" width="19%" alt="Word bank on a phone">
  <img src="screenshots/mobile-profile.png" width="19%" alt="Learner profile on a phone">
</p>

All names and numbers in the screenshots are sample data.

## How it is built

| Area | Approach |
| --- | --- |
| Interface | HTML, CSS and JavaScript without a framework; right-to-left first, with isolated English text |
| Back end | PostgreSQL and Edge Functions on Supabase |
| Hosting | Static delivery on Vercel with versioned, long-lived caching |
| Accounts | E-mail confirmation with a one-time code |
| Data access | Row-level security on every application table; review scheduling and points are calculated on the server |
| Browser protection | Content Security Policy, HSTS and framing protection |

## Try it

Create an account at [leitnerly.ir](https://leitnerly.ir) or [leitnerly.vercel.app](https://leitnerly.vercel.app). New accounts include 30 free days.

## Rights

Copyright © 2026 ma3433pr. All rights reserved. See [LICENSE](LICENSE) and [third-party credits](CREDITS.md).
