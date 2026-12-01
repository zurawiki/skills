---
name: thread-closeout
description: Audit an agent thread before closing or handing it off. Use to find unfinished work, uncommitted or unpushed changes, PR blockers, duplicate work across agents, and who last touched a PR.
---

# Thread closeout

Inspect this conversation, the current checkout if available, and relevant branches, PRs, and issues. Use current remote state where you can, not just the last status reported in the thread. This is a read-only audit: don't edit, push, merge, close, post, or start new work.

- List only unfinished or unverified work. Include uncommitted or unpushed changes, open review or CI blockers, and any promised follow-up. Give each item a link or branch, the next action, and who needs to take it. If another PR or thread supersedes this work, link it and say what, if anything, still needs to carry over.
- For each relevant PR, compare this thread's known commits with the current PR head and activity. Say who made the latest code change and when (short SHA and date), and who last acted on the PR if different. Flag verified overlap with another person, agent, or thread and link the evidence. A GitHub account or bot name alone does not identify a session; say what you could not verify rather than guessing or assuming no overlap.
- End with exactly one recommendation: **Close this thread** (no unique work remains), **Hand off** (name the destination and what to carry over), or **Keep open** (name the remaining work or blocker). An open PR alone isn't a reason to keep a thread open if the remaining work is tracked and owned elsewhere.

Keep it short.
