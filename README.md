# Thread Coordinator

**English** · [简体中文](README.zh-CN.md) · [MIT License](LICENSE)

A Codex skill for managing a project across multiple conversations. Keep the plan and acceptance decisions in one coordinator thread. Give each group of related tasks a separate working thread for implementation, troubleshooting, and logs.

When a group finishes, return to the coordinator and type **`Review 01`**. With access to the working thread, the coordinator can check the original evidence without asking you to paste the whole conversation.

## Install

Ask Codex to install the skill from this repository.

```text
Use $skill-installer to install https://github.com/GuYing49/thread-coordinator/tree/main/skills/thread-coordinator
```

<details>
<summary>Manual installation with Git and Bash</summary>

Run this from a directory where you want to keep the repository. The copy step stops if a skill with the same name already exists.

```bash
git clone https://github.com/GuYing49/thread-coordinator.git &&
cd thread-coordinator &&
(
  set -e
  dest="${CODEX_HOME:-$HOME/.codex}/skills/thread-coordinator"
  mkdir -p "$(dirname "$dest")"
  mkdir "$dest"
  cp -R skills/thread-coordinator/. "$dest/"
)
```

You can also copy the [skill folder](skills/thread-coordinator) to `$CODEX_HOME/skills/thread-coordinator`. The default location is `~/.codex/skills/thread-coordinator`. Check that `SKILL.md` sits directly inside that folder.

</details>

## Try it

Start a new Codex conversation in your project and describe a concrete goal. The skill instructions and UI metadata are in Chinese. Request English in your prompt to use it in English.

```text
Use $thread-coordinator in English. Make this thread the coordinator
for adding CSV export to our app. Group related tasks and propose
acceptance checks. Wait for my approval before opening any threads.

Once approved, open one independent thread per group. When I come
back for review, check the evidence. Open the next thread only if
the entire current group passes. Stop before committing or publishing.
```

A possible plan for this example is to check the export format and tests together, then verify the download in the UI. In the first working thread, Codex might attach a sample export and test output. Back in the coordinator, ask it to check that fields containing commas and quotes survive a round trip. If that evidence is missing, the coordinator points you back to the same working thread with a specific follow-up.

## What to say in the coordinator

| Your message | Expected behavior |
| --- | --- |
| `Combine 02 and 03 in one thread.` | Keep both task IDs and their separate acceptance checks. |
| `Review 01.` | Check the evidence and continue if the group passes and you authorized the next handoff. |
| `Review 02–03 only. Stop after reporting.` | Report both results without opening another thread. |
| `Review 02 again after the fix.` | Check the original failure, the new evidence, and any affected dependencies. |
| `Summarize progress and pause.` | List completed work, open questions, and the next step. |

Use your own task IDs. Reviewing one task in a combined group leaves the rest pending. After the last group, the coordinator reports the outcome and waits for your decision on closing the project or stage.

## Requirements and boundaries

- **Thread access.** Automatic handoffs and review depend on the Codex App tools for creating and reading conversations. When those tools are unavailable, the coordinator provides a handoff you can paste and asks only for evidence it cannot access.
- **User control.** You initiate reviews. The skill does not poll in the background. Opening threads needs your authorization. Sending a message to an existing thread needs separate explicit permission.
- **Shared files.** Separate conversations can still edit the same local files. Work proceeds one group at a time by default. Keep changes, commits, and publication within the permissions you granted.
- **Context and privacy.** The coordinator shares the goal, relevant dependencies, constraints, and acceptance checks. Keep secrets out of handoffs and screenshots. Progress stays in the coordinator conversation by default.

## Inspect or contribute

Read the [workflow and handoff template](skills/thread-coordinator/SKILL.md) and the [Codex interface settings](skills/thread-coordinator/agents/openai.yaml). The skill consists of instructions and metadata, with no background service or bundled executable.

When reporting an issue, include a minimal prompt, the expected handoff or review decision, and the actual outcome. Remove private paths, conversation IDs, and credentials.

[MIT License](LICENSE)
