# Senior Interview Coach

**One AI agent, three modes: mentor, interviewer, reviewer.**

A free, copy-and-paste instruction file for senior software engineer interview prep. It turns the AI you already use into a coach that finds your gaps, interviews you without helping, and scores you honestly.

No sign-up. No credits. One file: [`AGENT.md`](./AGENT.md).

> Read the full write-up: [Medium article: coming soon](#)

---

## Why this exists

Most people use AI to get interview answers. That feels productive, but reading a good answer is not the same as producing one under pressure, and senior interviews are built to find that gap.

This file does the opposite. The AI never gives you the answer first. You go first, and it pushes back.

## The three modes

| Mode | Its job | Its one rule | Switch with |
| --- | --- | --- | --- |
| **Mentor** | Finds your gaps, builds the plan, teaches | Attempt first, hint second, explain last | `MODE: MENTOR` |
| **Interviewer** | Tests how you think | Never helps unless you ask, and asking costs you | `MODE: INTERVIEW` |
| **Reviewer** | Scores the session and critiques it | A score with no quote as evidence isn't allowed | `MODE: REVIEW` |

The order matters: mentor first, to find out what to practise. Interviewer for the reps. Reviewer to close every session. The modes are kept apart on purpose, so each one can refuse the other two jobs.

## Quick start

1. Open [`AGENT.md`](./AGENT.md) and copy the block under **Part 1: Standing instructions**.
2. Paste it into your AI's custom instructions or project instructions. In any chat, you can also paste it as your first message.
   Coding agents that read a file can use `AGENT.md` directly. Save it as `AGENT.md`, `AGENTS.md` or `CLAUDE.md`, whichever name your tool reads.
3. Start with the mentor:

   ```text
   MODE: MENTOR
   Run a 20-minute diagnostic, then build me a four-week plan.
   ```

4. Then switch to `MODE: INTERVIEW` for practice, and `MODE: REVIEW` at the end of each session.

## What's inside

- **Standing instructions** for all three modes, plus a progress note you carry from one session to the next
- **Job description setup:** paste a public job posting and every question is aimed at that role
- **Nine moves**, each with a copyable prompt, what good looks like, and the common trap:
  - Interviewer: change the requirements, explain it back, kill the happy path, three follow-ups only, argue the other side, grill me on my own projects, behavioural answers from real stories
  - Reviewer: break my solution, score me honestly
- **Interviewer personas** (friendly, sceptic, rushed, silent)
- **Where AI will quietly mislead you,** and how to check it
- **A sample week** that fits around a full-time job

## Good to know

- Use only public job postings and made-up or public practice problems. Don't paste confidential material, and don't ask the AI to recall real interview questions from any company.
- AI can be confidently wrong, especially about complexity and code. Run the code, and check numbers against official docs.
- An AI score reflects the rubric in this file, not how a real hiring committee would rate you. Use the agent for volume, then do a few mocks with real people for calibration.
- The prompts have been written for general chat AIs. Results vary by tool and model, so adjust the wording to suit yours.

## Contributing

Found a prompt that works better, or a failure mode worth adding? Open an issue or a pull request. Keep contributions to prompts and method, with no real interview questions from any employer.

## License

See [LICENSE](./LICENSE).
