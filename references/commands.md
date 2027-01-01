# Commands for the copilot-max-review skill

The shell blocks SKILL.md points to. They need `gh`, `git`, `jq` (1.7 or later on Windows, for `-b`) and Python 3 ("Post, link, reply, resolve" runs the first of `python3`, `python` and `py` that works). "Gather inputs" and "Post, link, reply, resolve" run in the agent's own shell (zsh in Claude Code on macOS, usually bash on Linux, Git Bash on Windows), so they must work in both bash 3.2+ and zsh. After an edit, run them once in each shell: `bash -n` and `zsh -n` miss that zsh doesn't split an unquoted variable into words. The "Usage check", "Watcher" and "Loop wait" scripts run in bash 3.2 or later, so the macOS system bash works. The command runner fills every `<placeholder>` below from your copilot-max-review config and the prompt, using absolute paths (never `~`), and saves every output under `$J`. Agent shells don't keep variables between calls: source `$J/env.sh` at the start of every block.

On Windows:
- Run every block in Git Bash: Claude Code's Bash tool (never its PowerShell tool), or `"C:/Program Files/Git/bin/bash.exe"`. Never use PowerShell's `bash`: that is WSL, with its own `gh` sign-in and its own paths.
- Give `REVIEW_ROOT` as a drive path with forward slashes (`C:/Users/<you>/reviews`). Git Bash and the Windows programs (`gh`, `jq`, Python, `git`) all read it as it is, with no path conversion. It must not contain a space: bash splits the unquoted paths, so "Gather inputs" rejects one. With a profile folder such as `C:/Users/John Smith`, use another root, such as `C:/reviews`.
- Windows `jq` writes CRLF line ends, which break `$(...)` and `for` loops. "Gather inputs" and the three scripts start with a line that makes `jq` add `-b` (LF output) under Git Bash and Cygwin only. `env.sh` carries the same line, so every block that sources it gets it too.

## Gather inputs (SKILL.md section 2)

```bash
case $OSTYPE in msys*|cygwin*) jq() { command jq -b "$@"; };; esac   # Windows jq: LF output
REVIEW_ROOT=<absolute path from your copilot-max-review config>
OWNER=<owner> REPO=<repo> N=<number>          # the PR to review
: ${REVIEW_ROOT:?} ${OWNER:?} ${REPO:?} ${N:?}
[[ ( $REVIEW_ROOT == /* || ( $OSTYPE == msys* || $OSTYPE == cygwin* ) && $REVIEW_ROOT =~ ^[A-Za-z]:/ ) && $N =~ ^[0-9]+$ ]] || { echo 'fill in the placeholders above'; exit 1; }
[[ $REVIEW_ROOT != *[[:space:]]* ]] || { echo 'REVIEW_ROOT must not contain spaces: use another absolute path (on Windows, such as C:/reviews)'; exit 1; }
J=$REVIEW_ROOT/pr-$N-review; mkdir -p $J/{evidence,review,notes}
gh pr view $N -R $OWNER/$REPO --json number,title,url,author,body,labels,isDraft,state,baseRefName,baseRefOid,headRefName,headRefOid,headRepositoryOwner,headRepository,maintainerCanModify,mergeable,mergeStateStatus,reviewDecision,files,commits,closingIssuesReferences > $J/evidence/pr.json
gh repo view $OWNER/$REPO --json viewerPermission > $J/evidence/permission.json   # ADMIN or MAINTAIN: design review (SKILL.md section 3a)
HEAD=$(jq -r .headRefOid $J/evidence/pr.json)
# Persistent clone at the exact head: full files, callers, history, builds
[ -d $J/clone ] || git clone --filter=blob:none https://github.com/$OWNER/$REPO.git $J/clone
git -C $J/clone fetch origin && git -C $J/clone fetch origin --force "pull/$N/head:pr-$N"
git -C $J/clone checkout --detach $HEAD
BASE=$(git -C $J/clone merge-base origin/$(jq -r .baseRefName $J/evidence/pr.json) $HEAD)
git -C $J/clone diff --stat $BASE $HEAD
gh pr diff $N -R $OWNER/$REPO > $J/evidence/pr-${HEAD:0:8}.diff   # if it fails on a huge PR: git -C $J/clone diff $BASE $HEAD > $J/evidence/pr-${HEAD:0:8}.diff
printf '%s\n' "OWNER=$OWNER REPO=$REPO N=$N J=$J HEAD=$HEAD BASE=$BASE" 'case $OSTYPE in msys*|cygwin*) jq() { command jq -b "$@"; };; esac' > $J/env.sh
# Every review, inline comment and conversation comment, from all reviewers (Copilot: filter on is_copilot_code_review)
gh api --paginate --slurp "repos/$OWNER/$REPO/pulls/$N/reviews?per_page=100"  | jq 'add' > $J/evidence/reviews.json
gh api --paginate --slurp "repos/$OWNER/$REPO/pulls/$N/comments?per_page=100" | jq 'add' > $J/evidence/inline-comments.json
gh api --paginate --slurp "repos/$OWNER/$REPO/issues/$N/comments?per_page=100" | jq 'add' > $J/evidence/issue-comments.json
# Threads with resolution state
gh api graphql --paginate --slurp -F owner=$OWNER -F repo=$REPO -F n=$N -f query='
query($owner:String!,$repo:String!,$n:Int!,$endCursor:String){repository(owner:$owner,name:$repo){pullRequest(number:$n){
 reviewThreads(first:100,after:$endCursor){pageInfo{hasNextPage endCursor}
  nodes{id isResolved resolutionReason isOutdated path line originalLine startLine diffSide startDiffSide subjectType resolvedBy{login}
   comments(first:100){nodes{databaseId author{login} createdAt url commit{oid} body}}}}}}}' \
 | jq '[.[].data.repository.pullRequest.reviewThreads.nodes[]]' > $J/evidence/review-threads.json
# Linked issues (also scan the body for "Fixes #N" and plain "#N")
for i in $(jq -r '.closingIssuesReferences[].number' $J/evidence/pr.json); do
  gh issue view $i -R $OWNER/$REPO --json number,title,body,comments > $J/evidence/issue-$i.json; done
# CI at the head; read the logs of failures, not just the conclusion
gh pr checks $N -R $OWNER/$REPO > $J/evidence/checks.txt
gh api --paginate --slurp "repos/$OWNER/$REPO/commits/$HEAD/check-runs?per_page=100" | jq '[.[].check_runs[]]' > $J/evidence/check-runs.json
# gh run view <run-id> -R $OWNER/$REPO --log-failed > $J/evidence/ci-failed-<run-id>.log
# Changed dependencies with advisories and licenses (coverage of .NET manifests was partial in our tests)
gh api "repos/$OWNER/$REPO/dependency-graph/compare/$BASE...$HEAD" > $J/evidence/dependency-diff.json
```

## Post, link, reply, resolve (SKILL.md section 6c)

```bash
source <absolute J>/env.sh; K=<round>
RD=$J/review/round-$K       # body.md and comments.json drafted by the report agent, edited by the judgment model
# comments.json: [{"path":"src/a.cs","line":51,"side":"RIGHT","body":"..."},
#                 {"path":"src/a.cs","start_line":49,"start_side":"RIGHT","line":51,"side":"RIGHT","body":"..."}]
# side "LEFT" (deleted lines) uses BASE line numbers; the check below covers RIGHT lines only.
AUTHOR=$(jq -r .author.login $J/evidence/pr.json); [ "$AUTHOR" = "$(gh api user --jq .login)" ] && echo "own PR: event COMMENT only"
gh api --paginate "repos/$OWNER/$REPO/pulls/$N/reviews" --jq '.[]|select(.state=="PENDING")|.id'   # must print nothing
[ "$(gh pr view $N -R $OWNER/$REPO --json headRefOid --jq .headRefOid)" = "$HEAD" ] || echo "HEAD MOVED: re-review the delta first"
for PY in python3 python py; do $PY -I -c '' 2>/dev/null && break; PY=; done   # Windows: python.org's installer has no python3
: ${PY:?no working Python 3: tried python3, python and py}
$PY -I - $J/evidence/pr-${HEAD:0:8}.diff $RD/comments.json <<'PY'   # every comment must print OK
import json, re, sys
hunks, path = {}, None
for l in open(sys.argv[1], encoding='utf-8'):
    if l.startswith('+++ '): path = l[6:].rstrip('\n') if l.startswith('+++ b/') else None
    m = re.match(r'@@ -\d+(?:,\d+)? \+(\d+)(?:,(\d+))? @@', l)
    if m and path: s = int(m[1]); hunks.setdefault(path, []).append((s, s + int(m[2] or 1) - 1))
for c in json.load(open(sys.argv[2], encoding='utf-8')):
    lo = c.get('start_line', c['line'])
    ok = any(a <= lo and c['line'] <= b for a, b in hunks.get(c['path'], []))
    print('OK ' if ok else 'NOT IN DIFF ', c['path'], lo, c['line'])
PY
jq -n --arg c "$HEAD" --arg e COMMENT --rawfile b $RD/body.md --slurpfile cs $RD/comments.json \
  '{commit_id:$c, event:$e, body:$b, comments:$cs[0]}' > $RD/review.json
gh api -X POST "repos/$OWNER/$REPO/pulls/$N/reviews" --input $RD/review.json > $RD/posted.json
RID=$(jq -r .id $RD/posted.json)
gh api --paginate "repos/$OWNER/$REPO/pulls/$N/reviews/$RID/comments" --jq '.[]|[.id,.html_url,.path,.line]|@tsv' > $RD/posted-comments.tsv
# Write body-linked.md with each title linked to its html_url, then update the body in place:
gh api -X PUT "repos/$OWNER/$REPO/pulls/$N/reviews/$RID" -F body=@$RD/body-linked.md
# Reply inside an existing thread (any reviewer's), never as a PR conversation comment. <comment-id> must be the
# thread's FIRST comment (replies to replies are not supported). Write the text to a file: "!" and "'" break inline quoting.
gh api -X POST "repos/$OWNER/$REPO/pulls/$N/comments/<comment-id>/replies" -F body=@$RD/reply-<comment-id>.md
# Resolve one of YOUR threads once verified fixed or withdrawn (thread id from review-threads.json). The input also
# accepts resolutionReason: ADDRESSED | WONT_FIX | INVALID (introspection; untested here).
TID=$(jq -r --argjson c <comment-id> '.[]|select(any(.comments.nodes[]; .databaseId==$c))|.id' $J/evidence/review-threads.json)
gh api graphql -f id=$TID -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}'
```

## Usage check (SKILL.md section 3b)

Prints one line before a batch of agents: `CONTINUE` (exit 0), `PAUSE` (exit 10) or `UNKNOWN` (exit 20), with the usage, the reset time and how many agents fit. Claude Code only: the script answers `UNKNOWN` unless `CLAUDE_CODE_CHILD_SESSION` is set, as Claude Code v2.1.172 or later sets it in its Bash tool (https://code.claude.com/docs/en/env-vars). It runs `claude -p "/usage"`, which makes no model call (observed with v2.1.358 on a subscription: 0 turns, cost 0, about 3 seconds). The Agent SDK docs describe sending `/usage` as a prompt (https://code.claude.com/docs/en/agent-sdk/typescript), but not the 0 turns, the cost or the text format, so output without usage lines counts as `UNKNOWN`. A missing 5-hour line is normal: verified Ultra accounts have no 5-hour limit, and then only the weekly limits count. In Claude Code's Bash tool, `CLAUDE_CODE_EXECPATH` names the running program (observed, not documented), so this also works in the VS Code extension, which adds no `claude` command.

Each call adds a row to the log: time, label, agents allowed, 5-hour %, weekly %, reset. Keep one log per round, so that work between rounds isn't charged to the last agent. From two rows in the same window the script learns what an agent cost (the highest batch average in the latest window that has one). That only sizes the batch: as many agents as fit under the stop percentage, and at least one. It pauses only on measured usage: the stop percentage, or 95% of a weekly limit (all models, or a model the agents use). That works only with one batch at a time. Anything else that uses the account counts too, and the percentages are whole numbers, so this is an estimate; the stop percentage (85 by default) is the safety margin. The numbers can also be old: when a usage request fails, `/usage` can show bars saved within the past 60 minutes (https://code.claude.com/docs/en/costs), and the script can't tell.

```bash
cat > $J/notes/usage.sh <<'EOF'
case $OSTYPE in msys*|cygwin*) jq() { command jq -b "$@"; };; esac
# Another agent has its own limits, even where claude is installed
[ -n "$CLAUDE_CODE_CHILD_SESSION" ] || { echo "UNKNOWN: not started by Claude Code"; exit 20; }
LABEL=$1 AGENTS=$2 LOG=$3 STOP=${4:-85} MODELS=${5:-Opus|Sonnet|Haiku}; STOP=${STOP%\%}
# MSYS_NO_PATHCONV: without it, Git Bash turns /usage into a file path, and that reaches the model as a prompt
TEXT=$(MSYS_NO_PATHCONV=1 "${CLAUDE_CODE_EXECPATH:-claude}" -p "/usage" --output-format json --no-session-persistence </dev/null 2>/dev/null | jq -r 'select(.num_turns==0)|.result' 2>/dev/null)
SESSION=$(sed -n 's/^Current session: \([0-9]*\).*% used.*/\1/p' <<< "$TEXT"); RESET=$(sed -n 's/^Current session: .*resets \(.*\)$/\1/p' <<< "$TEXT")
WEEK=$(sed -n 's/^Current week (all models): \([0-9]*\).*% used.*/\1/p' <<< "$TEXT"); WEEK_RESET=$(sed -n 's/^Current week (all models): .*resets \(.*\)$/\1/p' <<< "$TEXT")
MODEL_FULL=$(grep -E "^Current week \(($MODELS)[^)]*\): (9[5-9]|100)[.,0-9]*% used" <<< "$TEXT" | head -n 1)
# A round's first check can run before anything has made the round folder
mkdir -p "$(dirname "$LOG")"; touch "$LOG"
# A verified Ultra account has no 5-hour limit, so no session line
if [ -z "$SESSION$WEEK" ]; then   # the row keeps the next check from charging this batch to the one before it
  printf '%s\t%s\t0\t0\t0\tunknown\n' "$(date -u +%FT%TZ)" "$LABEL" >> "$LOG"; echo "UNKNOWN: no usage from claude -p /usage"; exit 20
fi
FIT=$(awk -F'\t' -v want="$AGENTS" -v stop="$STOP" -v now="${SESSION:-0}" -v window="${RESET:-none}" '
  function learn(u, r,  c) { if (r!=reset || agents<1 || u<=used) return; c=(u-used)/agents; if (r!=learned || c>cost) cost=c; learned=r }
  { learn($4, $6); agents=$3; used=$4; reset=$6 }
  END { learn(now, window); fit = cost>0 ? int((stop-now)/cost) : want; if (fit<1) fit=1; print (fit<want ? fit : want) }' "$LOG")
USED="5-hour ${SESSION:-none}${SESSION:+% (resets ${RESET:-unknown})}, week ${WEEK:-?}% (resets ${WEEK_RESET:-unknown})${MODEL_FULL:+, $MODEL_FULL}"
RESULT="CONTINUE: max-agents=$FIT, $USED" CODE=0
if [ "${SESSION:-0}" -ge "$STOP" ] || [ "${WEEK:-0}" -ge 95 ] || [ -n "$MODEL_FULL" ]; then RESULT="PAUSE: $USED" CODE=10 FIT=0; fi
printf '%s\t%s\t%s\t%s\t%s\t%s\n' "$(date -u +%FT%TZ)" "$LABEL" "$FIT" "${SESSION:-0}" "${WEEK:-0}" "${RESET:-none}" >> "$LOG"
echo "$RESULT"; exit $CODE
EOF
# bash $J/notes/usage.sh <batch label> <agents about to start, 1 or more> $J/review/round-<K>/usage.log [<USAGE_STOP>, or 85] ['<model families the agents run on>', default 'Opus|Sonnet|Haiku': add Fable when they run on it]

# on resume: the finished agents, as the workflow's args. Verdicts are numbered by merged finding and designs by decision id, so they don't count without that file.
for f in "$J"/review/round-<K>/results/*.json; do
  jq -cs --arg name "$(basename "$f" .json)" 'select(length==1 and .[0]!=null) | .[0] | {name: $name}
    + if $name=="design-extract" then {decisions: (.decisions|arrays|map(.id))} elif $name=="merge" then {findings: (.findings|arrays|map(.severity))} else {} end' "$f" 2>/dev/null
done | jq -cs '(map(del(.name)) | add // {}) as $lists | {done: (map(.name)
    | if $lists.findings then . else map(select(test("^(refute|realism|reproduce)-|^report$")|not)) end
    | if $lists.decisions then . else map(select(startswith("design-")|not)) end)} + $lists'
```

## Watcher (SKILL.md section 7)

A background shell costs no model tokens while it waits. Launch it from the orchestrating session as a background job with no `BUDGET`; it exits when there is something to do. Inside a workflow, a command-runner agent calls it in a loop as `timeout 270 bash $J/notes/watch.sh ... 240`: each call returns within about 4.5 minutes, so the prompt cache stays warm. Exit 3 means "nothing yet": call it again. Exit 0 means a new round is due, or the PR is closed.

`gh event listen` (checked with gh 2.106.1, `gh event listen --help`, 2026-12-05) exits 8 on timeout and does not replay earlier events, so each pass re-reads the PR state. Each pass listens for up to T seconds: 3 minutes, or less near the end of `BUDGET`. If the listen fails another way, the pass waits out the rest of T and then polls, so a bounded call ends with exit 3 before its `timeout`. Accounts without the event-subscriptions preview fail at once with HTTP 403 ("Event subscriptions are not enabled for this account"). The watcher then polls every 3 minutes, which is little next to its 15-minute quiet period. That quiet period (no new push or comment) is kept in `$LOG.pending` (`<head> <epoch first seen>`), so it carries over between calls. A newer head restarts it.

```bash
cat > $J/notes/watch.sh <<'EOF'
case $OSTYPE in msys*|cygwin*) jq() { command jq -b "$@"; };; esac
OWNER=$1 REPO=$2 N=$3 LAST=$4 SINCE=$5 LOG=$6 BUDGET=${7:-0}
URL=https://github.com/$OWNER/$REPO/pull/$N; ME=$(gh api user --jq .login); START=$(date +%s); PENDING=$LOG.pending
COUNT_HUMANS='[.[][]|select(.user.login!=$me and .user.type!="Bot")]|length'   # author and maintainers, not us or bots
while true; do
  T=180; if [ $BUDGET -gt 0 ]; then T=$(( BUDGET - ($(date +%s) - START) )); [ $T -gt 180 ] && T=180; [ $T -lt 10 ] && T=10; fi; P=$(date +%s)
  gh event listen --resource $URL --timeout ${T}s --event com.github.pull_request.head.changed.v1,com.github.pull_request.state.changed.v1,com.github.pull_request.review.submitted.v1 >/dev/null 2>&1
  rc=$?; if [ $rc -ne 0 ] && [ $rc -ne 8 ]; then W=$(( T - ($(date +%s) - P) )); [ $W -gt 0 ] && sleep $W; fi   # events off (HTTP 403, preview) or failed: wait out the pass, then poll
  read H S <<< "$(gh pr view $N -R $OWNER/$REPO --json headRefOid,state --jq '.headRefOid+" "+.state')"
  R=$(gh api --paginate --slurp "repos/$OWNER/$REPO/pulls/$N/comments?since=$SINCE&per_page=100" | jq --arg me $ME "$COUNT_HUMANS")
  C=$(gh api --paginate --slurp "repos/$OWNER/$REPO/issues/$N/comments?since=$SINCE&per_page=100" | jq --arg me $ME "$COUNT_HUMANS")
  echo "$(date -u +%FT%TZ) head=$H state=$S thread-replies=$R conversation=$C" >> $LOG
  [ "$S" != OPEN ] && { rm -f $PENDING; exit 0; }
  NOW=$(date +%s)
  if [ "$H" != "$LAST" ] || [ $((R + C)) -gt 0 ]; then   # authors push and reply in bursts: wait for 15 quiet minutes
    read PH PT < $PENDING 2>/dev/null
    if [ "$PH" != "$H" ]; then PT=$NOW; echo "$H $PT" > $PENDING; fi
    [ $((NOW - PT)) -ge 900 ] && { rm -f $PENDING; exit 0; }
  fi
  [ $BUDGET -gt 0 ] && [ $((NOW - START)) -ge $BUDGET ] && exit 3
done
EOF
# bash $J/notes/watch.sh $OWNER $REPO $N <last reviewed sha> <ISO time of our last post> $J/notes/WATCH.md [BUDGET seconds]
```

## Loop wait (SKILL.md section 8, step 6)

After a push in the CoPilot Max Review Loop, a command-runner agent calls this in a loop as `timeout 270 bash $J/notes/loop-wait.sh ... 240` until it exits 0. Exit 3 means "nothing yet": call it again. Exit 0 means CI at the head has finished (green or not: read `gh pr checks`) and one of these holds:
- Copilot's review of the head has arrived.
- No Copilot review is expected (`EXPECT_COPILOT=no`).
- `EXPECT_COPILOT=yes` and none arrived within the cap after CI finished (default 20 minutes, the p90 of a Max review).

Choose `EXPECT_COPILOT`:
- `yes` when a ruleset or "Review new pushes" reviews every push and something still pays for it: credits remain, an additional usage budget has room left, or the organization pays ([GitHub docs](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review)).
- `no` otherwise: no review comes then, and the loop never waits for one.

Checks that haven't registered yet count as pending, so a repo with no CI never exits 0: don't use this script there.

Like the watcher, each pass listens for up to T seconds (3 minutes, or less near the end of `BUDGET`). If the listen fails another way, as it does at once without the event-subscriptions preview, the pass waits at most 20 seconds, never past T, and polls again. So finished CI and Copilot's review are seen within about 20 seconds.

```bash
cat > $J/notes/loop-wait.sh <<'EOF'
case $OSTYPE in msys*|cygwin*) jq() { command jq -b "$@"; };; esac
OWNER=$1 REPO=$2 N=$3 HEAD=$4 EXPECT_COPILOT=$5 BUDGET=$6 COPILOT_CAP=${7:-1200}
URL=https://github.com/$OWNER/$REPO/pull/$N; START=$(date +%s); CI_DONE_FILE=$(cd "$(dirname "$0")" && pwd)/$(basename "$0").${HEAD:0:8}.ci-done   # keeps the cap across calls
while true; do
  read ALL PENDING <<< "$(gh pr checks $N -R $OWNER/$REPO --json bucket --jq '"\(length) \([.[]|select(.bucket=="pending")]|length)"' 2>/dev/null)"
  REVIEWS=$(gh api --paginate --slurp "repos/$OWNER/$REPO/pulls/$N/reviews?per_page=100" | jq --arg h $HEAD '[.[][]|select(.is_copilot_code_review and .commit_id==$h)]|length')
  NOW=$(date +%s); CI_DONE=no; [ "${ALL:-0}" -gt 0 ] && [ "${PENDING:-1}" -eq 0 ] && CI_DONE=yes
  if [ $CI_DONE = yes ]; then [ -f $CI_DONE_FILE ] || echo $NOW > $CI_DONE_FILE; read CI_DONE_AT < $CI_DONE_FILE; else rm -f $CI_DONE_FILE; fi
  echo "$(date -u +%FT%TZ) checks=${ALL:-0} pending=${PENDING:-?} ci-done=$CI_DONE copilot-reviews-at-head=${REVIEWS:-0}"
  if [ $CI_DONE = yes ]; then
    if [ "$EXPECT_COPILOT" = no ] || [ "${REVIEWS:-0}" -gt 0 ]; then rm -f $CI_DONE_FILE; exit 0; fi
    if [ $((NOW - CI_DONE_AT)) -ge $COPILOT_CAP ]; then echo "no Copilot review within ${COPILOT_CAP}s of CI finishing: treating it as none"; rm -f $CI_DONE_FILE; exit 0; fi
  fi
  [ $((NOW - START)) -ge $BUDGET ] && exit 3
  T=$(( BUDGET - (NOW - START) )); [ $T -gt 180 ] && T=180; [ $T -lt 10 ] && T=10; P=$(date +%s)
  gh event listen --resource $URL --timeout ${T}s --event com.github.pull_request.check_suite.status.changed.v1,com.github.pull_request.review.submitted.v1 >/dev/null 2>&1
  rc=$?; if [ $rc -ne 0 ] && [ $rc -ne 8 ]; then W=$(( T - ($(date +%s) - P) )); [ $W -gt 20 ] && W=20; [ $W -gt 0 ] && sleep $W; fi   # events off (HTTP 403, preview) or failed: wait up to 20 s, never past T, then poll
done
EOF
# bash $J/notes/loop-wait.sh $OWNER $REPO $N $HEAD yes|no 240 [cap seconds]
```
