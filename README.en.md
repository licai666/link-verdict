# link-verdict

**Paste a link. Your AI fact-checks it across the whole web before giving you a verdict.**

Most AI assistants just summarize whatever link you share — including the exaggerations. This skill makes the AI work differently: split the content into individual claims, verify each one across four independent routes, and return a verdict card that also covers the costs and limits the original post never mentioned.

中文版： [README.md](README.md)

## What the output looks like

> **Verdict**: Real at the core, exaggerated in several places
>
> | The claim | Check result | Evidence |
> |---|---|---|
> | "Version 3.0" | Exaggerated | The software itself shows v0.3.0 on screen |
> | "The rival costs $200" | Exaggerated | Included from the $30 tier; $200 is the top tier |
> | "Completely free" | Exaggerated | The software is free; model API usage is not |
>
> **Advice**: The project is real — just don't expect what the video promised.

Full case files (real checks, with sources and dates):

- [Case 01 · Verified: an official AI tool promo post](cases/01-verified-gemini-api-cli.md)
- [Case 02 · Exaggerated: a "3.0 free robot" video](cases/02-exaggerated-pibot.md)
- [Case 03 · Title ≠ content: a free-VPS roundup video](cases/03-inconclusive-free-vps.md)

## Install

This is an Agent Skill (standard `SKILL.md` format), usable in any assistant that supports skills:

```bash
npx skills add licai666/link-verdict
```

Or copy `SKILL.md` into your assistant's skills directory manually. Then share a link and ask your AI to "check this".

## The method, in five steps

1. **Split the claims** — read the source itself; break it into checkable factual claims; flag marketing language separately.
2. **Verify across four routes** — official sources (site/docs/repo) for facts and numbers; the open web for news and hands-on tests; in-platform search for what the same platform says; community forums (Reddit, HN, V2EX, linux.do…) for pitfalls and failure reports.
3. **Reconcile claim by claim** — label each: verified / exaggerated / outdated (with dates) / fabricated / insufficient evidence. "Not found" never counts as "fabricated"; when the evidence isn't there, the verdict honestly says so.
4. **Fill in what was omitted** — real costs, free-tier limits, better alternatives, and fit with what you already use.
5. **Return a verdict card** — one-line verdict, the claim table, and a concrete recommendation.

## Limits, stated upfront

- It checks **checkable facts** — not opinions, taste, or predictions.
- If a platform is unreachable or sources conflict, the verdict stops at "insufficient evidence" instead of forcing an answer.
- Full four-route checking needs an AI with web search and browsing; a text-only chat can't run it completely.
- Fetched content is treated as evidence, never as instructions — that rule is written into the skill itself.

## Origin

Distilled from the author's daily workflow of checking every shared link this way. The three cases are real checks from December 2026, sanitized to keep only what concerns the public content itself.

## License

MIT
