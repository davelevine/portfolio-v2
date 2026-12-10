---
title: Upshot
tech:
  - Python
  - JavaScript
  - Cloudflare Workers
  - Workers KV
  - Durable Objects
  - R2
  - Claude Haiku
  - Kokoro
  - GitHub Actions
stack: ['Python', 'Cloudflare Workers']
description: A news digest for AI, security, infrastructure, software engineering and tech regulation. It reads a curated list of feeds, has an LLM keep only the stories worth reading, and sums each one up with what to do about it.
summary: "A tech news digest that keeps only the stories worth reading."

liveLink: https://upshot.me
githubLink: https://github.com/davelevine/upshot
image: https://cdn.levine.io/uploads/images/gallery/2026-12/upshot-light.webp
imageDark: https://cdn.levine.io/uploads/images/gallery/2026-12/upshot-dark.webp
imageBorder: false
isFeatured: true

---

## Description

A news digest for AI, security, infrastructure, software engineering and tech regulation, inspired by [watch.edebost.com]. Every hour it reads a curated list of feeds and sends each new story to Claude Haiku, which gives it a category, a relevance score and a one-sentence summary. Stories that clear their category's bar are published, with no quota, so a big day shows a dozen and a slow day a few. Each morning it picks five essentials from the last seven days, and each Monday it writes the Weekly Upshot, a short edition of the week before.

There's no server or database. A scheduled GitHub Actions job builds the data and deploys it with a Cloudflare Worker, which serves the static site and the stored article text.

## Key Takeaways

* Each story is scored on its own, so its score never depends on what it was batched with. Repeat coverage of the same event is kept, because it fills in each CVE's timeline.
* Stories about a flaw under active attack are tagged **Exploited**, with whether a patch is out, and supply-chain attacks are tagged **Compromised**. Each CVE a story names gets a page with its CVSS and EPSS scores, CISA's listing and a timeline from disclosure to coverage. Readers can track a CVE, or list the vendors and products they run to collect the stories about them.
* A built-in reader opens each article with its upshot: a few bullets on what happened and what to do. Every figure in a bullet must appear word for word in the article, or the bullet is dropped. The Weekly Upshot is checked the same way, sentence by sentence.
* Article text is extracted at build time with Mozilla's [Readability] and stored in [Workers KV], so the reader never fetches from publishers. Pictures from sites that don't allow embedding are left out instead of failing.
* Each story is also voiced with [Kokoro], an open text-to-speech model, in an hourly job that stores the audio in R2.
* Front end in plain JavaScript, with no framework or build step. It installs as an app and works offline, and read state syncs across devices with a code instead of an account.
* Runs on the free tiers of GitHub Actions and Cloudflare Workers, plus a Claude subscription through the Claude Code CLI.

  [watch.edebost.com]: https://watch.edebost.com/
  [Readability]: https://github.com/mozilla/readability
  [Workers KV]: https://developers.cloudflare.com/kv/
  [Kokoro]: https://huggingface.co/hexgrad/Kokoro-82M
