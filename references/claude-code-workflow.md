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
- For the Workflow tool's full API, load Claude Code's bundled `/workflow-authoring` skill.

```js
export const meta = { name: 'pr-<N>-max-review-round-<K>', description: '...', phases: [
  { title: 'Context' }, { title: 'Find' }, { title: 'Design' }, { title: 'Verify' }, { title: 'Report' } ] }
const J = '<absolute path of $REVIEW_ROOT>/pr-<N>-review', CLONE = `${J}/clone`, OUT = `${J}/review/round-<K>`
const FORK = '<owner/repo of your fork, or empty>'   // fork CI runs only when this is set
const HEAD = '<full head sha>', BASE = '<merge-base sha>', LAST = '<last reviewed sha, or BASE>'
const DESIGN = '<full | delta | empty>'   // SKILL.md section 3a: 'full' in the first round that runs the design review, 'delta' when
                                          // new commits change a design decision, '' to skip
const RULES = `<SKILL.md section 9 "Rules for every agent prompt", placeholders filled>`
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

async function agentOrThrow(prompt, opts) {   // a dead agent gets one retry; never skip a stage
  const first = await agent(prompt, opts)
  if (first !== null) return first
  const second = await agent(prompt + '\nAn earlier attempt died: read its notes file first.', opts)
  if (second === null) throw new Error(`${opts?.label ?? 'agent'} died twice: launch a fresh continuation`)
  return second
}

phase('Context')
const build = agentOrThrow(`Command runner. In ${CLONE} at ${HEAD}: build each changed project; run unit tests, then again under tr-TR;
  save full logs in ${OUT}/build/; report exit codes, warning and error codes with file:line, failed tests. ${RULES}`,
  { label: 'build', model: 'haiku' })
const context = agentOrThrow(`Write ${OUT}/context-map.md: PR intent (body, linked issues, intentional design decisions); the realistic
  user flows to verify; every changed symbol with callers, callees and event raisers (file:line); state machines with a transition
  table for those flows; behavior on BASE vs HEAD, including deleted lines; platform parity; upstream contracts at the pinned tag
  (permalinks); a table of every prior review thread with status and claimed fix; files not reviewed and why;
  a risk map and per-dimension plan. ${RULES}`, { label: 'context' })
const forkCi = FORK ? (async () => {            // proves which new tests fail without the fix (SKILL.md section 3, "Exceed Copilot")
  const setup = await agentOrThrow(`Fork branch on ${FORK}: tests from ${HEAD}, library reverted to ${BASE}; push to the fork; dispatch the test workflow. ${RULES}`,
    { label: 'fork-setup', model: 'sonnet' })
  await agentOrThrow(`Watch the run in ${setup}; save results, test reports and failed logs under ${J}/fork-notes/. ${RULES}`,
    { label: 'fork-watch', model: 'haiku' })
  return agentOrThrow(`From the raw logs in ${J}/fork-notes/: which new tests fail without the fix, and which pass anyway? ${RULES}`,
    { label: 'fork-judge' })
})() : Promise.resolve('no fork configured: new tests checked locally only')
const [buildOut, contextOut] = await Promise.all([build, context])

phase('Find')
const design = DESIGN ? (async () => {   // SKILL.md section 3a, alongside the finders
  const scope = DESIGN === 'full' ? `the full diff ${BASE}..${HEAD}` : `only decisions that ${LAST}..${HEAD} adds or changes`
  const { decisions } = await agentOrThrow(`Extract the PR's significant design decisions (SKILL.md section 3a, step 1) in ${scope},
    from ${OUT}/context-map.md and the code. Notes: ${OUT}/design/decisions.md. ${RULES}`,
    { label: 'design:extract', phase: 'Design', schema: DECISIONS })
  const rulings = await pipeline(decisions,
    d => parallel(DESIGN_LENSES.map(l => () => agentOrThrow(`Designer, ${l.key} lens: ${l.focus}. Work out the best design for this
      decision from its requirements and the code FIRST; only then compare it with the PR's choice. Notes: ${OUT}/design/${d.id}-${l.key}.md.
      ${JSON.stringify(d)} ${RULES}`, { label: `design:${d.id}:${l.key}`, phase: 'Design' }))),
    (designs, d) => {
      if (designs.includes(null)) throw new Error(`a designer for ${d.id} died twice`)
      return agentOrThrow(`Design judge. Rule keep, small change or change; a change must be worth its cost (code, tests, docs,
        breaking impact). Note when the ruling would reverse an earlier maintainer decision. Notes: ${OUT}/design/${d.id}-judge.md.
        ${JSON.stringify({ decision: d, designs })} ${RULES}`, { label: `design:${d.id}:judge`, phase: 'Design', schema: RULING })
    })
  if (rulings.includes(null)) throw new Error('a design agent died twice: launch a fresh continuation')
  const synthesis = await agentOrThrow(`Design synthesis: make these rulings consistent with each other, then write ${OUT}/design/DESIGN.md (decision,
    ruling, one-line why; the recommended design and its cost for each change). ${JSON.stringify(rulings)} ${RULES}`,
    { label: 'design:synthesis', phase: 'Design' })
  return { rulings, synthesis }   // Report needs each ruling's anchor, in_diff and both flags
})() : Promise.resolve('design review not run this round (SKILL.md section 3a)')
const DIMS = [ /* SKILL.md section 4 groups: { key, focus, model }: undefined (session model = judgment) for judgment items,
  'sonnet' for checklist items. Add 'prior-findings' (closure of every earlier thread) when other reviewers have commented. */
  { key: 'state-reentrancy-2', focus: '...', model: 'sonnet' } ]   // second, independent pass on the riskiest dimension
const found = await parallel(DIMS.map(d => () => agentOrThrow(`You are one of ${DIMS.length} independent reviewers. Dimension: ${d.focus}
  Read ${OUT}/context-map.md (verify what you use), then the changed files in full. Only realistic flows (SKILL.md section 5).
  Zero findings is a fine result; never pad. Notes: ${OUT}/finder-${d.key}.md. ${RULES}`,
  { label: `find:${d.key}`, model: d.model, schema: FINDING })))

phase('Verify')
const merged = await agentOrThrow(`Merge findings with the same root cause; keep all evidence and the best scenario. Drop findings the ledger
  ${J}/review/ledger.json shows as resolved or rejected with a sound reason, unless the code changed since.
  Findings: ${JSON.stringify(found)} ${RULES}`, { label: 'merge', schema: FINDING })
const verified = await pipeline(merged.findings, (f, _o, i) => parallel([
  () => agentOrThrow(`REFUTE lens. State the best counter-argument first, then trace the code at ${HEAD}. Default is_real=false unless the code
    behaves as claimed. Check whether it is an intentional, documented design decision. Cite file:line; never infer behavior from
    names. Notes ${OUT}/verify-${i}-refute.md. ${JSON.stringify(f)} ${RULES}`,
    { label: `refute:${i}`, schema: VERDICT }),
  () => agentOrThrow(`REALISM AND SEVERITY lens. Would a real app developer write or hit this? Calibrate severity by SKILL.md section 5;
    decide blocks_approval. Notes ${OUT}/verify-${i}-realism.md. ${JSON.stringify(f)} ${RULES}`,
    { label: `realism:${i}`, schema: VERDICT }),
  // High only: a REPRODUCE lens. The checklist model writes the smallest failing test on a scratch branch, the command runner
  // runs it, the judgment model reads the log.
]))

phase('Report')
const fork = await forkCi
const designOut = await design
return agentOrThrow(`Keep a finding only if the refute lens says is_real and severity is not Drop. Where the lenses disagree, re-read the code
  and decide, writing why. Add every change and small change design ruling as a Design finding, and the Design review table
  (SKILL.md sections 3a and 6a). Check every inline line is inside a diff hunk at ${HEAD}. Write ${OUT}/REPORT.md (verdict, findings,
  design rulings (read ${OUT}/design/DESIGN.md; each ruling's anchor and in_diff place it inline or in the body, and its two flags go in the ledger), closure of prior threads, build/test/fork-CI results, positives, dropped findings with reasons) and the drafts
  ${OUT}/body.md and ${OUT}/comments.json per SKILL.md section 6.
  Inputs: ${JSON.stringify({ merged, verified, designOut, buildOut, contextOut, fork })} ${RULES}`,
  { label: 'report' })
```

Notes:
- `model: 'haiku'` and `'sonnet'` are Claude Code model aliases; an unset model runs on the session's model, so start the session on your judgment model. Model aliases resolve to different versions on some cloud providers; pin full model IDs there (https://code.claude.com/docs/en/model-config).
- Then the orchestrating session checks `REPORT.md` against the raw evidence, edits the drafts, validates lines and posts (SKILL.md section 6c). On a re-review round, give the finders only `git diff LAST..HEAD` plus the open ledger items (SKILL.md section 7).
- The Design phase runs alongside Find: `phase: 'Design'` puts its agents in their own progress group while the finders run.
- In the CoPilot Max Review Loop (SKILL.md section 8), the same script runs on your own PR, design review included, and stops at `REPORT.md`; nothing is posted.
