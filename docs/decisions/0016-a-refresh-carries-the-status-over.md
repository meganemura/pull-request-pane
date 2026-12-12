# 0016. A refresh carries each pull request's status over

- Status: accepted
- Date: 2026-12-03

## Context

`refresh` re-collects the entries and replaces `state.entries` wholesale. Its records come from
`gh pr list`, `gh pr view` and `gh issue view` with the fields the pane draws, none of which is a
check status: only the poll's own `gh pr view --json isDraft,mergeable,reviewDecision,statusCheckRollup`
fetches one. So a fresh record for a pull request whose checks the pane was already drawing
arrived with `status` missing, and `checksRowsOf` drew `fetching checks…` again.

Three callers refresh, and two of them are automatic: `turn.complete` after every finished turn,
and the `tool.call` hook after every `Bash` command naming `gh `. The poll runs on its own
60-second schedule, unmoved by either, so each of those refreshes blanked the status for up to a
minute. A session where the model works and runs `gh` is the session where this pane is open, so
in practice the status was absent far more often than it was drawn. The manual refresh was
already sequenced to avoid this (0009), which covered the one path a person asks for and left the
two nobody asks for broken.

## Decision

`withStatusCarriedOver(priorEntries, freshEntries)` gives each fresh entry the status the same
`entryKeyOf` key last carried, and `refresh` runs the fresh entries through it before
`withReviewPreserved`. It is the same move `withReviewPreserved` makes for an entry under review,
narrowed to one field: text refreshes, the status comes from before. A fresh record that already
has a status keeps its own, and a key with nothing before it stays as it came, so a pull request
the pane has never fetched still says `fetching checks…`.

A carried-over status is older than the entry it lands on, by at most one poll period. That is
what the line already claims to be: the last measurement of that pull request's checks, with the
footer's `status <time>` saying when it was taken. The alternative, blanking it, claims less
accurately that nothing is known.

0009's ordering stays. `refresh` now reads `state.entries` to carry the statuses over, so a
status the poll writes between that read and the assignment is still lost; running the two
sequentially, refresh first, is what keeps a manual press from throwing away the status it just
asked for.

## Consequences

The store snapshot keeps the entry list without statuses (`withoutStatus`). `statusAt` is this
session's own and is not persisted, so a status read back in a later session would draw as
current with nothing to say how old it is. Rehydrating exists to keep the entry list from
blinking back to `reading…` after a hot reload, and each session fetches its own statuses.

Caught by a test that drives a finished turn through the real hook (`$.turn.complete`) after the
first poll lands, then reads the drawn tree. Reverting the one call in `refresh` fails it with
`fetching checks…` where it expects `passing`, which is the bug exactly.
