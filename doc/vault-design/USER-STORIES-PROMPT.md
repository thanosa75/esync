# Prompt: write the user stories for Krypton

Status: carried out on 2026-12-28, with the result in [stories/README.md](stories/README.md). Kept for later changes to the stories. Start an agent in the root of this repository and give it the text below the line, or tell it to
"follow `doc/vault-design/USER-STORIES-PROMPT.md`". The agent writes stories only. It writes no application code.

---

## Your task

Write the user stories for Krypton, a password vault that syncs directly between the devices of a group. The design is finished and no
vault code exists. Your stories are the work list for the agents and people who will build it, so each one must be clear to somebody who
has read only that story and the documents it names.

The Mac and Windows apps are built and released first. The iPhone and iPad apps come later (VD-40).

## Read first, in this order

1. `AGENTS.md`: the project rules. Follow them exactly.
2. `doc/vault-design/README.md`: the plan. Section 6 holds the phases and their exit checks.
3. `doc/vault-design/DECISIONS.md`: settled decisions, working defaults, and actions for the owner.
4. `doc/vault-design/REQUIREMENTS.md`: the numbered requirements.
5. `doc/vault-design/GAPS.md`: section 0 gives the state and phase of every gap.
6. `doc/vault-design/SCREENS.md` and `doc/vault-design/WALKTHROUGH.md`: the 54 screens and the processes behind them.
7. For phase 1: `internal/sender/run.go`, `internal/receiver/run.go`, `internal/obs/`, `cli.go`, `.github/workflows/build.yml`, and the parts
   of `doc/ARCHITECTURE.md` that they refer to. Check the file references in `GAPS.md` against the current code.

The approved screen design (VD-42) is the private canvas [Krypton app designs](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea). If you cannot open it, use the screen names and the walkthrough, and say so in your report.

## What to write

| File in `doc/vault-design/stories/` | Content | Detail |
|---|---|---|
| `README.md` | Index of all stories in build order, dependencies, coverage tables, list of questions | Complete |
| `phase-0.md` to `phase-5.md` | One file for each phase up to the Mac and Windows release | Full stories |
| `later.md` | Phases 6 to 8: iPhone and iPad, direct connections, later items | One short paragraph for each theme, no full stories |

Use this form for every full story:

```markdown
### KR-012 Copy a one-time code after the password

**As** a member of a group, **I want** the app to offer the one-time code after I copy a password, **so that** I can sign in without searching again.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-11, SEC-V11. Screens: 2.3. Gaps: none
- Depends on: KR-009, KR-010
- Owner action needed: none

**Accepted when**
1. Given an entry with a one-time code, when the user chooses Copy Password, then the confirmation offers Copy Code for 30 seconds.
2. Given an entry without a code, when the user chooses Copy Password, then no code is offered.
3. Given a copied code, when the set time has passed, then the clipboard no longer holds it.

**Checked by:** an automated test of the vault core, and a manual check on each system.

**Not included:** automatic pasting.
```

The example shows the form. Replace its numbers and check its content against the documents before you use it.

## Rules for the stories

1. **One story, one reviewable change.** It should fit in one pull request with its tests. Split a story that needs more than about seven acceptance criteria.
2. **Two kinds.** A *user* story gives a person something they can see or do. A *technical* story gives another part of the system, a developer or
   the owner something they need, such as a library call, a trial or a build machine. Name the real beneficiary. Do not present technical work as a wish of an end user.
3. **Each criterion can fail.** State the starting situation, the action and the observable result. Avoid words such as "fast", "secure" or "easy" without a measure from the documents.
4. **Include the failures.** Cover the wrong code, expired code, lost connection, wrong clock, locked group, removed device and full disk where they apply.
5. **Order by risk and dependency.** The phase order is fixed. Within phase 4, build a narrow working path first: create a group, add a password,
   lock, unlock and see it again, on both systems. Then add a second device, and after that the other screens.
6. **Specifications come before code.** Phases 2 and 3 each start with a story that produces the written specification (message formats, key schedule,
   test vectors) for review. Stories that implement it depend on that review.
7. **Mac and Windows are equal.** Use one story when the behaviour is the same, with a check on each system. Write separate stories only for system-specific parts, such as
   the key store, Touch ID, Windows Hello, clipboard options, signing and installers.
8. **Prepare for iPhone only where the documents require it,** such as compiling the core for iOS in CI (PLT-08). Add nothing else for iOS in phases 0 to 5.
9. **Trials end with a recorded answer.** A phase 0 story is complete when its result is written in `DECISIONS.md`, including a negative result.
10. **Stay within the documents.** Do not add features. Do not change a requirement or a settled decision. Working defaults (`DECISIONS.md`, sections 1 and 3) may be used
    as they are; name the default in the story when a different choice by the owner would change it.
11. **Do not invent estimates, dates or names of people.** Use only made-up names and `example.com` addresses in examples.
12. **Accepted limits need words on screen.** For each gap marked "Accepted limit" with a phase, a story states where the user is told about it.

## How to work

1. Read the documents. List contradictions, missing rules and requirements that cannot be tested.
2. Draft the index: number, title, phase, kind, dependencies. Check the order before writing details.
3. Write the phase files in order. Number the stories KR-001 onwards without gaps.
4. Fill in the coverage tables in `stories/README.md`:
   - every requirement in `REQUIREMENTS.md`, with its stories, or "later" with the phase;
   - every gap in `GAPS.md`, with its stories, "later", or "no work" for a limit that needs none;
   - every screen in `SCREENS.md`, with its stories for Mac and Windows;
   - every part of each exit check in phases 0 to 5, with the story that demonstrates it.
5. Run the checks below and correct what they find.

If something is unclear, choose the reading that fits the documents best, write the story, and record the question with your assumption in `stories/README.md`.
Stop and ask only if a settled decision contradicts another one.

## Checks before you finish

- Run this script from `doc/vault-design`. It must print only empty sets.

  ```python
  import glob, re
  ids = r"(?:LIB|VLT|SYN|NET|PLT|GAP)-\d+|SEC-V\d+"
  read = lambda p: open(p, encoding="utf-8").read()
  need = set(re.findall(rf"^\| ({ids}) \|", read("REQUIREMENTS.md") + read("GAPS.md"), re.M))
  screens = set(re.findall(r"^\| (\d+\.\d+) \|", read("SCREENS.md"), re.M))
  index = read("stories/README.md")
  body = "".join(read(p) for p in glob.glob("stories/phase-*.md"))
  made = re.findall(r"^### (KR-\d+)", body, re.M)
  print("not in coverage tables:", need - set(re.findall(rf"^\| ({ids}) \|", index, re.M)))
  print("screens not covered:", screens - set(re.findall(r"^\| (\d+\.\d+) \|", index, re.M)))
  print("unknown requirement or gap:", set(re.findall(ids, body)) - need)
  print("duplicate stories:", {k for k in made if made.count(k) > 1})
  print("unknown stories:", set(re.findall(r"KR-\d+", body + index)) - set(made))
  print("not in index:", set(made) - set(re.findall(r"KR-\d+", index)))
  ```

- No story depends on a story of a later phase, and no dependencies form a circle.
- Every story has at least one failure case, or says why none applies.
- Read ten stories as if you had to build them. Rewrite any that needs a question answered first.

## Finish

Add one line under `Added` in the `[Unreleased]` section of `CHANGELOG.md`. Commit the stories on a branch other than `main`, with the message
`docs: Krypton user stories for the Mac and Windows release`. Do not push, open a pull request or create issues on GitHub unless the owner asks.

Report the number of stories for each phase, the questions with your assumptions, the owner actions needed first, and the first three stories to build.
