---
title: 2026 in review
description: A look back at my year in open source and beyond, and what's next for me in 2027.
date: 2027-01-01
---

The year of 2026 was a very special one for me, both personally and professionally. I started living on my own, learned a lot of recipes, started writing personal articles (like this one!), and got more opportunities than ever in my career.

In numbers, I've contributed to 8 different open-source projects, reviewed more than 1,100 pull requests, and got more than 150 of my own merged across public and private repositories. Of course, numbers aren't everything and are far from telling the full story, so let's go in depth.

## Astro

2026 was my third year as a core maintainer of Astro, so of course, it was a big part of my year. I am most active in its documentation, helping with reviews and taking charge of our internationalization efforts, being involved in 931 of the 1,941 pull requests merged in our documentation, almost half of everything that went in.

It was a busy year: we released Astro 6 in March and Astro 7 in June, bringing new features such as route caching, advanced routing, the Rust compiler, and more great things cooked up by the team.

Besides documentation, I am also an active user of Astro in both my personal projects and private work, so I've also made my own share of contributions to the core repository, including [an overhaul of Astro's error messages](https://github.com/withastro/astro/pull/16593) and [a fix for a regression in our Vercel adapter](https://github.com/withastro/astro/pull/18008) traced back to January 2025.

## Biome

I also had the opportunity to join the [Biome](https://biomejs.dev/) team temporarily, as a part of their [documentation improvement project](https://biomejs.dev/blog/collaboration-new-docs/) alongside [Sarah Rainsberger](https://bsky.app/profile/sarah11918.rainsberger.ca).

This was a gigantic but rewarding effort: from May to December, more than 300 pages and the sidebar were [reworked or reorganized](https://github.com/biomejs/website/pull/4816) with the goal of improving clarity, adding missing examples, fixing factual errors, making sure the documentation follows [Diátaxis'](https://diataxis.fr/) architecture, and even making some styling improvements.

I believe it's hard to tell how good documentation is, or how much better it got. Unlike code, you can't really benchmark documentation, as it's mostly a work of communication and empathy. Despite that, to try and illustrate the work done, you can reference this table:

|                         |   Before |          Now |
| ----------------------- | -------: | -----------: |
| Sidebar entries         |       60 |       **33** |
| Largest sidebar section | 25 pages | **10 pages** |
| Rule and action lists   | 20 pages |  **2 pages** |
| Sentences over 30 words |     2.7% |     **1.0%** |

If you're a user of Biome, I hope that my work has helped you understand it better and find what you need faster. At the end of this work, I also wrote [a writing and style guide](https://github.com/biomejs/website/pull/4862) for the Biome team, so they can continue what was started without me. After all, docs also need docs!

## Decap CMS

Similarly to Biome, I joined [Decap CMS](https://decapcms.org/) on a contract to help them deal with a gigantic backlog of pull requests, issues, and documentation needs.

Most of that time was spent reviewing around 100 pull requests, helping the team release new features and improvements, such as [a new Forgejo backend](https://github.com/decaporg/decap-cms/pull/7726), [performance improvements to the editor](https://github.com/decaporg/decap-cms/pull/7793), [the new rich text widget](https://decapcms.org/blog/richtext-widget-replaces-markdown-widget/), and more. I also made some improvements myself, like [better labels for screen readers](https://github.com/decaporg/decap-cms/pull/7720) and [moving the codebase to React's modern JSX runtime](https://github.com/decaporg/decap-cms/pull/7876).

Thanks to all this work, I was able to help the team close more than 200 issues, some that were more than 8 years old, from the Netlify CMS era.

If you used Decap CMS in the past, I recommend taking another look at it. It got much better last year and I hope you like it! In fact, right by the end of my contract, the team released [Decap Turbo](https://decapcms.org/turbo/), a managed hosting solution that, from what I tested, works great.

## Lunaria

[Lunaria](https://lunaria.dev/) is my own project, a localization management toolchain to help you track and manage the localization of your open-source projects through Git, with around 10,000 weekly downloads.

Last year, I released both v0.2 and v0.3 versions, and had the pleasure of seeing it being adopted in many other projects, such as [Aspire](https://aspire.dev/i18n/), [EmDash CMS](https://i18n.emdashcms.com/), and [npmx](https://main.npmx.dev/translation-status).

I spent most of 2026 building Lunaria v1.0, which was long overdue and is finally close to release. You will soon learn more, but this release will bring a fully overhauled dashboard, tracking improvements, and up to 12x faster builds. By the way, you can see it in action by doing a checkout of my [v1.0 migration pull request for Astro Docs](https://github.com/withastro/docs/pull/15379).

All of that was done in my free time on weekends, with the support of my sponsors [Chris Swithinbank](https://github.com/delucis), [Nate Moore](https://github.com/natemoo-re), [Nick Gray](https://github.com/nickgraynews), and [Philippe Serhal](https://github.com/serhalp). Thank you, folks!

:::note[Using Lunaria?]
Please consider [sponsoring me on GitHub](https://github.com/sponsors/yanthomasdev), especially if you represent a company that depends on it.
:::

## Other projects and work

Despite working mostly on open source, I also do my fair share of private work, most of which is under NDA and I can't go into detail about, but overall, it's been a great experience and helped make my work on the things I like more sustainable.

I've also released a project that isn't for developers, called [Craqueou](https://craqueou.com.br/) -- it's basically a collection of soccer trivia games, such as guess the squad, connections, grid, draft, and more.

It's been a lot of fun building this one, and I'm happy to see how it got covered by sports YouTubers and journalists from Brazil, getting thousands of daily players.

Speaking of journalists, I might be working on something in that regard this year. I can't disclose much yet, but I'm sure it's going to be a fun experience.

## Now in 2027

This year, I hope I can buy my first apartment (I'm renting right now) and be even more active in open-source projects than last year, contributing more to some projects I wasn't able to dedicate as much time to as I'd hoped.

I also plan to release a new project after Lunaria v1.0, a fast link checking tool inspired by Astro's internal one, which checks for much more than broken links. Lunaria was also a project that started from an internal tool in Astro, so I hope it can help people and succeed the same way Lunaria did.

After the end of some of my contracts, I now have a lot more time and available slots for work, so if your project or company needs an extra hand, please reach out by [email](mailto:yanthomas.b@gmail.com), on [LinkedIn](https://www.linkedin.com/in/yanthomasdev/), or on my [social accounts](https://bsky.app/profile/yanthomas.dev) with any part-time or full-time roles you might have for me. Be it documentation, localization, accessibility, OSS maintenance, or developer experience, I'm your guy.

:::note[Can't hire me?]
You can also help me by [sponsoring my open-source work on GitHub](https://github.com/sponsors/yanthomasdev), it goes a long way in helping me spend more time in projects such as Lunaria.
:::

Thank you for reading this far, and to everyone who worked with me, gave me an opportunity, or sponsored me last year. I wish you a great 2027, with good health, exciting projects, and everything nice.
