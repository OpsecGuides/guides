# Guide Template

Use this file as the starting point when writing a new guide for this library.

The goal of the template is not to force every guide into identical wording. The goal is to keep submissions clear, practical, and consistent with the rest of the collection.

If you are contributing for the first time, read [CONTRIBUTE.md](./CONTRIBUTE.md) before drafting.

## What A Strong Guide Looks Like Here

The strongest guides in this library usually do these things well:

1. State the problem clearly.
2. Explain who the guide is for.
3. Show a practical sequence of actions.
4. Tell the reader how to verify the result.
5. Mention tradeoffs, failure modes, or recovery paths.
6. Use real-world scenarios that make the advice feel recognizable.

Good guides do not need to be long for the sake of length. They need to be specific, operational, and honest about limitations. In this library, that usually means teaching through real behavior, not just listing best practices.

## Before You Start Writing

Use this quick check before opening a new file:

- Pick one concrete topic, not three loosely related topics.
- Decide whether the guide is beginner-oriented, intermediate, or mixed.
- Confirm the guide belongs in the section and subsection you chose.
- Look for overlap with existing guides so the new page extends the library instead of duplicating it.
- Prefer examples that reflect real behavior and real mistakes, not abstract best-practice slogans.
- Decide what you want the reader to do differently after finishing the guide.

## Recommended Guide Shape

Not every guide needs every section below in exactly this order, but this is the default shape contributors should start from:

1. Title
2. Short introduction in plain language
3. Who this guide is for
4. What the guide assumes or what environment it covers
5. Real-world scenario or motivating example
6. Practical guidance in a natural order
7. Verification checklist
8. Common mistakes, tradeoffs, or recovery notes
9. A clean ending, not a generic footer

## Copy-Paste Starter Template

Copy this block into a new guide file and then remove any sections that do not fit.

````markdown
# Guide Title

One short paragraph that explains what this guide helps the reader do, why it matters in real life, and what kind of situation it is written for.

> [!NOTE]
> Add one short note that gives the reader orientation before they begin, especially if a wrong change could cause lockout, confusion, or downtime.

## Who This Guide Is For

Explain who should read this guide first and what kind of reader you had in mind while writing it.

- New readers who need a baseline
- Experienced readers who want to review an existing workflow
- People operating under a specific constraint or risk

## What This Guide Assumes

List the assumptions that shape the advice. Keep this practical.

- What system, workflow, or environment this covers
- What level of access the reader has
- What this guide does not attempt to solve

> [!IMPORTANT]
> Mention prerequisites, account dependencies, or setup requirements before the reader starts making changes.

## A Real-World Scenario

Describe one realistic situation that explains why this guide exists. Use normal products and behavior if that makes the point clearer.

For example: a person uses the same Gmail inbox across critical accounts, changes one password after a scare, and assumes the problem is solved even though the weak recovery path is still in place.

## Step 1: Define The Current State

Explain how the reader should inspect or document the current setup before making changes.

- What to inventory
- What to screenshot or write down
- What existing trust relationships matter
- What recovery or rollback information should be saved first

## Step 2: Make The Core Changes

Describe the main changes in a clear and ordered way.

1. First action.
2. Second action.
3. Third action.

Explain what each action looks like in a real workflow. If you mention a tool, product, or account type, explain how a beginner would usually encounter it and what mistake they are trying to avoid.

## Step 3: Verify The Result

Explain how the reader confirms the change actually worked.

- What success looks like
- What unexpected behavior to watch for
- What to do if validation fails

## Worked Example

Walk through one concrete example from start to finish.

For example:

- A person is moving critical accounts out of one overloaded Gmail inbox.
- They start with email, password manager, banking, and Apple ID or Google Account first.
- They save recovery codes before turning on stronger authentication.
- They verify each account still works on a second device before moving to the next one.

## Verification Checklist

- [ ] Baseline captured before changes
- [ ] Changes applied in the intended place
- [ ] Result verified directly
- [ ] Recovery path still works
- [ ] Follow-up review scheduled

## Example Table

| Item | Why it matters | What to verify |
| --- | --- | --- |
| Recovery email | Often controls account reset | Confirm it is deliberate and still accessible |
| Trusted device | Can preserve long-lived access | Confirm old or unnecessary trust is removed |
| Backup codes | Needed during lockout or travel | Confirm they are stored safely and still current |

## Example Commands

Use code blocks when commands, config snippets, or output examples genuinely help the reader.

```bash title="baseline-check.sh" {2-3}
#!/usr/bin/env bash
echo "Record the current state first"
echo "Apply one meaningful change at a time"
```

```powershell title="review-example.ps1"
Get-Process | Select-Object -First 5
```

```yaml title="example-config.yaml" line-numbers=false
controls:
  baseline_review: true
  recovery_checked: true
```

## Common Mistakes

List the mistakes that readers are most likely to make.

- Mistake one and why it causes trouble
- Mistake two and how to avoid it
- Mistake three and what to check afterward

> [!WARNING]
> Call out actions that can cause lockout, data loss, exposure, or service interruption.

## Recovery Or Rollback Notes

Explain how to back out of the change safely, or what the reader should preserve before changing anything.

## Final Takeaway

End with the operational point the reader should remember. This should feel like the natural end of the guide, not a filler footer.

## Footnotes Example

Layered controls usually fail more gracefully than single-point fixes.[^layering]

[^layering]: Use independent controls where possible so one mistake does not become total compromise.
````

## Writing Guidance

When turning the starter template into a real guide:

- Prefer short paragraphs over giant walls of text.
- Use tables only when they genuinely help comparison or decision-making.
- Keep lists concrete and action-oriented.
- Do not include fake commands that would confuse a reader trying to learn.
- Avoid overpromising. Say when advice is conditional, incomplete, or environment-specific.
- If a change can lock a person out or break normal work, say so early.
- If a concept is easy to misunderstand, explain it in plain English before using the jargon.
- If the topic is abstract, add another example until the page feels concrete.

## Internal Linking Guidance

Use real internal links that match the library structure.

- Guide links should point to actual guide paths when the destination already exists.
- Documentation links inside this repository should use local relative links such as:
  - `[CONTRIBUTE.md](./CONTRIBUTE.md)`
  - `[template.md](./template.md)`

Do not add placeholder links that point to guides or sections that do not exist.
Do not add a generic `Next Steps` section just because the template once had one. Link related material only when it genuinely improves the guide.

## Markdown Features Used In This Library

Contributors can use:

- headings, paragraphs, lists, links, and blockquotes
- GitHub-style alerts: `NOTE`, `TIP`, `IMPORTANT`, `WARNING`, `CAUTION`
- task lists
- tables
- footnotes
- fenced code blocks with language labels

## Contributor Checklist

Before submitting a new guide, make sure:

- [ ] The title is specific and clear.
- [ ] The guide fits the chosen section and subsection.
- [ ] The opening paragraph explains the practical outcome.
- [ ] The guide explains the problem in plain English before leaning on jargon.
- [ ] The steps are actionable and not just conceptual.
- [ ] The guide uses at least one real-world example or worked scenario.
- [ ] Verification guidance is included.
- [ ] Risk, failure, or recovery notes are included where needed.
- [ ] Internal links point to real files or real guide paths.
- [ ] Code blocks use the right language label, such as `bash`, `powershell`, `json`, or `yaml`.

## Final Note

The best contributions in this library usually feel calm, precise, concrete, and usable. Aim for writing that helps a beginner move safely while still being solid enough that an experienced reader does not feel like the page wastes their time.
