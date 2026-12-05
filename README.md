### Hi, I'm Pu (Grey D. here on GitHub) 👋

I lead product, design, marketing, partnerships and business development for consumer apps and client software in Vietnam and Korea.

I'm not an engineer by training. AI agents close that gap: they write the code, and I build the system around them so their work can be trusted, shipped and handed over to a team.

**Products**

- **[TonTV](https://tontv.io)**: video streaming on Telegram, with Korean series and films licensed from content partners.
- **[Picklebally](https://apps.apple.com/us/app/picklebally/id6812956869)**: a pickleball app, live on the App Store since November 2026.
- **Client work**: business software for companies in Korea.

Most of this code lives in private company repositories. What I can share is below.

**The crew**

Coordinated from T3 Code, each agent picked for the job it does best:

- **Claude Code** plans, coordinates the other agents and reviews their pull requests.
- **Antigravity** (Gemini) builds, and plays the adversarial reviewer that tries to break each change.
- **Grok Build** runs as my GitHub **Dev Lead** through Grok Bot (more below).
- **Codex**, **OpenCode**, **Muse Code** and **Devin** take second opinions, bulk work on cheaper models, and jobs that suit them.

**How I keep agent work trustworthy**

- **Review until satisfied.** Every pull request goes to a reviewer model that re-reviews until it approves, plus an adversarial model trying to break it. A proven finding blocks the merge.
- **Evidence, not claims.** "Done" means checked on the real thing: screenshots of the real output, pixel diffs against the design reference, a reproduction before any fix. Passing tests alone is not proof.
- **Evals before decisions.** A fast judge checks every decision document against the files it cites. Copy, images and pages like this one get a best-of-N draft and an objection pass from the eyes of their real audience.
- **Grounded writing.** Partner mail and meeting notes are written from a ledger of quotes, and a script proves every sentence traces back to a source.
- **Scripts over memory.** Anything recurring becomes a script or a scheduled job: reminders, inbox sweeps, disk guards, model updates.
- **One owner per job.** One agent per task and one thread per stream of work, so nothing runs twice and nothing gets lost.
- **Clear lines.** Decisions are written down. Publishing, spending and production changes wait for my approval.

**Working with Grok**

- **Grok Bot as Dev Lead, since October 2026.** It takes scoped GitHub issues, runs Grok Build cloud agents and opens pull requests: about 100 so far, including TonTV's content desk and Telegram channel bot. Hardest lesson: one brief that said "in parallel" fanned out into dozens of cloud agents and used most of a week's usage in under two days, so now every task gets exactly one agent. → [the pattern](https://github.com/zPu2210/grok-content-ops/tree/main/dev-lead)
- **Content tools for TonTV**: subtitle translation into Vietnamese, Korean, English, Chinese and Japanese with timings kept; poster titles, taglines and key-art prompts per market; and drafts that help our team write to partners in their language on WeChat, WhatsApp, LINE and KakaoTalk. → [grok-content-ops](https://github.com/zPu2210/grok-content-ops)
- **Next**: video editing with Grok Bot, and voice for simple calls in a partner's language, always introduced as an assistant.

**Also here**: [TonyCallsBridge](https://github.com/zPu2210/TonyCallsBridge), a clean-room Objective-C++ bridge that lets a Swift app on iOS use Telegram's open-source voice-call library.

**Contact**: [@PuHungphu](https://x.com/PuHungphu) on X.
