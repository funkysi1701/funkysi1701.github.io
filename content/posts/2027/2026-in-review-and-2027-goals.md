+++
title = "2026 Unwrapped and goals for 2027"
date = "2027-01-01T09:00:00Z"
year = "2027"
month = "2027-01"
author = "funkysi1701"
authorTwitter = "funkysi1701"
cover = "/images/2027/2026-unwrapped.jpg"
images = ['/images/2027/2026-unwrapped.jpg']
tags = ["Retrospective", "Goals", "Yearly Review", "Blogging", "parkrun"]
categories = ["tech"]
description = "A 2026 Unwrapped of blogging, parkrun, side projects, and career twists — plus how the year stacked up against my goals and what I am aiming for in 2027."
showFullContent = false
readingTime = true
copyright = false
featured = false
draft = false
aliases = [
  "/2026-in-review-and-2027-goals",
  "/posts/2026-in-review-and-2027-goals",
  "/2026-unwrapped",
  "/posts/2026-unwrapped"
]
+++

## 2026 Unwrapped

If Spotify can tell me what I listened to all year, I can at least tally what I actually *did*. Here is my 2026 Unwrapped — blogging, running, side projects, and a career year that did not go to plan.

### Your year in numbers

| Stat | 2026 |
|------|------|
| Blog posts published | **13** (goal was 24) |
| parkrun 5ks finished | **28** |
| parkrun personal best | **34m 11s** (Vermuyden Way, 15 August) |
| Named parkrun venues | **7** (home course plus Selby, Withernsea, Poolsbrook, Frickley Country, Scunthorpe, Humber Bridge) |
| Other races | **Run the Runway** 5.8k in Doncaster (21 March) |
| Conferences / community | **NDC London** (volunteer, second year) and regular **[LeedsSharp](https://www.meetup.com/leeds-sharp/)** |
| Live side projects shipped or grown | **[Episode Atlas](https://www.episodeatlas.com/)**, **[Signal Diff](https://signaldiff.dev/)** CLI/Action work, semantic search, homelab GitOps |

Volume of posts was down on 2025. Depth was not. A lot of 2026 went into *shipping* things and writing from that experience, rather than chasing a weekly publishing streak.

## How 2026 stacked up against the goals

At the start of the year I set [content and technical goals for 2026](/posts/2026/2025-in-review-and-2026-goals/). Honest scorecard:

### Content goals

- **Publish at least 24 posts** — Missed. Thirteen posts made it out the door. Job search, side projects, and life ate the weekly cadence I had hoped for.
- **Deep dive into AI/ML** — Hit. Not academic ML papers, but practical tooling: how I use AI on side projects, pairing in Cursor and Copilot, and building agent-friendly CLIs.
- **More hands-on tutorials** — Partial hit. [GitOps with Flux](/posts/2026/gitops-with-flux-on-my-k3s-cluster/), [HTTP QUERY](/posts/2026/http-query-method/), and [ACR vs ECR](/posts/2026/acr-vs-ecr/) are the follow-along style posts I wanted more of.

### Technical skills

- **Master Kubernetes** — Progress. Homelab k3s plus Flux moved me from “I can deploy a chart” to “git is the control plane for the platform bits.”
- **Advanced observability** — Light. I used what I learned in 2025; I did not publish a deep follow-up this year.
- **Cloud-native patterns** — Hit. GitOps, registries, and container workflows showed up both at home and in posts.
- **AI integration** — Hit. Semantic search, Episode Atlas workflows, and Signal Diff for coding agents.
- **Platform engineering** — Partial. Flux + SOPS + cert-manager on the cluster is the most “internal platform” shaped work I did publicly.

### parkrun and getting outside

That goal was simply “keep doing this.” I did. Twenty-eight parkruns, a handful of tourist events, two days volunteering as a tail walker, and one runway 5k. The habit stuck harder than the blogging streak — and that is fine.

## Themes from the year

### Career plot twist

Early in the year I was made redundant. I wrote about that head-on in [AI will not replace us developers](/posts/2026/ai-wont-replace-developers/) and later shared what actually helped in interviews in [Stay visible when made redundant](/posts/2026/stay-visible-as-a-developer-when-you-are-made-redundant/). Showing up at events, keeping the blog alive, and having side projects people could click were not abstract advice — they were what I leaned on.

By autumn I was working at [Microlise](https://www.microlise.com/). I am glad the visibility habits were already in place before I needed them.

### AI as a daily tool, not a demo

2026 was the year AI stopped being a novelty post and became part of how I ship:

- [How I use AI on side projects](/posts/2026/how-i-use-ai-on-side-projects/)
- [Pairing with AI in VS Code and Cursor](/posts/2026/ai-pair-programming-dotnet/)
- [Signal Diff CLI for coding agents](/posts/2026/signal-diff-cli/)

The through-line is the same: useful prompts, honest review of the output, and clear boundaries around secrets and employer code.

### Side projects that left localhost

- **[Episode Atlas](https://www.episodeatlas.com/)** — search 900+ *Star Trek* episodes, mark what you have watched, and pick what to watch next. I finally wrote it up in [Episode Atlas: track your Trek rewatch](/posts/2026/episode-atlas/).
- **Signal Diff** — crawl and SEO diff tooling for agents and CI, including the Action I already run against this site.
- **This blog’s platform** — still Hugo on Azure Static Web Apps, with more automation and agent-friendly workflows around it.

### Cloud-native and .NET

DevOps and .NET did not disappear; they just shared the stage with AI and career posts:

- [ACR vs ECR](/posts/2026/acr-vs-ecr/)
- [GitOps with Flux on my k3s cluster](/posts/2026/gitops-with-flux-on-my-k3s-cluster/)
- [.NET 5 to 10: features per release](/posts/2026/dotnet-5-to-10-features/)
- [HTTP QUERY: requests with a body](/posts/2026/http-query-method/)

### Community

Volunteering at [NDC London 2026](/posts/2026/ndc-london-2026/) for the second year running still beats attending as a normal delegate for me. LeedsSharp became a regular. Networking is still awkward. Showing up repeatedly helps anyway.

### Looking after more than the backlog

[What I am doing about climate change](/posts/2026/climate-change/) was personal rather than technical: bank, energy supplier, MP, and the company I work for. A hot summer made that feel less optional.

## Goals for 2027

Looking ahead, I want fewer aspirational bullet lists and more habits I can check without lying to myself.

### Content

- **Aim for 18+ posts** — lower than last year’s stretch target, high enough to stay visible. Prefer finishing a useful post over protecting a streak.
- **Write from shipped work** — Episode Atlas, Signal Diff, the blog platform, and real homelab lessons beat abstract round-ups.
- **Keep the honest career posts** when something is worth saying — without turning the blog into a job diary.

### Technical

- **Deepen GitOps / platform habits** on the homelab (and bring clearer write-ups when a pattern stabilises).
- **Ship Episode Atlas features users ask for** — progress tracking only matters if the next episode is easy to find.
- **Keep AI tooling practical** — CLIs, Actions, and workflows that save me time, not demos that impress for a week.
- **Pick one observability follow-up** I skipped in 2026 and actually publish it.

### Health and community

- **Keep parkrun as a default Saturday** — tourist when travel allows, volunteer when I can give a morning back.
- **Stay present at LeedsSharp / conferences** even when employed again. Visibility is cheaper to maintain than to rebuild.

## What would you like to see?

If you read along in 2026 — thank you. If there is a topic you want more of in 2027 (Kubernetes, AI workflows, *Star Trek* tooling, career stuff, parkrun nerdiness), say so in the comments or poke me on socials.

Here’s to a 2027 with fewer forced goals and more finished things.
