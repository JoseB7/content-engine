# Content Engine

A content system I designed for a local services business. It turns an SEO keyword roadmap into finished, on-brand articles: ideas are generated, drafts are checked automatically, and a human proofreads before anything goes live.

The goal was simple: **cut the repetitive work so the time goes where it pays off, which is intentional SEO linking.**

> This repo is a case study. It shows the process, not the production tool. All examples are invented.

**Walkthrough:** open [`walkthrough/index.html`](walkthrough/index.html), or see the GitHub Pages link in the repo sidebar.

![Content Engine walkthrough](docs/screenshot-walkthrough.png)

---

## The problem

- Topics were picked month to month, mostly around the season, with no roadmap behind them.
- Writers spent hours on ideas and first drafts that didn't target anything specific.
- Reviewing drafts meant catching the same mistakes over and over.
- Internal links were an afterthought, so new content didn't support the pages that bring in business.

## How the engine works

```mermaid
flowchart LR
    R[SEO roadmap<br/>services × locations] --> I[Idea generation]
    I --> D[Draft]
    D --> Q{Automated QA}
    Q -- fails --> D
    Q -- passes --> H[Human proofread]
    H --> L[Intentional linking]
    L --> P[Publish + track]
```

1. **Follow the SEO roadmap.** Every piece starts from a planned keyword: a service, a location, and the search intent behind it. Nothing is written just to fill the calendar.
2. **Generate ideas.** The engine turns each keyword into title ideas for each channel, so the keyword stays the same while the angle fits the audience.
3. **Draft.** Writers get a complete brief with the rules already in it, so they don't start from a blank page.
4. **Automated QA.** Each draft is checked for the mistakes that keep coming back before a person ever reads it.
5. **Human proofread.** A person reviews tone, accuracy and brand fit. The automated check catches mechanical errors; the human catches what matters to a customer.
6. **Intentional linking.** With the busywork gone, the time goes into linking each piece to the right service and location pages, and building topic clusters that support them.
7. **Publish and track.** Every piece is logged by brand, channel and status, so everyone can see what's planned, in review and live.

## What changed

- Less time spent on ideas, first drafts and repeated review notes.
- Content follows a roadmap instead of the calendar.
- Every article supports a specific service or location page.
- Review moved from scattered messages to one clear approval step.

## Skills shown

SEO strategy · keyword roadmapping · local SEO · internal linking · content operations · AI-assisted workflows · QA design · process automation

## License

MIT
