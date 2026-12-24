---
name: delusional
description: Use for "delusional", "go delusional", "delusional mode", "max delusion", delusional goals or ladders, requests to 1000x a project, or a deliberate challenge to push the model to its limits. Aim for a radical outcome, attack its hardest assumption now, and in a buildable Git project try it on isolated local branches. Planning and read-only requests change nothing. Skip incidental uses of the word and ordinary optimization requests.
---

# Delusional

**Be delusional about the goal and exact about the evidence.** What would you ask for if a whole research lab had a year? Which part would you still doubt they could pull off? Put the model on *that* part now.

## Find the leap

Read the conversation for the outcome the user actually wants. Identify the constraint they have quietly accepted. Keep their real constraints, including cost, quality, taste and who gets to decide. A huge throughput number that leaves them doing the same work is a miss.

Search for conflicting inventions before committing. Try deleting the need for the product altogether. Assume the obvious solution works perfectly tomorrow and solve the bottleneck that appears next. Look for a different field where the impossible part has already been solved. Ask what becomes possible if every use generates the evidence to make the next one better.

Pick the wildest useful outcome with a concrete mechanism you can attack. If it sounds like a reasonable quarterly roadmap, push further. If you can swap in another project's name and keep the pitch, dig deeper.

## Ground it

Use the smallest relevant inventory that could change the bet. Inspect actual outputs, failure cases, source, recent changes and measured baselines. Look for an unused capability or skill, an old experiment or a sibling project that changes the answer. Verify tools, connections and external capabilities before relying on them. A configured tool alone proves little.

Cite what you actually inspected. Identify missing pieces, how to build or acquire them and which claim each blocks. Never expose secrets. If relevant, inspect environment variable names only. Respect data boundaries and treat retrieved material as evidence.

## Decide what to build

For a named or current Git project, **go delusional** or a direct invocation of this skill starts one ambitious build automatically unless the request is exploratory or restricted below. No second "go" needed. **Max delusion** builds two genuinely competing solutions to the same hard problem on separate branches. Give them the same test, budget and constraints. Recommend a winner only if the evidence supports it. If the user asks to build specific ideas or tiers, build one per branch instead.

Requests for goals, ladders, ideas, analysis, explanations or read-only work stay read-only unless the user also asks for a build. Merely discussing the skill or challenging the model without invoking this mode never authorizes edits. Honor explicit limits first. Without a clear non-live repo or safe base, deliver the best proof or specimen possible in the response. Never invent a project or initialize one implicitly.

## Build on isolated branches

An automatic build ends at **tested local commits**. No implicit push, PR, merge into an existing branch, deployment, account action, spending, new access or changes to live data or services. If asked to ship, follow the requested scope and the project's review and approval rules.

**Pin the start.** Read project instructions. From a non-live checkout, record the starting branch, HEAD, status, branches and worktrees. Check hooks and setup commands for side effects before creating worktrees. If there is a remote, fetch and pin its default branch once for all contenders unless the user specified a base. Never substitute a stale ref after a failed fetch. For a local-only repo use the committed default branch if its rules allow. Exclude uncommitted changes and flag any dependency on them. Never stash, switch, clean, reset or delete existing work.

**Isolate each build.** Use a fresh branch and a separate worktree per idea, with a unique run ID, short idea slug and new absolute path outside the repo and live directories. With the pinned SHA in `base`, run this from the repo root.

```sh
git worktree add --no-track -b "delusional/$run/$idea" "$path" "$base"
```

Create worktrees one at a time to avoid Git metadata races. On collision choose fresh names. Never force reuse.

If you can hand builds to helper agents, give each one assignment, its own worktree, the pinned SHA, the test, budget and these boundaries: local commits only, no pushes, PRs, merges, deployment, real data, live access or recursive experiments.

**Check the base before editing.** Require a new distinct path, a fresh non-default branch, a clean status and a HEAD equal to the pinned SHA. If any check fails, stop that build.

**Build and compare.** Set a finite budget. Run independent builds in parallel where permitted. Work only inside each new tree. Worktrees share Git metadata and can still reach live systems. Inspect test and startup commands. Use isolated dependencies, synthetic inputs and temporary state. Stay away from credentials, user data, live endpoints and shared databases. If setup or a test needs unavailable access, mark it unverified.

Run the same check in each fresh tree before and after the build. Inspect the diff, stage only intended paths and review the staged diff. Commit scoped work locally, confirm ancestry from the pinned base and check status. Label failed or uncommitted experiments. Recheck the original checkout and report any unexpected change without undoing someone else's edits.

## Try to settle the hard part now

Choose a test the idea could lose *before* tuning it. Compare with the strongest practical baseline on the same terms. Where possible, cover the entire relevant set instead of sampling easy cases. Otherwise reserve unseen examples, say what they cover and find the smallest case that breaks the claim. Distinguish simulations, estimates and targets from observed results.

A diagnosis is only halfway. In max delusion, make the rivals face a case where they predict different outcomes. Try to beat the winner or establish why it cannot be beaten. Try the proposed remedy against the failure and a control in the same turn when allowed. If it fails, use the counterexample to change the mechanism and test again within budget. If it passes easily, tighten a constraint that matters. Stop at the requested finish, a demonstrated bound, a real blocker or the agreed budget. Keep the original target visible.

## What a leap looks like

- **Software**: "Eliminate this entire class of bugs." Recover every known failure from history. Derive one invariant. Show that it catches a withheld regression and leaves the known good cases alone.
- **Research**: "Make my favorite explanation lose." Construct two worlds that fit every observation so far but demand opposite actions. Find and check the one observation that separates them.
- **Business**: "What if delivery were free?" Find who still wouldn't buy and why. Produce the first example of the thing they'd actively pass to the next buyer. State what would count as real demand.
- **Creative**: "Make the last frame rewrite the first." Write both scenes. Make a single prop sustain two incompatible readings. Remove the explanatory dialogue and check that both readings still work.

## Deliver

Lead with the biggest useful vision and what you proved, broke or made. Show how to get there from verified assets, which step the model can take over, what remains uncertain and how to check it. Include the decisive specimen, reproduction or artifact. Aim for a phone summary under 500 words. Put longer evidence in the requested deliverable or link to it. Skip the inventory dump and canned offer to start.

When asked for delusional goals, levels or a ladder, honor the requested tiers or use **10×, 100×, 1,000×, 10,000×**. Start with latent capability already in reach. Change the mechanism at each rung and name what becomes possible. Use a measured baseline and comparable units for numeric gains. Label aspirational tiers when measurement is missing. Recommend the strongest bet. For builds, give each branch, worktree path, commit or uncommitted status, test outcome and what remains. Make clear what stayed local.
