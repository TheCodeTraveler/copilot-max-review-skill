# Reference implementation: Claude Code dynamic workflow

This outline runs SKILL.md section 3 as one Claude Code dynamic workflow per review round. Other agents run the same stages with their own subagents, or one after another (SKILL.md section 3, "No parallel subagents or workflow tool?").

Before you start: run SKILL.md section 2 (Gather inputs) first. The outline needs `$J`, `pr.json` and the clone.

How to run it (Claude Code docs, https://code.claude.com/docs/en/workflows, read 2026-12-05):
- You opt in: put the keyword `ultracode` in a prompt you type, ask in your own words ("use a workflow"), or turn on `/effort ultracode` for the session. The keyword does not start a workflow from `claude -p`, a scheduled task, or a relayed pull request comment.
- On Pro, turn on Dynamic workflows in `/config` first.
- The default size guideline is `medium` (fewer than 10 agents; `small` on Pro). This review uses more, so set `/config workflowSizeGuideline=large`. The guideline is advice, not a cap.
- Workflow agents use your permission rules. Allow the `gh`, `git` and build commands they need before a long run.
- The script has no shell or environment access, and `Date.now()` throws inside it. Write the job folder as an absolute path, and pass anything time-based in through `args`.
- `agent()` resolves to `null` when an agent is stopped or fails; the outline retries once and then throws.
- Usage limits (SKILL.md section 3b): the outline checks the usage before each batch of at most 10 agents and returns `{ paused, done }` when the next one doesn't fit. To resume, on any account and in any session, start it again with `args: { done: [<labels with a valid result file>] }`: those agents don't run again. Write `$J/notes/usage.sh` first (`references/commands.md`, "Usage check").
- For the Workflow tool's full API, load Claude Code's bundled `/workflow-authoring` skill.

```js
export const meta = { name: 'pr-<N>-max-review-round-<K>', description: '...', phases: [
  { title: 'Context' }, { title: 'Find' }, { title: 'Design' }, { title: 'Verify' }, { title: 'Report' } ] }
const J = '<absolute path of $REVIEW_ROOT>/pr-<N>-review', CLONE = `${J}/clone`, OUT = `${J}/review/round-<K>`
const FORK = '<owner/repo of your fork, or empty>'   // fork CI runs only when this is set
const HEAD = '<full head sha>', BASE = '<merge-base sha>', LAST = '<last reviewed sha, or BASE>'
const DESIGN = '<full | delta | empty>'   // SKILL.md section 3a: 'full' in the first round that runs the design review, 'delta' when
                                          // new commits change a design decision, '' to skip
const RULES = `<SKILL.md section 9 "Rules for every agent prompt", placeholders filled>
- An input that is only { saved_result: <path> } comes from an earlier session: read that file.`
const FINDING = { /* findings[]: title (imperative, <=80 chars), severity High|Medium|Low, category, file, line (HEAD, RIGHT),
  in_diff, realistic, realistic_why, failure_scenario, evidence (file:line, permalinks), fix, test, confidence; positives[]; notes_file */ }
const VERDICT = { /* is_real, best_counterargument, evidence, realistic, severity High|Medium|Low|Drop, blocks_approval, line, refined_fix */ }
const DECISIONS = { /* decisions[]: id, title, area, pr_choice (file:line), requirements, maintainer_input (thread links) */ }
const RULING = { /* id, ruling keep|small change|change, best_design, why, cost (code, tests, docs, breaking), anchor (file:line),
  in_diff, public_api_or_architecture, reverses_maintainer_decision */ }
const DESIGN_LENSES = [
  { key: 'app-developer', focus: 'natural, discoverable, consistent with the rest of the library, future-proof' },
  { key: 'maintainer', focus: 'smallest, most consistent with existing patterns, least breaking, easy to test and keep correct' },
  { key: 'platform', focus: 'what the platforms or runtime support reliably, and the edge flows' } ]

// Usage limits (SKILL.md section 3b). Every agent saves its result as a file, so a later session can go on without running it again.
const BATCH = 10, STOP = 85
const DONE = new Set(args?.done ?? [])   // labels that already have a valid result file
const USAGE = { /* verdict CONTINUE|PAUSE|UNKNOWN, max_agents (number, 0 unless CONTINUE), line (the script's output) */ }
const resultFile = label => `${OUT}/results/${label.replace(/[^A-Za-z0-9-]/g, '-')}.json`
let paused = null, usageUnknown = false, lastBatch = Promise.resolve()

async function agentOrThrow(prompt, opts) {   // a dead agent gets one retry; never skip a stage
  const file = resultFile(opts.label)
  if (DONE.has(opts.label)) return { saved_result: file }   // whoever gets this as input reads the file (see RULES)
  const task = `${prompt}\nWhen you are done, also write your result as JSON to ${file} (to a .tmp file first, then rename it).`
  const first = await agent(task, opts)
  const result = first ?? await agent(task + '\nAn earlier attempt died: read its notes file first, as unchecked leads.', opts)
  if (result === null) throw new Error(`${opts.label} died twice: launch a fresh continuation`)
  DONE.add(opts.label)
  return result
}

async function agentsThatFit(label, wanted) {   // 0 = pause
  if (usageUnknown) return wanted
  const check = await agent(`Command runner. Run this one command and report its line: bash ${J}/notes/usage.sh ${label} ${wanted} ${J}/notes/usage.log ${STOP}`,
    { label: `usage:${label}`, model: 'haiku', schema: USAGE })
  if (check?.verdict === 'UNKNOWN') { usageUnknown = true; return wanted }
  if (check?.verdict === 'CONTINUE') return Math.min(wanted, check.max_agents)
  paused = check?.line ?? 'the usage check died, as it does at a usage limit'
  return 0
}

// Runs tasks ({ prompt, opts }) in batches that fit. Returns every result in order, or null after a pause.
// One batch at a time, also across design review and finders: a check can't see what running agents will still use.
async function runInBatches(stage, tasks) {
  const results = new Map()
  let left = tasks.filter(t => !DONE.has(t.opts.label))
  for (const t of tasks) if (!left.includes(t)) results.set(t, await agentOrThrow(t.prompt, t.opts))
  while (left.length > 0) {
    const run = lastBatch.then(async () => {
      const size = paused ? 0 : await agentsThatFit(stage, Math.min(left.length, BATCH))
      const batch = left.slice(0, size)
      return { batch, batchResults: await parallel(batch.map(t => () => agentOrThrow(t.prompt, t.opts))) }
    })
    lastBatch = run.catch(() => {})
    const { batch, batchResults } = await run
    if (batch.length === 0) return null
    if (batchResults.includes(null)) throw new Error(`an agent of ${stage} died twice: launch a fresh continuation`)
    batch.forEach((t, i) => results.set(t, batchResults[i]))
    left = left.slice(batch.length)
  }
  return tasks.map(t => results.get(t))
}

// The script itself needs these results, not only the next agent: after a resume, a cheap agent reads them back.
async function load(result, schema) {
  if (!result.saved_result) return result
  const loaded = await agent(`Return the JSON in ${result.saved_result} unchanged.`, { label: 'load-result', model: 'haiku', schema })
  if (loaded === null) throw new Error(`could not read ${result.saved_result}`)
  return loaded
}

const pauseReport = () => ({ paused, done: [...DONE] })   // the session writes the PAUSED block and tells the maintainer

phase('Context')
const contextTasks = [{ prompt: `Command runner. In ${CLONE} at ${HEAD}: build each changed project; run unit tests, then again under tr-TR;
  save full logs in ${OUT}/build/; report exit codes, warning and error codes with file:line, failed tests. ${RULES}`,
  opts: { label: 'build', model: 'haiku' } },
{ prompt: `Write ${OUT}/context-map.md: PR intent (body, linked issues, intentional design decisions); the realistic
  user flows to verify; every changed symbol with callers, callees and event raisers (file:line); state machines with a transition
  table for those flows; behavior on BASE vs HEAD, including deleted lines; platform parity; upstream contracts at the pinned tag
  (permalinks); a table of every prior review thread with status and claimed fix; files not reviewed and why;
  a risk map and per-dimension plan. ${RULES}`, opts: { label: 'context' } }]
const contextResults = await runInBatches('context', contextTasks)
if (!contextResults) return pauseReport()
const [buildOut, contextOut] = contextResults
const forkCi = FORK ? (async () => {            // proves which new tests fail without the fix (SKILL.md section 3, "Exceed Copilot")
  const setup = await agentOrThrow(`Fork branch on ${FORK}: tests from ${HEAD}, library reverted to ${BASE}; push to the fork; dispatch the test workflow. ${RULES}`,
    { label: 'fork-setup', model: 'sonnet' })
  await agentOrThrow(`Watch the run in ${JSON.stringify(setup)}; save results, test reports and failed logs under ${J}/fork-notes/. ${RULES}`,
    { label: 'fork-watch', model: 'haiku' })
  return agentOrThrow(`From the raw logs in ${J}/fork-notes/: which new tests fail without the fix, and which pass anyway? ${RULES}`,
    { label: 'fork-judge' })
})() : Promise.resolve('no fork configured: new tests checked locally only')

phase('Find')
const design = DESIGN ? (async () => {   // SKILL.md section 3a, alongside the finders
  const scope = DESIGN === 'full' ? `the full diff ${BASE}..${HEAD}` : `only decisions that ${LAST}..${HEAD} adds or changes`
  const extracted = await runInBatches('design-extract', [{ prompt: `Extract the PR's significant design decisions (SKILL.md section 3a, step 1) in ${scope},
    from ${OUT}/context-map.md and the code. Notes: ${OUT}/design/decisions.md. ${RULES}`,
    opts: { label: 'design:extract', phase: 'Design', schema: DECISIONS } }])
  if (!extracted) return null
  const { decisions } = await load(extracted[0], DECISIONS)
  const designs = await runInBatches('design', decisions.flatMap(d => DESIGN_LENSES.map(l => ({ prompt: `Designer, ${l.key} lens: ${l.focus}. Work out the best design for this
      decision from its requirements and the code FIRST; only then compare it with the PR's choice. Notes: ${OUT}/design/${d.id}-${l.key}.md.
      ${JSON.stringify(d)} ${RULES}`, opts: { label: `design:${d.id}:${l.key}`, phase: 'Design' } }))))
  if (!designs) return null
  const rulings = await runInBatches('design-judge', decisions.map((d, i) => ({ prompt: `Design judge. Rule keep, small change or change; a change must be worth its cost (code, tests, docs,
        breaking impact). Note when the ruling would reverse an earlier maintainer decision. Notes: ${OUT}/design/${d.id}-judge.md.
        ${JSON.stringify({ decision: d, designs: designs.slice(i * DESIGN_LENSES.length, (i + 1) * DESIGN_LENSES.length) })} ${RULES}`,
    opts: { label: `design:${d.id}:judge`, phase: 'Design', schema: RULING } })))
  if (!rulings) return null
  const synthesis = await runInBatches('design-synthesis', [{ prompt: `Design synthesis: make these rulings consistent with each other, then write ${OUT}/design/DESIGN.md (decision,
    ruling, one-line why; the recommended design and its cost for each change). ${JSON.stringify(rulings)} ${RULES}`,
    opts: { label: 'design:synthesis', phase: 'Design' } }])
  return synthesis && { rulings, synthesis: synthesis[0] }   // Report needs each ruling's anchor, in_diff and both flags
})() : Promise.resolve('design review not run this round (SKILL.md section 3a)')
const DIMS = [ /* SKILL.md section 4 groups: { key, focus, model }: undefined (session model = judgment) for judgment items,
  'sonnet' for checklist items. Add 'prior-findings' (closure of every earlier thread) when other reviewers have commented. */
  { key: 'state-reentrancy-2', focus: '...', model: 'sonnet' } ]   // second, independent pass on the riskiest dimension
const found = await runInBatches('find', DIMS.map(d => ({ prompt: `You are one of ${DIMS.length} independent reviewers. Dimension: ${d.focus}
  Read ${OUT}/context-map.md (verify what you use), then the changed files in full. Only realistic flows (SKILL.md section 5).
  Zero findings is a fine result; never pad. Notes: ${OUT}/finder-${d.key}.md. ${RULES}`,
  opts: { label: `find:${d.key}`, model: d.model, schema: FINDING } })))
const designOut = await design   // also when the finders paused: its running agents finish and save
if (paused) return pauseReport()

phase('Verify')
const mergeResults = await runInBatches('merge', [{ prompt: `Merge findings with the same root cause; keep all evidence and the best scenario. Drop findings the ledger
  ${J}/review/ledger.json shows as resolved or rejected with a sound reason, unless the code changed since.
  Findings: ${JSON.stringify(found)} ${RULES}`, opts: { label: 'merge', schema: FINDING } }])
if (!mergeResults) return pauseReport()
const merged = await load(mergeResults[0], FINDING)
const verified = await runInBatches('verify', merged.findings.flatMap((f, i) => [
  { prompt: `REFUTE lens. State the best counter-argument first, then trace the code at ${HEAD}. Default is_real=false unless the code
    behaves as claimed. Check whether it is an intentional, documented design decision. Cite file:line; never infer behavior from
    names. Notes ${OUT}/verify-${i}-refute.md. ${JSON.stringify(f)} ${RULES}`,
    opts: { label: `refute:${i}`, schema: VERDICT } },
  { prompt: `REALISM AND SEVERITY lens. Would a real app developer write or hit this? Calibrate severity by SKILL.md section 5;
    decide blocks_approval. Notes ${OUT}/verify-${i}-realism.md. ${JSON.stringify(f)} ${RULES}`,
    opts: { label: `realism:${i}`, schema: VERDICT } },
  // High only: a REPRODUCE lens. The checklist model writes the smallest failing test on a scratch branch, the command runner
  // runs it, the judgment model reads the log.
]))   // [refute 0, realism 0, refute 1, realism 1, ...]
if (!verified) return pauseReport()

phase('Report')
const fork = await forkCi
const report = await runInBatches('report', [{ prompt: `Keep a finding only if the refute lens says is_real and severity is not Drop. Where the lenses disagree, re-read the code
  and decide, writing why. Add every change and small change design ruling as a Design finding, and the Design review table
  (SKILL.md sections 3a and 6a). Check every inline line is inside a diff hunk at ${HEAD}. Write ${OUT}/REPORT.md (verdict, findings,
  design rulings (read ${OUT}/design/DESIGN.md; each ruling's anchor and in_diff place it inline or in the body, and its two flags go in the ledger), closure of prior threads, build/test/fork-CI results, positives, dropped findings with reasons) and the drafts
  ${OUT}/body.md and ${OUT}/comments.json per SKILL.md section 6.
  Inputs: ${JSON.stringify({ merged, verified, designOut, buildOut, contextOut, fork })} ${RULES}`,
  opts: { label: 'report' } }])
return report ? report[0] : pauseReport()
```

Notes:
- `model: 'haiku'` and `'sonnet'` are Claude Code model aliases; an unset model runs on the session's model, so start the session on your judgment model. Model aliases resolve to different versions on some cloud providers; pin full model IDs there (https://code.claude.com/docs/en/model-config).
- Then the orchestrating session checks `REPORT.md` against the raw evidence, edits the drafts, validates lines and posts (SKILL.md section 6c). On a re-review round, give the finders only `git diff LAST..HEAD` plus the open ledger items (SKILL.md section 7).
- The Design phase runs alongside Find: `phase: 'Design'` puts its agents in their own progress group while the finders run.
- In the CoPilot Max Review Loop (SKILL.md section 8), the same script runs on your own PR, design review included, and stops at `REPORT.md`; nothing is posted.
