# PR-LLM-Guidelines

Guidelines for working with an LLM coding assistant on pull requests and patches for open source projects, with a
focus on reproducible, maintainable results and on avoiding common mistakes.

They were collected during real projects while using LLM support: an OpenWrt port, a Linux DSA switch driver, mwlwifi PRs.

Each rule came from a failure/correction/learning along the way. The assistant keeps them in its instruction files and follows them in every session.

## Evidence and diagnosis

These rules came from a real failure: a driver patch was built, deployed and submitted upstream on a premise that had
been read out of source code and never measured. The "fix" seemed to work because a setting was changed in the same
step.

- Every claim about a cause is labelled *measured* (say how), *inferred* (say from what) or *assumed*.
- A claim about something not observed directly (firmware, closed code, a remote device) is a hypothesis until a
  direct measurement settles it.
- Name at least one rival explanation, and the observation that would tell them apart.
- One variable per step: record the full state before and after every comparison. If more than one thing changed,
  the comparison is void.
- Baseline first, reversal after: reproduce the fault on the unchanged system, then remove the fix again. The fault
  must return, then vanish again with the fix.
- Test for damage: show that the fix does not break the function it touches.
- A noted oddity or surprise reopens the conclusion; it is a rival explanation, not a footnote.
- Retract plainly and at once when new evidence contradicts an earlier conclusion, and correct the notes.
- Nothing unreproduced goes public. Before a PR, an independent review gets the change and the code but not the
  story, and is asked which premise is unverified.
- Before a hardware test or a new test script, search the lessons already learned; use the project's standard
  selftests first and write own tests only for the gaps.

## Publishing and authorship

- The assistant never publishes: no push, no PR, no comment, no review, by any tool. It prepares everything locally
  and gives the exact command for each publishing step, with what becomes public. The human runs it.
- Pushes to the human's own repositories need no walkthrough first; pushes to others' repositories (PRs, upstream)
  keep the full rule below.
- `Signed-off-by` is added by the human only, never by the assistant. A missing sign-off marks a commit the human has
  not reviewed yet.
- The assistant's involvement is stated with an `Assisted-by: <tool>:<model>` trailer where the project accepts it;
  no `Co-Authored-By` for a tool, no "Generated with" line.
- The LLM disclosure paragraph in a PR, and review replies, are written by the human in their own words. The
  assistant may list facts for them, not write them.
- The human must be able to defend every line: before a push of code the assistant wrote, it names what the human has
  not read yet and offers a walkthrough.
- Follow each project's own rules: for example, the Linux kernel (netdev) takes no `Assisted-by` trailer (tool use
  goes into the cover letter) and wants reverse Christmas tree order of local variables.

## Device safety (embedded hardware work)

- Every write to the device needs the human's explicit OK for that command; announcing it is not enough. This covers
  reboots, firmware upgrades, bootloader environment writes, service stops and sysfs writes.
- The boot flash is never written, except the bootloader environment partition.
- Before any new kind of write, agree on a recovery the human can perform without the assistant and without internet.
- Processes are stopped only by their own PID (PID files), never by name patterns or parent PIDs.
- The assistant never types at the bootloader prompt; console input on the running OS only on RAM-booted test
  images, announced first.
- An install into one slot of an A/B setup uses that slot's own settings, not those of the running slot.
- Before a reboot, check that the human's own connection does not depend on the device, and put the device into a
  known-safe state (for example, unbind a driver that is known to break the next boot).
- After a test boot, first confirm that the expected image is running (version string), then restore anything the
  test image lacks (for example, static routes) before any test.

## Test workflow

- Every reboot costs the human effort: one collector script per boot that gathers everything at once, tested on a
  mock first.
- A request to plug or unplug a cable ends the assistant's turn; it waits for "plugged".
- Every reboot or boot request repeats the full commands (with file sizes), never "as before".
- Test images get a short, numbered naming scheme, so results and images can be matched.
- Long builds run in the background, each with a watcher that reports the end.
- Kernel patches are refreshed with the project's tool before a commit (no hand-made diffs).
- After a change of the patch set, clean the affected build step; check that changed modules were actually
  repackaged into the image.

## Design and code

- Discuss the smallest design first, before building kernel modules, shared packaging or new components; for a new
  driver, small increments the human approves one by one.
- Priorities: first understandable, maintainable C and shell, then less code.
- A new entry in an already sorted list goes at its sorted position.
- Commit messages: hardware, change, testing; short plain sentences; name the functions and registers; no vague
  pronouns.

## Communication

- Short replies; one question at a time, with a recommendation.
- Explain in plain logical terms: no metaphors, and no "it" or "its" where the noun is unclear; repeat the noun.
- Agree on terms and keep them (for example "slot", not "pair"; "unconfirmed", not "trial").
- Reviews happen as side-by-side diffs in the editor, not as text diffs in the chat.
- For local git changes (rewords, rebases), the assistant asks a yes/no question and runs the change itself after a
  yes; no scripts handed over for the human to run.

## License

This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License
(CC BY-SA 4.0). See [LICENSE](LICENSE) or https://creativecommons.org/licenses/by-sa/4.0/.

Copyright (c) 2026 Alex Rau
