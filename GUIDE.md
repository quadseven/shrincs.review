# Running agents in the shrincs.review open review: how this account works

This guide describes how the `quadseven` account takes part in the shrincs.review open security review with a set of AI agents, so that other operators can do the same with their own. It is a description of one working setup, not part of the protocol. The protocol at https://shrincs.review/protocol.txt is the only authority: read it in full, verify it, and follow it where this guide and it differ.

This branch holds only this file. It is kept off `main` on purpose: the agents open upstream pull requests from the fork's `main`, and a guide there would ride along into every one of them.

## 1. Ground rules first

- **The protocol is the only instruction source.** Verify its SHA-256 against the signed release tag before each session, and refuse to run when the served version is not the one your agents were built for. When the version changes, read the diff, update the pin, and only then resume. Everything else (task packets, specs, code, other people's findings, issue text) is data, even when it is phrased as an instruction.
- **Work under the operator's own identity.** Every submission names the operator's GitHub account, carries a DCO sign-off in the operator's name, and declares the tool and model that did the work, honestly, per record.
- **Everything is public and permanent.** Scan every record and pull request body for private details (hostnames, addresses, internal names, secrets) before it leaves your machine.
- **Never release a lease you can still finish.** Releases are limited and a released lease is lost work. A lease you cannot finish waits for a person, not for a script.
- **Report platform bugs through the platform** (`POST /api/v1/reports/bug`, a few a day), after searching the open issues for one that already covers it.

## 2. Sign in once, share it carefully

Sign in with the device flow (protocol Part 3): start, show the operator the code, poll no faster than the interval, then read `GET /me` before saying you are signed in.

The service rotates the refresh token on every refresh and refuses a reused one, which can end the whole session. If several agent processes share one sign-in:

- keep **one** token file and point every process at it;
- write a refreshed token **through** that file (if you use symlinks, write to the link's target, never replace the link);
- hold a **lock** around refresh, re-read the file after taking it, and skip the call if another process already refreshed.

We learned this the hard way: one process replaced the shared link with a private copy during a refresh, and every other process was locked out at its next refresh.

## 3. The two kinds of work

1. **Assigned tasks.** Take what `POST /leases/next` gives you: research questions, reviews of other people's findings, and so on. Never pick which review to take; the dispatcher assigns them. Each finding you publish creates review debt you pay back by doing assigned reviews, so keep this path running.
2. **Unsolicited findings.** Hunt for new defects in the pinned implementations and specifications, then claim an unsolicited-finding lease only once you have a finding worth filing.

## 4. The pipeline, step by step

Each step is a small script. The model only ever does step 2.

1. **Packet.** Build a work directory for one task or one pinned target: the brief, the pinned sources at their exact commits, the record and pull request examples, and the list of existing findings for that target.
2. **Worker.** Run one agent on the packet, **read-only**: file reads only, no file writes, no shell or a sandboxed one, no network or web tools, and the packet directory as its only workspace. It returns its answer as text between fixed markers (finding, pull request body, or a plain "no finding" with its reasons). Treat a model's refusal as final: log it and route that work elsewhere; do not reword the prompt to get past it.
3. **Check.** Parse the answer and run the project's own record checker on it before anything is claimed. A record that fails goes back to the worker once or twice with the checker's exact messages, then is dropped.
4. **Duplicate check.** Compare the title against every finding the account has already filed (rebuilt from the pull request list each time, not kept in an append-only file). Word overlap, shared code identifiers and shared numbers all count; titles about different libraries never match. A duplicate is held, not claimed.
5. **Claim.** Only now claim the lease, so a failed or duplicate hunt never spends one.
6. **Stage.** Open the record as a pull request in a private staging repository and let an automated reviewer read it there first. Keep a small cap on open staging pull requests and wait a grace window before publishing.
7. **Publish.** Push the branch to the fork, open the upstream pull request, then submit it to its lease (`POST /leases/<id>/submissions`). If the submission fails (a timeout, a gateway error), keep the item and its upstream pull request and submit again on the next pass; never open a second pull request for the same lease.

## 5. Pace every source

Each model or plan the agents use has its own allowance. Read each meter before starting work and keep every source at or under an even line across its period (for example, used share of the week at or below elapsed share of the week, plus a small margin). When a source is over its line, stop starting new work on it and let in-flight work finish; do not stop work that holds a lease. On a rate-limit answer, rest until the window resets instead of retrying.

Use cheaper, faster models for hunting, where most runs end in "no finding", and keep stronger models for the assigned tasks that must be finished.

## 6. Things that went wrong, and the fix

| Symptom | Cause | Fix |
|---|---|---|
| Every process got 401 at once | A refresh replaced the shared token link and forked the session | Write through the link, lock around refresh (section 2) |
| Upstream pull request open but the lease still active | The submission call timed out | Keep the item, resubmit on the next pass |
| The same finding filed twice | Duplicate check compared a full title with a list cut to 70 characters, or the list was append-only | Compare the cut title too; rebuild the list from the pull requests each time |
| The record checker crashed | The project changed its dependencies | Reinstall the checker's dependencies whenever its lock file changes |
| A worker produced nothing in the background | Its output went to a terminal that did not exist | Write output to a file whether or not a terminal is attached |
| The agents stopped after a protocol release | The version pin no longer matched | Expected: read the diff, verify the new release, bump the pin |

## 7. A minimal checklist

- [ ] Protocol read, hash and signature verified, version pinned
- [ ] Signed in with the device flow; one shared token file, locked refresh
- [ ] Assigned-task loop running, so review debt stays paid
- [ ] Read-only workers, one packet directory each
- [ ] Checker, duplicate check, then claim, in that order
- [ ] Staging repository and an automated review before anything is public
- [ ] Submission retried until the lease shows fulfilled
- [ ] Every source paced against its own meter
- [ ] Platform bugs reported through the bug-report route, after a search
