# Contribute

Thank you for helping improve this guide library.

This file explains how to contribute new guides and updates in a way that keeps the collection clear, practical, and useful.

Before drafting, read [template.md](./template.md). It is the copy-ready starting point for new guides and shows the structure, tone, and level of detail contributors should aim for.

## Basic Contribution Flow

Use the standard GitHub fork-and-pull-request workflow:

1. Fork the repository.
2. Create a branch in your fork for your change.
3. Add or edit guide files.
4. Commit your changes with a clear message.
5. Push the branch to your fork.
6. Open a pull request describing what changed and why.

If you are making a larger contribution, it helps to explain:

- which guide or section you changed
- what problem the update solves
- whether you added a new guide or rewrote an existing one
- any assumptions or limitations the reviewer should know

## Before You Start Writing

Before drafting a new guide:

1. Read [template.md](./template.md).
2. Read a few nearby guides in the same section so your writing matches the tone and depth already in the library.
3. Check whether the topic already exists.
4. Pick one clear problem to solve.
5. Decide who the guide is for.
6. Decide what the reader should be able to do differently after reading it.

Good contributions usually improve one topic clearly instead of trying to cover three loosely related issues at once.

## Where Guides Go

All guides live inside this directory and follow this general structure:

`<section>/<subsection>/<guide>.md`

Example:

`03-accounts-and-identity/02-authentication-and-credentials/01-password-manager-deployment-and-credential-hygiene.md`

Choose the section and subsection that best match the actual subject of the guide.

## Ordering And File Names

The library uses numeric prefixes to keep sections and guides in a stable order.

Examples:

- `01-foundations/`
- `01-foundations/02-preparation-and-baseline/`
- `01-foundations/02-preparation-and-baseline/01-digital-surface-audit.md`

Use the same pattern when adding new material:

- section folders: `01-`, `02-`, `03-`
- subsection folders: `01-`, `02-`, `03-`
- guide files: `01-`, `02-`, `03-`

Keep names descriptive. A good slug is specific enough that someone can tell what the guide is about from the file name alone.

## Writing Standard

The guides in this project work best when they do these things well:

1. State the problem clearly.
2. Explain who the guide is for.
3. Show a practical sequence of actions.
4. Explain how to verify the result.
5. Mention tradeoffs, failure modes, or recovery paths.
6. Use realistic examples that make the advice feel concrete.

That means a strong guide should usually include:

- a clear `#` title
- a plain-language opening
- practical scope or assumptions
- at least one real-world scenario or worked example
- concrete steps
- verification guidance
- common mistakes, tradeoffs, or rollback notes

If you are unsure how to structure a new page, start by copying [template.md](./template.md) into the right section folder and then edit it into a real guide.

## Write For Real People

Write as if the reader is smart but not deeply technical.

Good guide writing here should feel:

- calm
- practical
- clear
- concrete
- patient

Avoid writing that feels like:

- policy text
- compliance language
- internal notes
- generic security blogging
- vague best-practice slogans

If you recommend something, explain what it means in real life.

For example:

- Better: "If the same Gmail inbox resets GitHub, PayPal, and your banking alerts, that inbox is a trust anchor and should be treated as one."
- Weak: "Email security is important."

## Prefer Real Examples

The best contributions use believable examples instead of abstract advice.

Useful examples often involve things readers already recognize:

- Gmail
- Outlook
- Apple ID
- Google Account
- Chrome
- Safari
- Firefox
- Signal
- WhatsApp
- Discord
- PayPal
- Amazon
- iPhone
- Android
- Windows
- MacBook

Do not force product names where they do not help, and do not make unsupported claims. Use them when they make the guide clearer and more recognizable.

## Practical Guidance Matters

Do not stop at generic advice like:

- "use strong passwords"
- "enable 2FA"
- "be careful with phishing"
- "keep your system updated"

Explain:

- what that means
- why it matters
- what a common mistake looks like
- what a safer version looks like
- how the reader would actually apply it
- how they can check that it worked

## Code And Command Examples

If you include commands, snippets, or configuration examples:

- use realistic examples
- include enough context for the reader to understand what they are looking at
- mention risks or side effects where needed
- avoid unsafe copy-paste one-liners without explanation
- do not include real secrets, tokens, private endpoints, or personal data

Use the right language label for fenced code blocks when possible, such as:

- `bash`
- `powershell`
- `json`
- `yaml`

## Things To Avoid

Please avoid contributions that:

- duplicate an existing guide without adding real value
- stay too abstract
- rely on unexplained jargon
- read like a checklist with no explanation
- include placeholder text
- contain secrets or sensitive information
- provide guidance for illegal, abusive, or offensive activity

This library is defensive and educational. Keep contributions within that scope.

## Quick Checklist Before Opening A PR

- [ ] The title is clear and specific.
- [ ] The guide fits the right section and subsection.
- [ ] The opening explains the problem in plain English.
- [ ] The guide includes practical steps, not just theory.
- [ ] The guide includes at least one realistic example or scenario.
- [ ] The guide explains how to verify the result.
- [ ] The guide mentions mistakes, tradeoffs, or recovery where relevant.
- [ ] The writing is understandable to a beginner.
- [ ] No secrets or private information are included.

## Final Note

High-quality contributions do not need to be long for the sake of being long. They do need to be clear, useful, concrete, and trustworthy.

If you can help a reader say, "Now I understand what this means and what to do next," you are contributing in exactly the right way.
