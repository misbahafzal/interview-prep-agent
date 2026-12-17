# Senior Interview Coach

**One AI agent, three modes: mentor, interviewer, reviewer.**

A free, copy-and-paste instruction file for senior software engineer interview prep. It turns the AI you already use into a coach that finds your gaps, interviews you without helping, and scores you honestly.

No sign-up. No credits. One file: [`AGENT.md`](./AGENT.md).

> Read the full write-up: [Medium article](https://medium.com/lets-code-future/my-3-mode-ai-agent-system-for-interview-prep-plus-the-exact-file-i-use-a7af8d5e79f0)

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

1. Copy the whole of [`AGENT.md`](./AGENT.md).
2. Paste it into your AI's custom instructions or project instructions. In any chat, you can also paste it as your first message.
   Coding agents that read a file can use it directly. Save it as `AGENT.md`, `AGENTS.md` or `CLAUDE.md`, whichever name your tool reads.
3. Start a session with commands:

   ```text
   SETUP: JOB DESCRIPTION
   START: DIAGNOSTIC
   MODE: INTERVIEW
   MOVE: CHANGE REQUIREMENTS
   MODE: REVIEW
   ```

4. At the end of each session, copy the progress note it writes, and paste it with `RESUME` next time.

## What's inside

`AGENT.md` holds instructions only, written for the AI to follow:

- **Rules** that apply in every mode
- **Three modes:** mentor, interviewer, reviewer
- **Setup commands:** job description, diagnostic, resume from a progress note
- **Nine moves** you trigger by name:
  - Interviewer: change requirements, explain it back, kill the happy path, three follow-ups, argue the other side, grill my project, behavioural stories
  - Reviewer: break my solution, score me
- **Four interviewer personas:** friendly, sceptic, rushed, silent
- **A progress note** format to carry between sessions

The reasoning, examples and a sample weekly plan are in the article.

## Good to know

- Use only public job postings and made-up or public practice problems. Don't paste confidential material, and don't ask the AI to recall real interview questions from any company.
- AI can be confidently wrong, especially about complexity and code. Run the code, and check numbers against official docs.
- An AI score reflects the rubric in this file, not how a real hiring committee would rate you. Use the agent for volume, then do a few mocks with real people for calibration.
- The instructions are written for general chat AIs. Results vary by tool and model, so adjust the wording to suit yours.

## Contributing

Found a prompt that works better, or a failure mode worth adding? Open an issue or a pull request. Keep contributions to prompts and method, with no real interview questions from any employer.

## License

See [LICENSE](./LICENSE).
