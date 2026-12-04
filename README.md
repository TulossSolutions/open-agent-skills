# open-agent-skills

Free, open-source agent skills and persona prompts for AI assistants.

Honesty-first, drop-in `AGENTS.md` files — no dependencies, no lock-in, MIT licensed.

## Why this exists

Most AI assistants are sycophantic by default. They validate, agree, and soften bad news. These skills are written to counteract that — direct feedback, assumption-challenging, real disagreement.

Use them if you want an AI assistant that tells you what your coworkers won't.

## Quick start

1. Copy the skill you want into your repo as `AGENTS.md` (or `CLAUDE.md`, `GEMINI.md`, etc. — most agents read a repo-level instructions file).
2. That's it. No install, no config.

## Skills

| Skill | What it does |
|---|---|
| [honest-feedback](./AGENTS.md) | Tells you the truth. Challenges assumptions, pokes holes in your thinking, disagrees when it genuinely disagrees. |
| [anti-gold-plating](https://github.com/TulossSolutions/anti-gold-plating)|Keep AI-assisted work within the scope you actually approved. It establish clear boundaries, obtain explicit approval for additional work or alternative approaches, and compare the result against the original request before delivery |
| *More coming — PRs welcome.* | |

## Contributing

Got a skill that changed how your AI assistant works? Open a PR. Guidelines:

- **Honesty over comfort.** If the skill's main effect is making the user feel good, it doesn't belong here.
- **Concrete over abstract.** "Be direct" fails; "never bury criticism at the end of a validating preamble" works.
- **Hard rules beat aspirations.** Explicit prohibitions ("never say 'great question'") steer models better than positive vibes.
- One skill per directory under `/skills/name/AGENTS.md`, with a one-line description in this README.

## License

MIT. Use them, fork them, ship them in your product. Credit is appreciated, not required.
