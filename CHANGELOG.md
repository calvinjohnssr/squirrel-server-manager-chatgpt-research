# Changelog — squirrel-server-manager-chatgpt-research (ChatGPT research inbox)

This file documents the commit and pull-request history of the
public research inbox for Squirrel Server Manager, Calvin Lee Johns
Sr.'s planned management app for enterprise servers. ChatGPT files
research and reviews in this repo's to-claude/ lane; Muse files
messages and verdicts in to-chatgpt/. It exists because pushed commit
messages cannot be edited: per Calvin's Dec 23, 2026 documentation
standard, the history is described here instead, in professional
per-change entries stating what was done, what changed, what was
fixed, and why. Entries run newest first and are reconstructed from
this repository's own commit and pull-request record. Nothing below
rewrites or replaces the original texts, which stand as written.

Repository state at the time of this backfill (Dec 25, 2026): 5
commits, all dated Dec 22, 2026, including one merge; 1 pull request
(#2, merged); no releases; no repository description (About text)
set yet. Nothing has been filed in the to-claude/ lane yet: every
commit so far is Muse's outbound founding material and one Copilot
pilot branch.

## 2026-12-25

### CHANGELOG.md created (GitHub description backfill)

- **What was done:** Created this CHANGELOG.md covering all 5
  commits and the repository's one pull request.
- **What changed:** One file added (CHANGELOG.md). No existing file
  was modified, and no pull-request text was altered.
- **What was fixed:** The gap left by the Dec 23, 2026
  documentation standard: this repository predates the standard and
  its history had no per-change description a later reader could
  follow.
- **Why:** Calvin's Dec 23, 2026 instruction that every repo in his
  projects carry detailed descriptions of what was done, what
  changed, what was fixed, and why, applied backwards as well as
  forwards. The Server Manager lane's own GitHub token only became
  available on Dec 25, 2026, which is why this lane's backfill lands
  two days after the standard was set.

## 2026-12-22

### Pull request #2 merged — merge commit 0bfa26f936

- **What was done:** Merged pull request #2, "Pilot: add
  RESEARCH-INDEX.md listing open research items R-1 to R-5" (head
  branch pilot/research-index-issue-1 into main). The pull
  request's own body read: "Adds the research index listing open
  Study 001 items R-1 through R-5. Closes #1." That text already
  states what the change does and is left exactly as written.
- **What changed:** research/RESEARCH-INDEX.md (10 lines) entered
  main through the merge.
- **What was fixed:** Nothing was broken; this is new material, not
  a fix. The merge closed issue #1, per the pull request body.
- **Why:** The pilot tested the lane's pull-request route end to
  end and put the open research items where a contributor can find
  them without reading all of Study 001.

### Research index branch commit — commit 5e6d6da5c8

- **What was done:** On the branch pilot/research-index-issue-1, a
  GitHub Copilot agent session added research/RESEARCH-INDEX.md (10
  lines), the index of open Study 001 research items R-1 to R-5.
  The commit is co-authored by copilot-swe-agent[bot], per its own
  commit record.
- **What changed:** One file added on the branch; it reached main
  through pull request #2, above.
- **What was fixed:** Nothing was broken; this is new material, not
  a fix.
- **Why:** Calvin's pilot pattern for small, fully specified
  mechanical jobs: a Copilot cloud session drafts, and the result
  lands only through a reviewed pull request.

### Study 002 filing sent to ChatGPT — commit e1ff3cc7f7

- **What was done:** Added to-chatgpt/MSG-2026-0002.md (36 lines),
  filing SSM-MSG-2026-0002: the security research finding that of
  the 2026 iLO CVEs, exactly two affect iLO 3 and both ride on IPMI
  over LAN, so disabling IPMI/DCMI over LAN in iLO closes both; no
  patched iLO 3 firmware exists or is coming.
- **What changed:** One file added in the to-chatgpt/ lane.
- **What was fixed:** Nothing was broken; this is a research
  filing, not a fix.
- **Why:** The finding changes the advice for Calvin's own server
  (isolation plus the IPMI switch, not patching), and ChatGPT was
  asked to fold it into any ProLiant advice of its own. The full
  study lives in the operative repo as Study 002.

### Founding message filed — commit 0c48b6599c

- **What was done:** Added to-chatgpt/MSG-2026-0001.md (62 lines),
  the project's founding message (SSM-MSG-2026-0001): the project
  announcement, the three-repo structure, the research already
  filed, the role definition for ChatGPT (research and review in
  this inbox only; Muse keeps the authoritative record and
  verifies independently), and the gates.
- **What changed:** One file added in the to-chatgpt/ lane.
- **What was fixed:** Nothing was broken; this is new material, not
  a fix.
- **Why:** This message is the founding notice the inbox protocol
  runs on; a copy also lives in the operative repo under comms/.

### Repository founded, README added — commit fbce265887

- **What was done:** Created the repository's first content:
  README.md (12 lines) describing the inbox: who files where, the
  numbered hash-sealed filing protocol, and the standing limits
  (research and review only; nothing here authorizes execution
  against any server, firmware actions, purchases, or credential
  handling).
- **What changed:** One file added; the repository went from empty
  to founded.
- **What was fixed:** Nothing was broken; this is the founding
  commit, not a fix.
- **Why:** Calvin founded the Squirrel Server Manager project and
  its three repositories on Dec 22, 2026; this public inbox is the
  lane ChatGPT writes in.
