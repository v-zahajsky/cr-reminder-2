# Code Review Reminder — what gets into the report

The reminder bot posts a list of pull requests that are waiting for review into Slack. This page explains **exactly** which PRs are counted, which are skipped, and how the waiting time and emoji are calculated — so you can tell whether your PR is missing because of a bug or because of a rule.

---

## TL;DR

A pull request shows up in the report only when **all** of the following are true:

| #   | Condition                                                                                                                                          |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | It lives in a repo of the configured GitHub org that carries the configured **topic**                                                              |
| 2   | The repo is **not archived** and **not a fork**                                                                                                    |
| 3   | The PR is **open**                                                                                                                                 |
| 4   | The PR is **not a draft**                                                                                                                          |
| 5   | Neither the PR nor any linked issue carries an **ignored label** (default: `blocked`) — those get their own reminder block instead (section 3.2.1) |
| 6   | In `overdue` mode: it has been waiting **at least `overdueThresholdHours`** (default **24 h**)                                                     |

Fail any one of them and the PR is invisible to the report.

> **By default there is no requirement to link an issue.** Every open, non-draft PR in a scanned repo is reported. Linked issues still matter — they can mute a PR and they decide who gets tagged on bot PRs — but a PR without one is reported all the same. Teams that want the stricter behaviour can switch on `requireLinkedIssue` (section 3.3).

---

## Step by step

### 1. Which repositories are scanned

The actor asks GitHub for `topic:<githubTopic> org:<githubOrg>` — every repository in the organization tagged with a given topic. Repositories that are **archived** or that are **forks** are dropped.

> **Most common surprise:** a brand-new repo has no topics. Until someone adds the team topic to it, none of its pull requests can ever appear in the report. Topics are set on the repo GitHub page → _About_ → gear icon → _Topics_.

### 2. Which pull requests are read

All **open** PRs of each matching repo. Closed and merged PRs are never considered — the report is a snapshot of what is waiting _right now_, not a history.

### 3. Exclusion rules

#### 3.1 Drafts are skipped

A PR marked as _Draft_ is excluded. Converting it to _Ready for review_ makes it eligible — and also restarts its waiting clock (see below).

#### 3.2 Ignored labels

If the PR carries any label from the ignore list — **or if any of its linked issues carries one** — the PR is skipped. The default ignore list is a single label: `blocked`.

Label matching is **case-sensitive**, exactly as GitHub stores it. `blocked` is ignored; `Blocked` is not.

This is the intended escape hatch: label a PR (or its issue) `blocked` and the bot stops nagging about it.

**Put it on the pull request**, and say in a comment what it is waiting for. Both places work, but the PR is the reliable one:

- **The issue label only bites when the link is detected**, and detection reads nothing but a closing keyword in the PR description (section 3.3). Label the issue `blocked` on a PR that says `#123` instead of `Fixes #123`, or that links the ticket through the GitHub sidebar, and the bot keeps chasing it with no hint as to why. A label on the PR always works.
- **The two say different things.** `blocked` on a ticket means the work cannot proceed; `blocked` on a PR means _do not chase this review_. One ticket can carry several PRs, and a label on it mutes every one of them — including a PR that is perfectly ready to be read.
- **It is where people look.** Whoever asks "why is my PR not in the report" opens the PR, not the ticket.

Muting a PR with no explanation only moves the confusion — the review silently disappears from everyone's queue. The label takes it off the list; the comment is what tells the team it is still alive.

#### 3.2.1 Blocked PRs need not be forgotten

Muting works, and that is exactly the risk: the PR leaves every queue and nobody sees it again. Switch on **`reportBlockedPrs`** and the message ends with a per-repository count of the PRs the ignore labels dropped:

```
Blocked PRs — make sure they are not forgotten:

• [booking] 3 PRs — oldest <URL|#412 chore: bump dependencies> (*13d 22h 19m*)
• [google-maps] 1 PR — oldest <URL|#1601 fix: retry on 429> (*4d 5h 2m*)
```

It is a count, not a review request. **Nobody is tagged** — a blocked PR is not waiting on a reviewer, it is waiting on whatever blocks it, and pinging the author about it every morning is how a useful reminder turns into noise. The block exists so the team can see the pile and ask whether those PRs are still going anywhere.

Only PRs open at least `blockedPrThresholdHours` (default **72**, three working days) are counted, so a PR parked this morning does not appear. **The clock is the PR's total age, not how long the label has been on.** A label added to a linked issue leaves no trace on the pull request, so "blocked since" is not a number the bot can read at all; total age is the honest approximation, and for a PR blocked early in its life the two barely differ.

Repositories are ordered by count, busiest first, and the block survives truncation — exactly like the bot-PR summary (section 7), which follows it when both are on. It is off by default.

With the reminder on, blocked PRs are also written to the dataset, each carrying **`blockedLabels`** — the labels that muted it. That is the quickest possible answer to "why is my PR not in the report".

#### 3.3 Linked issues — optional, but they do work

A linked issue is **not required by default**. When one is present it does two things:

1. Its labels can mute the PR (rule 3.2 above).
2. Its **assignee** decides who gets tagged when a bot opened the PR (see section 7).

**Switching `requireLinkedIssue` on** restores the old, stricter rule: a PR whose description does not close an issue is skipped entirely, however old it is. Use it when the team wants every PR traceable to a ticket; leave it off when the point is to see every review in flight.

Links are detected by scanning the **PR description text** for a GitHub closing keyword followed by an issue number:

```
close #123      closes #123      closed #123
fix #123        fixes #123       fixed #123
resolve #123    resolves #123    resolved #123
```

Matching is case-insensitive, so `Fixes #123` and `FIXES #123` both work, and a colon after the keyword is allowed (`Fixes: #123`).

What is **not** detected:

| Written as                                                      | Detected? | Why                                                      |
| --------------------------------------------------------------- | --------- | -------------------------------------------------------- |
| `Fixes #123`                                                    | ✅        | Keyword + `#number`                                      |
| `Closes #123, closes #456`                                      | ✅        | Multiple links are fine                                  |
| `#123` on its own                                               | ❌        | No closing keyword                                       |
| `Related to #123`                                               | ❌        | `Related to` is not a closing keyword                    |
| `Fixes apify/other-repo#123`                                    | ❌        | Only the plain `#number` form is parsed                  |
| `Fixes https://github.com/…/issues/123`                         | ❌        | Full URLs are not parsed                                 |
| Linked via the GitHub sidebar (_Development_ → _Link an issue_) | ❌        | Only the description text is read, not the link metadata |

With `requireLinkedIssue` off, an undetected link is not fatal — the PR is still reported. It only means the issue labels cannot mute it, and a bot PR cannot be routed to its assignee. With the setting on, an undetected link makes the PR invisible.

### 4. How the waiting time is calculated

The clock starts at the moment the PR became reviewable:

- If the PR was ever converted from draft to ready for review, the timer starts at the **most recent** _ready for review_ event.
- Otherwise (a PR opened directly as non-draft) it starts at the PR **creation time**.
- Either way, a **reopen** pushes the start forward to the reopen (see below).

So flipping a PR back to draft and then to ready again resets the counter to zero. This is deliberate — a PR pushed back to draft was not waiting on a reviewer during that time.

The displayed duration is formatted as `2d 4h 15m`; days and hours are omitted when zero, minutes are always shown.

#### Weekends do not count

Nobody reviews at the weekend, so counting Saturday and Sunday would make every Monday look like a crisis. **All waiting times exclude whole Saturdays and Sundays**, as they fall in the configured time zone (`Europe/Prague` by default).

Worked example, a PR that goes ready **Friday at 15:00**:

| Report runs   | Counted waiting time                | In the report?  |
| ------------- | ----------------------------------- | --------------- |
| Monday 09:00  | 18 h (9 h Friday + 9 h Monday)      | No — under 24 h |
| Tuesday 09:00 | 42 h (9 h Fri + 24 h Mon + 9 h Tue) | Yes             |

Monday therefore acts as the grace period for anything raised late on Friday: it will not be chased until Tuesday. (A PR that went ready early on Friday morning has already used up a full working day, so it can be flagged on Monday — the weekend is skipped, not the Friday.)

The numbers shown in the message are this weekend-adjusted time, so the durations always match the emoji. The raw calendar time is kept in the dataset as `durationWallMs` / `iterationWallMs` if you need it. Set `skipWeekends` to `false` to go back to plain calendar time.

#### A reopened PR starts again

Closed PRs are never read (section 2), so closing one takes it off the list entirely. Reopening it puts it back — and **restarts both clocks at the moment of the reopen**. The time the PR spent closed was nobody's review time, and charging reviewers for it would put a PR that was reopened this morning straight into 😱 for something nobody could have acted on.

The catch is that the number then hides its own history: `1d 2h 30m` on a PR that has been around for a month reads as a young PR. So the line says it outright:

```
:hourglass_flowing_sand: [booking] <URL|#412 chore: bump dependencies> - *1d 2h 30m* (round 1d 2h 30m, reopened 2×) - *0*/3 approved (<@U123ABC>)
```

The count is every reopen in the PR's life, not just the latest one, and it stays on the line for as long as the PR is open. **A PR that was never closed shows nothing extra** — the note only appears where there is something to explain.

Both numbers are in the dataset as `reopenedCount` and `reopenedAt`.

#### Two clocks: total age and current round

Every PR carries **two** waiting times, and both are shown in the message:

| Clock             | Starts at                                 | Answers                                                    |
| ----------------- | ----------------------------------------- | ---------------------------------------------------------- |
| **Total**         | when the PR became reviewable (see above) | How long has this PR been dragging on?                     |
| **Current round** | the **latest review request** on the PR   | How long have reviewers been sitting on the current state? |

A new round starts when a review is **re-requested** — the little re-request arrow next to a reviewer name, or adding a reviewer. That is the explicit "the ball is back with you" signal.

**Pushing commits does not start a new round.** If you address the feedback and push, the round clock keeps running until you actually re-request the review. This is intentional: it keeps the clock honest for reviewers, and an author who silently pushes fixes without telling anyone is not rewarded with a reset.

The current round can never be longer than the total age. On a PR where a review was never re-requested, both numbers are identical — which, in practice, is most PRs until re-requesting becomes a habit.

### 5. Modes: `overdue` vs `all`

| Mode                | What it reports                                                                                                                                                     |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `overdue` (default) | PRs that breach **either** limit: total age ≥ `overdueThresholdHours` (default **24 h**) **or** current round ≥ `iterationOverdueThresholdHours` (default **24 h**) |
| `all`               | Every PR that passed the filters, regardless of age                                                                                                                 |

**The 24-hour baseline.** The default inclusion limit encodes the team rule: _somebody should look at every PR within a working day of it becoming ready_. A PR nobody has picked up in 24 counted hours shows up in the report. All thresholds are configured in **hours**, so sub-day rules are expressible — raise `overdueThresholdHours` to nag less, lower it to nag sooner.

Because the two limits are combined with OR, a young PR whose current round has stalled can be reported even when its total age is still under the limit — set `iterationOverdueThresholdHours` lower than `overdueThresholdHours` to get that.

The list is always sorted **longest total waiting time first**.

### 6. The emoji next to each PR

Both clocks are graded separately, and **the worse of the two verdicts wins**.

| Emoji                         | Meaning                         | Rule (with defaults)                                                                                    |
| ----------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------- |
| ⏳ `:hourglass_flowing_sand:` | Waiting, still within tolerance | below both warning thresholds                                                                           |
| ⚠️ `:warning:`                | Getting old                     | total ≥ `warningThresholdHours` (72 h = 3 working days) **or** round ≥ `iterationWarningThresholdHours` |
| 😱 `:scream:`                 | Seriously overdue               | total ≥ `screamThresholdHours` (168 h = 7 working days) **or** round ≥ `iterationScreamThresholdHours`  |

So a PR open for three working weeks keeps its 😱 even if the current round only started yesterday — the total age alone is enough to earn it. Conversely, a two-day-old PR can already be ⚠️ when the iteration limits are set tighter than the total ones.

> With the defaults, a PR enters the report after 24 h but only turns ⚠️ at 72 h. The ⏳ hourglass therefore marks the PRs in their first three working days — late by the 24-hour rule, but not yet properly stale.

> **Out of the box the iteration thresholds equal the total ones.** Because a round is never longer than the total age, they never change the emoji until you lower them. Set `iterationWarningThresholdHours` / `iterationScreamThresholdHours` below the total ones to make the round clock actually bite.

### 7. Who gets tagged

The **author** of the PR is tagged, not the reviewer.

Tagging works through an explicit GitHub-login → Slack-user-ID mapping. There is no automatic matching — GitHub and Slack accounts have no reliable common identifier.

The table lives in its own file, **`config/user-mapping.json`** in the actor root, so it can grow with the team without bloating the run input:

```json
{
	"radimkvet": "U0ABWS1986Q",
	"oklinov": { "slackId": "U05H7KZUJUV", "name": "Ondra" }
}
```

Both forms work; the annotated one just keeps a long table readable. Keys starting with an underscore are ignored, so the file can document itself with a `"_comment"`. Slack member IDs come from the person's profile → **More** → **Copy member ID**.

The `userMapping` input field still exists as an **override**: anything listed there wins over the file. That is the escape hatch for adding one person without a redeploy. `userMappingFile` changes which file is read.

If the person is missing from that mapping, the PR is **still reported**, but they appear as plain text `@their-github-login`. It looks like a mention but notifies nobody. The actor logs a warning for each missing mapping, so adding new team members is a quick fix.

#### PRs opened by a bot

A bot cannot act on review feedback, so tagging it notifies nobody useful. When the PR author is a GitHub app — any login ending in `[bot]`, such as `claude[bot]` or `dependabot[bot]` — the report tags **whoever the linked ticket is assigned to** instead.

The assignee comes from an issue linked in the PR description (section 3.3). If several issues are linked, the first assignee found wins.

Because being pinged for a PR you did not write is baffling on its own, the line names the bot as well:

```
- 0/5 approved (@oklinov via claude[bot])
```

If a bot-authored PR links no issue, or no linked issue has an assignee, there is nobody to redirect to: the report tags the bot login itself (without the `via` suffix, which would just repeat it) and the actor logs a warning naming the PR. **Linking and assigning the ticket is what makes a bot PR reach a human.**

Those unreachable lines can be handled two ways, and the switches are independent:

- **`notifyUnassignedBotPrs`** (default on) — turn it off and a bot PR with nobody to tag is left out of both listed sections. It is still scanned, still filtered, still written to the dataset; it simply stops taking up a line that pings no one.
- **`summarizeUnassignedBotPrs`** (default off) — turn it on and the message ends, just above the footer, with one line per repository: how many such PRs are waiting there and which of them has waited longest.

```
Bot PRs with nobody assigned:

• [booking] 3 PRs — oldest <URL|#412 chore: bump dependencies> (*13d 22h 19m*)
• [google-maps] 1 PR — oldest <URL|#1601 fix: retry on 429> (*2d 0h 15m*)
```

Repositories are ordered by count, busiest first. The summary counts every unassigned bot PR, whether or not it is also listed individually, and it survives truncation just like the footer. Switching the list off and the summary on is the usual combination: the channel sees the size of the backlog without being pinged once per PR.

The dataset keeps both `authorLogin` (who opened it) and `notifyLogin` (who got tagged), so the substitution is auditable.

### 8. How many people have approved, and where the rest stand

Each line ends with an `X/Y approved` counter, with **X in bold** so the number that matters is readable at a glance. When some reviewers looked without approving, the counter says so:

```
*0*/7 approved, 2 requested changes
*1*/6 approved, 1 requested changes, 2 commented
*0*/2 approved
```

- **X** — how many reviewers have approved. Each reviewer counts once, by their **latest decisive review**. A later comment does **not** clear an earlier approval (same as GitHub). A dismissed approval does not count.
- **Y** — everyone involved in the review: everyone who has submitted a review of any kind, **plus** everyone still waited on.
- **`N requested changes`** — reviewers whose latest decisive review requests changes. Like an approval, a change request stays standing through later comments and through a re-request; only that reviewer's next approval, or a dismissal, replaces it.
- **`N commented`** — reviewers who looked but hold no standing approval or change request: comment-only reviewers, and those whose last decisive review was dismissed.
- Either part is left out when it is zero. Approved, requested changes and commented together always add up to everyone who has submitted a review, so whatever is left of Y is people still waited on.

Without the two extra counts a PR mid-discussion with no approvals reads `0/7 approved`, exactly like a PR nobody has opened — and the line could not explain why it sits in the review block rather than the new-PR block (section 9).

The denominator has to be built this way because `requested_reviewers` in the GitHub API lists only reviewers who have **not reviewed yet** — GitHub drops a reviewer from that list the moment they submit. Taken alone it would report an approved PR as `2/0`.

Details worth knowing:

- **`no reviewers`** instead of a counter means nobody has reviewed and nobody is requested. Not a bug — the PR is genuinely waiting on no one, which usually means someone forgot to assign a reviewer.
- A **review requested from a team** counts as one outstanding reviewer, because the API does not say how many people that expands to.
- **Comment-only reviewers count in Y but not in X.** They are involved, they just have not taken a position — which is what `commented` reports.
- The **author is never counted**, even when they comment on their own PR.
- The counter is purely informational — approvals do **not** remove a PR from the report. A fully approved PR keeps showing up until it is merged or closed.

### 9. New PRs get their own section

The message is split in two. PRs that **nobody has reviewed yet** — no approval, no changes requested, not even a comment review — are listed separately under their own heading:

```
Pull requests in review:

⚠️ [google-maps] Fix pagination off-by-one - 4d 0h 45m (round 4d 0h 45m) - 1/3 approved, 1 requested changes (@bob)

New PRs — nobody has looked at these yet:

⏳ [booking] Add retry logic to the scraper - 1d 2h 10m (round 1d 2h 10m) - 0/4 approved (@alice)
```

The two ask for different things. A PR in the first block is mid-conversation and needs someone to finish what they started; a PR in the second is simply untouched and needs anyone to take a first look.

**The split has no threshold of its own.** Whether a PR appears at all is still decided by the rules above — in `overdue` mode, that means 24 counted hours without progress. The new-PR section then answers "and of those, which has literally nobody opened?". A PR raised an hour ago is not in the report at all, so it cannot show up here either.

Details:

- "Looked at" means a **submitted review of any kind**. A comment-only review counts — someone engaged. Merely being _requested_ as a reviewer does not.
- Reviews by the PR author never count, so self-commenting does not move a PR out of the new section.
- Either block is omitted entirely when it has no PRs. If every reported PR is new, the message contains only the new-PR heading.
- Both blocks keep the same longest-waiting-first order, and the line format is identical. A line in the review block always shows at least one approval, change request or comment (section 8) — that is the visible reason it is not in the new-PR block.
- The heading text is the `newPrHeader` key of `config/texts.json` (see the configuration reference).

### 10. When nothing is waiting

If no PR passes the filters, the behaviour depends on the `sendEmptyReport` setting:

- `false` (default) — the bot stays silent, no Slack message at all.
- `true` — the bot posts `No open PRs awaiting review. 🎉`

That applies only when the scan actually succeeded. If no repository carries the configured topic, or if listing pull requests failed for every scanned repo, the run **fails** instead of reporting an all-clear — an empty scan is not the same as an empty queue. When only some repos failed, the run continues and logs a warning that the result may be incomplete.

---

## Anatomy of a message

```
Pull requests in review:

😱 [google-search] #742 Add retry logic to the scraper - 9d 3h 12m (round 2d 1h 5m) - 1/2 approved (@alice)
⚠️ [booking] #588 Fix pagination off-by-one - 4d 0h 45m (round 4d 0h 45m) - 0/1 approved, 1 requested changes (@bob)

_The tagged person is the PR author — chase your reviewers, or pull in someone new._
_Really blocked? Put the `blocked` label on the PR and comment why — the bot then leaves it alone._
```

Each line is: `emoji` · `[repository]` · `#PR number` and `PR title` (a link to the PR) · `total waiting time` (bold) · `round: time in the current review round` · `approvals` (count in bold, then change requests and comments when there are any) · `person to nudge` (plus `via <bot>` when a bot opened it).

The repository name is prefixed because one report covers every repo carrying the team topic, and PR titles alone (`chore: bump @apify/actor-utils to v0.1.8`, appearing in four repos at once) do not say where the work lives. The PR number is part of the link text itself, so it is visible without opening the link — handy for referring to "#742" in a follow-up comment.

Both durations are working time — weekends are already deducted.

In the example, the first PR has been open for over nine working days but its current round started two days ago (the author re-requested review then), and one of the two people involved has approved. The second PR was never re-requested, so both times are the same, and its only reviewer asked for changes.

The two lines at the bottom are the **footer**, and they are there because the lines above them cannot say it: the person tagged is the **author** of the PR, not the reviewer everyone assumes, and a review that genuinely cannot move has a way out (section 3.2). Both are the kind of thing a new team member has no way to guess. The text is the `footer` key of `config/texts.json`, and setting it to an empty string prints no footer at all.

If the message would exceed the Slack limit of 40 000 characters, lines are dropped from the end until it fits and the rest is summarised as `...and N more`. The footer is reserved before any line is measured, so it is never what gets cut — an explanation that disappears exactly on the busiest days would be worthless. Because the new-PR block is printed last, it is the first to go — within each block the longest-waiting PRs are kept.

---

## What the report deliberately does _not_ check

These often come up as "should it not also…?" — currently, no:

- **Review state as a filter.** Approvals are counted and displayed, but they never remove a PR from the report — a fully approved PR keeps appearing until it is merged or closed. The same goes for a PR with changes requested.
- **Whether a reviewer is even assigned.** A PR with no requested reviewer is still reported; it just shows `no reviewers`.
- **Commits and comments as activity.** Pushing to the branch, commenting and resolving threads move neither clock. Only becoming reviewable and re-requesting a review do.
- **Public holidays.** Only Saturdays and Sundays are skipped; a bank holiday counts as a working day.
- **CI status, mergeability, conflicts.**
- **Repos without the team topic**, archived repos and forks — invisible by design.
- **How long a PR has been blocked.** The reminder block (section 3.2.1) counts a blocked PR by its total age, because the moment a label was added to a linked issue is not visible on the pull request at all.

---

## Configuration reference

These knobs live in the actor input on Apify; the values below are the defaults. **All thresholds are in hours**, and they measure working time when `skipWeekends` is on.

| Parameter                        | Default                    | Meaning                                                                                   |
| -------------------------------- | -------------------------- | ----------------------------------------------------------------------------------------- |
| `githubOrg`                      | —                          | Organization whose repos are scanned                                                      |
| `githubTopic`                    | —                          | Only repos carrying this topic are scanned                                                |
| `mode`                           | `overdue`                  | `overdue` = only late PRs, `all` = everything eligible                                    |
| `overdueThresholdHours`          | `24`                       | In `overdue` mode, hide PRs younger than this — the "someone must look within a day" rule |
| `warningThresholdHours`          | `72`                       | From this total age the PR gets ⚠️                                                        |
| `screamThresholdHours`           | `168`                      | From this total age the PR gets 😱                                                        |
| `iterationOverdueThresholdHours` | `24`                       | In `overdue` mode, report a PR whose current round reaches this age                       |
| `iterationWarningThresholdHours` | `72`                       | From this round age the PR gets ⚠️                                                        |
| `iterationScreamThresholdHours`  | `168`                      | From this round age the PR gets 😱                                                        |
| `requireLinkedIssue`             | `false`                    | When on, skip PRs whose description does not close an issue                               |
| `skipWeekends`                   | `true`                     | Exclude Saturdays and Sundays from every waiting time                                     |
| `ignoreLabels`                   | `["blocked"]`              | Labels (on the PR or its linked issue) that mute a PR                                     |
| `reportBlockedPrs`               | `false`                    | Count the muted PRs per repo above the footer, so they are not forgotten                  |
| `blockedPrThresholdHours`        | `72`                       | How old a blocked PR must be to be counted there                                          |
| `sendEmptyReport`                | `false`                    | Whether to post when nothing is waiting                                                   |
| `userMappingFile`                | `config/user-mapping.json` | File holding the GitHub login → Slack user ID table                                       |
| `userMapping`                    | `{}`                       | Per-run overrides layered on top of that file                                             |
| `texts`                          | `{}`                       | Per-run overrides of the message texts, layered on top of `config/texts.json` (see below) |

Constraints: `warningThresholdHours` ≤ `screamThresholdHours`, and `iterationWarningThresholdHours` ≤ `iterationScreamThresholdHours`. Violating either fails the run immediately.

### What is not run input

Three things the actor reads from disk rather than from the run, all in the **`config/`** folder of the actor:

| File                       | Holds                                                   |
| -------------------------- | ------------------------------------------------------- |
| `config/config.json`       | `timeZone` — where the weekend boundaries fall          |
| `config/texts.json`        | every heading and the footer of the message (see below) |
| `config/user-mapping.json` | the GitHub login → Slack user ID table (section 7)      |

**The time zone is deliberately not a run setting.** It answers "where is this team", not "what should this run report" — the answer changes roughly never, and offering it as a per-run field only invites it to be changed by accident. It defaults to `Europe/Prague` and is only consulted while `skipWeekends` is on. A zone the platform does not recognise fails the run, as does an unknown key in the file.

### Every text of the message

Headings and the footer are **not** separate input fields. They live together in **`config/texts.json`** in the actor root, because a team changing the tone of the report changes all of them at once, and chasing five scattered fields is how one of them ends up out of step:

| Key                  | Default                                           | Where it appears                                        |
| -------------------- | ------------------------------------------------- | ------------------------------------------------------- |
| `header`             | `Pull requests in review:`                        | Heading of the main block, and of the all-clear message |
| `newPrHeader`        | `New PRs — nobody has looked at these yet:`       | Heading of the block for PRs nobody has reviewed        |
| `botPrSummaryHeader` | `Bot PRs with nobody assigned:`                   | Heading of the bot-PR summary (section 7)               |
| `blockedPrHeader`    | `Blocked PRs — make sure they are not forgotten:` | Heading of the blocked-PR block (section 3.2.1)         |
| `footer`             | the two-line legend above                         | Legend under the list; never dropped by truncation      |

The **`texts`** input field overrides single keys of that file, the same way `userMapping` overrides `config/user-mapping.json` — the escape hatch for changing one line without a redeploy:

```json
"texts": {
	"blockedPrHeader": "Zablokované PR:",
	"footer": ""
}
```

Two rules worth knowing:

- **An empty string is a value, not an omission.** `"footer": ""` prints no footer at all; that is how the legend is switched off.
- **An unknown key fails the run.** A misspelled `blockedPRHeader` would otherwise print the default text forever with nothing to say why, so the actor stops and lists the keys it knows. Keys starting with an underscore are ignored, which is what lets the file carry a `"_comment"`.

Delete `config/texts.json` and the built-in defaults above are used — the actor never depends on the file existing.

---

## "My PR is not in the report" — checklist

Go through these in order; the first one that fails is your answer.

1. Does the repo carry the team **topic**? Is it archived or a fork?
2. Is the PR **open** and **not a draft**?
3. Does the PR or its linked issue carry the `blocked` label? (If so, look for it in the blocked-PR block at the bottom of the message — section 3.2.1.)
4. Is `requireLinkedIssue` on? If so, does the description really close an issue (`Fixes #123`)?
5. Has it been waiting long enough for the current mode — either clock, 24 working hours by default? Remember the weekend does not count.
6. Was it recently flipped from draft to ready? That reset both clocks.

Still unexplained? Every run also stores the full list of reported PRs — including both waiting times, the raw calendar time, severity, approvals and linked issue numbers — in the actor dataset on Apify, which is the ground truth for what the bot saw. With `reportBlockedPrs` on, the blocked ones are in there too, each naming the labels that muted it in `blockedLabels`.
