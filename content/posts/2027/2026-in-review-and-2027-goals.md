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
description = "Looking back at 2026: blog posts, parkrun, side projects, redundancy and a new job — plus how I did against my goals and what I want from 2027."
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

It is that time of year again. Time to look back at the year that has passed and think about the year ahead. 2026 was a mixed bag — some really good stuff, and some stuff I would rather not repeat.

I set [goals at the start of the year](/posts/2026/2025-in-review-and-2026-goals/). Spoiler: I did not hit all of them. Here is an honest look at what actually happened, with a bit of a “2026 Unwrapped” flavour because the numbers tell part of the story.

## 2026 by the numbers

- **13 blog posts** published (I had aimed for 24)
- **28 parkruns** finished, with a personal best of **34m 11s** at Vermuyden Way on 15 August
- **7 parkrun venues** — mostly Vermuyden Way, plus Selby, Withernsea Promenade, Poolsbrook, Frickley Country, Scunthorpe, and Humber Bridge
- **Run the Runway** 5.8k in Doncaster in March
- Volunteered at **NDC London** for the second year, and kept going to **[LeedsSharp](https://www.meetup.com/leeds-sharp/)**
- Kept building and shipping side projects: [Episode Atlas](https://www.episodeatlas.com/), [Signal Diff](https://signaldiff.dev/), semantic search, and GitOps on my homelab k3s cluster

Fewer posts than 2025, but a lot of the year went into shipping things and writing about what I learned along the way. I am happier with that trade-off than I expected to be.

## How did I do against my 2026 goals?

### Content goals

- **Publish at least 24 posts** — No. Thirteen made it out. Job hunting, side projects, and life got in the way of the weekly cadence I wanted.
- **Deep dive into AI/ML** — Yes, in a practical sense. Not research papers — more [how I use AI on side projects](/posts/2026/how-i-use-ai-on-side-projects/), [pairing in Cursor and Copilot](/posts/2026/ai-pair-programming-dotnet/), and tooling for coding agents.
- **More hands-on tutorials** — Some. [GitOps with Flux](/posts/2026/gitops-with-flux-on-my-k3s-cluster/), [HTTP QUERY](/posts/2026/http-query-method/), and [ACR vs ECR](/posts/2026/acr-vs-ecr/) are closer to the follow-along posts I had in mind.

### Technical skills

- **Master Kubernetes** — Progress. Homelab k3s plus Flux moved me on from “I can deploy a Helm chart” to treating git as the source of truth for the platform bits.
- **Advanced observability** — Not really. I used what I learned in 2025, but I did not write a deep follow-up this year.
- **Cloud-native patterns** — Yes. GitOps, registries, and containers showed up at home and in posts.
- **AI integration** — Yes. Semantic search, Episode Atlas, and Signal Diff for coding agents.
- **Platform engineering** — A bit. Flux, SOPS, and cert-manager on the cluster is the closest I got publicly.

### parkrun

At the start of 2026 I said I wanted to keep getting out and about after discovering parkrun at the end of 2025. That one stuck.

Twenty-eight parkruns, a few tourist events, two mornings volunteering as a tail walker, and one runway 5k. I am still not fast, but I am showing up on Saturdays, and that counts for more than I thought it would. The running habit held up better than the blogging streak this year — and that is fine.

## What happened in 2026

### Redundancy, then a new job

Early in the year I was made redundant. I wrote about that in [AI will not replace us developers](/posts/2026/ai-wont-replace-developers/) and later shared what actually helped while job hunting in [Stay visible when made redundant](/posts/2026/stay-visible-as-a-developer-when-you-are-made-redundant/).

Showing up at events, keeping this blog going, and having side projects people could click were not abstract tips. They were what I leaned on. I am not great at networking — I still stand in corners — but volunteering and turning up regularly helps.

By autumn I was working at [Microlise](https://www.microlise.com/). I am glad those visibility habits were already there before I needed them.

### AI as something I actually use

2026 was the year AI stopped being a novelty post topic and became part of how I get hobby work done:

- [How I use AI on side projects](/posts/2026/how-i-use-ai-on-side-projects/)
- [Pairing with AI in VS Code and Cursor](/posts/2026/ai-pair-programming-dotnet/)
- [Signal Diff CLI for coding agents](/posts/2026/signal-diff-cli/)

Same pattern each time: pick the right tool for how much context the problem needs, review the output properly, and keep secrets and work code out of the chat.

### Side projects that left localhost

- **[Episode Atlas](https://www.episodeatlas.com/)** — search 900+ *Star Trek* episodes, mark what you have watched, and pick what to watch next. Finally wrote it up in [Episode Atlas: track your Trek rewatch](/posts/2026/episode-atlas/).
- **Signal Diff** — crawl and SEO diffs for agents and CI, including the Action I already run against this site.
- **This blog** — still Hugo on Azure Static Web Apps, with more automation around it than there used to be.

### Cloud-native and .NET

DevOps and .NET did not go away; they just shared the year with AI and career posts:

- [ACR vs ECR](/posts/2026/acr-vs-ecr/)
- [GitOps with Flux on my k3s cluster](/posts/2026/gitops-with-flux-on-my-k3s-cluster/)
- [.NET 5 to 10: features per release](/posts/2026/dotnet-5-to-10-features/)
- [HTTP QUERY: requests with a body](/posts/2026/http-query-method/)

### Community

Volunteering at [NDC London 2026](/posts/2026/ndc-london-2026/) for the second year still beats attending as a normal delegate for me. LeedsSharp became a regular. Same lesson as last year: the connections are often as useful as the talks.

### Climate

I also wrote [What I am doing about climate change](/posts/2026/climate-change/) — bank, energy supplier, MP, and the company I work for. A hot summer made that feel less optional. Not a technical post, but it belongs in the year.

## Goals for 2027

I want fewer ambitious lists and more things I might actually stick to.

### Content

- Aim for **18+ posts** — lower than last year’s stretch target, still enough to stay visible. Better to finish a useful post than protect a streak.
- Write from things I have actually shipped — Episode Atlas, Signal Diff, this blog, and the homelab.
- Keep writing the honest career posts when something is worth saying, without turning the blog into a job diary.

### Technical

- Keep going with GitOps / platform habits on the homelab, and write them up when a pattern settles.
- Ship Episode Atlas features people ask for — progress tracking only helps if the next episode is easy to find.
- Keep AI tooling practical — CLIs, Actions, and workflows that save me time, not demos that impress for a week.
- Pick one observability follow-up I skipped in 2026 and actually publish it.

### Health and community

- Keep parkrun as a default Saturday. Tourist when I travel. Volunteer when I can give a morning back.
- Keep going to LeedsSharp and conferences even though I have a job again. It is easier to stay visible than to rebuild it later.

## What would you like to see?

Thank you to everyone who read, commented, or shared a post this year. It still means a lot.

What topics would you like me to cover in 2027? Kubernetes, AI workflows, *Star Trek* tooling, career stuff, parkrun nerdiness — I am open to suggestions.

Drop a comment below, reach out on social media, or [get in touch](/contact). Your feedback helps shape what I write next.

Here’s to a 2027 with more finished things and fewer goals I ignore by February.
