# Designing An Account Compartmentation Model

Account compartmentation is the practice of deciding which identities should share trust and which ones should not. It is one of the most useful OpSec skills because it prevents a single weak point from becoming a chain reaction across personal life, work, recovery, finance, and public presence.

If you do this well, one compromise does not automatically expose everything else. If you do it badly, the same email inbox, phone number, password reset path, browser session, and recovery workflow quietly control your entire environment.

> [!IMPORTANT]
> Compartmentation is not about making everything separate for aesthetic reasons. It is about drawing boundaries where failure would otherwise spread.

## What This Guide Is For

This guide is for:

- People who currently use one or two identities for almost everything
- Readers trying to clean up a mixed personal and professional setup
- People who need stronger separation between public, private, and administrative activity
- Experienced operators who want a more deliberate identity model instead of ad hoc account sprawl

It is not a guide for maximum anonymity at any cost. It is a guide for building a usable separation model that survives normal life.

## Why Compartmentation Matters

Most people do not lose control because one password was weak in isolation. They lose control because too many important things are tied to the same trust anchor. One inbox resets everything. One browser profile holds banking, social media, shopping, and admin sessions together. One phone number is used for WhatsApp, SMS recovery, Apple ID, Google recovery, and public contact. One identity becomes the center of gravity for far too much.

Compartmentation lowers blast radius. In plain English, that means one problem is less likely to turn into five problems at once. It also makes your own life easier. When each identity has a clear purpose, you can tell what belongs where, what should never mix, and what needs the most care.

## A Real-World Scenario

Consider a very common setup:

| Existing behavior | Hidden consequence |
| --- | --- |
| One Gmail address is used for social media, banking, shopping, work, GitHub, cloud admin, and password resets | The inbox becomes the real control plane for everything |
| The same phone number is used for MFA, recovery, and public contact | One number now links many parts of life together |
| The same browser is used for personal browsing and admin consoles | Session theft, malware, or simple confusion affects high-trust access too |
| The same username pattern appears across forums, subscriptions, and public profiles | Linking identities becomes much easier |

Nothing here looks dramatic in isolation. Together, it creates a system where one compromise, one support interaction, or one bad session can create broad exposure.

## What A Good Compartmentation Model Should Achieve

At minimum, the model should answer four questions clearly:

1. Which identity controls recovery?
2. Which identity handles public-facing activity?
3. Which identity handles administration or elevated access?
4. Which identities must never share routine workflows?

In practice, this usually means drawing lines between a few major roles: a recovery identity, an admin identity, a financial identity, a work identity, a daily personal identity, and sometimes a public or pseudonymous identity. Not every reader needs all of those as separate accounts on day one. The real test is whether you can explain why two things share trust, not just why they ended up in the same inbox out of habit.

## Start With Trust Tiers, Not With Email Addresses

The simplest way to design the model is to classify activity by consequence:

| Tier | Meaning | Example |
| --- | --- | --- |
| Tier 1 | High-trust accounts that can recover, administer, or broadly expose other systems | Primary email, password manager, admin consoles |
| Tier 2 | Sensitive accounts with financial, legal, private, or professional consequences | Banking, payroll, work identity, cloud storage |
| Tier 3 | Routine or public-facing accounts with lower direct impact | Forums, newsletters, shopping, community platforms |

Build the compartments around those tiers. Do not begin by asking, "How many email aliases can I create?" Begin by asking, "What would hurt if these things were connected?"

## A Practical Baseline Model

For many readers, a sustainable starting model is simpler than it sounds. Keep one quieter recovery lane for your most important resets and the password manager. Keep your ordinary personal lane for daily email, shopping, routine apps, and subscriptions. Keep admin activity out of that normal browsing context. Keep public signups and low-trust mailing lists away from the accounts that matter most. Keep work identity from quietly becoming your personal recovery system.

This is not the only valid model, but it is a practical one. It helps beginners stop treating every new account as "just another login" and start asking which trust lane that account really belongs in.

> [!TIP]
> If you cannot explain why two services belong in the same compartment, they probably should not share one by default.

## Step 1: Map What Exists Today

Before changing anything, inventory the current state.

Record:

- Primary email addresses
- Recovery emails and phone numbers
- Password manager ownership
- Admin-capable accounts
- Financial accounts
- Public-facing profiles
- Work accounts
- Accounts that share usernames, aliases, or browser sessions

Then mark the current problems:

| Inventory question | Why it matters |
| --- | --- |
| Which inbox can reset multiple unrelated accounts? | That inbox has outsized control |
| Which account types are mixed in one browser or device workflow? | Sessions and trust bleed happen there |
| Which phone numbers or aliases appear across compartments? | They create correlation and recovery risk |
| Which identities are reused in public and private contexts? | They weaken separation even without compromise |

You cannot compartmentalize well if you do not know where the current boundaries actually are.

## Step 2: Define Which Boundaries Matter Most

Not every boundary matters equally on day one. The first high-value separation is usually between recovery and public exposure. After that, admin versus daily browsing often matters a lot. Financial accounts deserve stronger isolation than casual services. Work and personal identity deserve clearer boundaries than most people give them. If pseudonymity matters for your life, that line deserves attention too.

If you are new to this, do not redesign everything in a single week. Fix the overlaps that would create the biggest chain reaction first.

## Step 3: Assign Each Compartment Its Own Anchors

A compartment is only real if it has distinct anchors.

Those anchors usually include:

| Anchor type | Examples |
| --- | --- |
| Sign-in email | Primary login address for the compartment |
| Recovery path | Backup email, backup codes, documented recovery process |
| MFA method | Authenticator app, security key, or another intentional factor |
| Browser context | Dedicated browser profile or separate browsing workflow |
| Device context, when needed | Separate device, VM, or restricted-use workstation for admin or sensitive work |

If two compartments still share the same reset path, browser session, or device trust without a good reason, the separation is weaker than it looks.

## Step 4: Reduce Silent Cross-Links

Even when credentials are separate, identities still get linked through behavior.

Watch for:

| Cross-link source | Example |
| --- | --- |
| Shared usernames | Same handle used across public and private services |
| Shared profile data | Reused photos, bios, recovery emails, or contact details |
| Shared sessions | Same browser profile used across unrelated trust levels |
| Shared support channels | One inbox or one phone number used for many account recoveries |
| Shared habits | Posting at the same times, with the same style, from the same platforms |

Technical separation matters, but so does operational separation.

## Step 5: Keep The Model Maintainable

Over-compartmentation is a real failure mode. Too many identities create confusion, drift, stale recovery methods, and insecure shortcuts.

A maintainable model usually has these qualities:

| Maintainable practice | Why it works |
| --- | --- |
| Each compartment has a clear purpose | You know when a new service belongs there or not |
| High-trust compartments are few and deliberate | Fewer critical things are easier to review well |
| Recovery is documented | You do not guess under stress |
| The model is written down | Future cleanup becomes possible |
| Exceptions are visible | Temporary decisions do not become permanent by accident |

If the system only works when you remember every detail perfectly, it is too fragile.

## Worked Example: One Gmail Inbox Running Personal Life, GitHub, And Banking

This is where compartmentation becomes real for most people: one Gmail inbox handles personal mail, GitHub notifications, bank alerts, password resets, newsletter signups, and recovery for a Microsoft account. The same Chrome profile is used for shopping, GitHub, and an occasional cloud console. The user technically has different passwords, but the real system still has one center of gravity.

| Weak pattern | Better pattern |
| --- | --- |
| Gmail is both the public inbox and the recovery core | Recovery mail is kept narrow and deliberately separated from public signups |
| GitHub, banking, and personal browsing share one browser context | Higher-trust work gets its own browser profile or workflow |
| The same phone number supports MFA, recovery, and public contact | Number use is separated where the consequence justifies it |
| New services get added wherever convenient | Every new service is assigned to a compartment on purpose |

This is what compartmentation is trying to solve. It is not aesthetic separation. It is reducing how many unrelated parts of life can fail together.

## Verification Checklist

Use this before considering the model stable:

| Check | Verify |
| --- | --- |
| Recovery core | Primary recovery email and password manager are not used for public signups |
| Admin separation | Elevated accounts do not share routine browsing by default |
| Financial separation | Banking and billing do not rely on casual or public-facing trust anchors |
| Public compartment | Low-trust services do not share the most important recovery paths |
| Documentation | The compartments and their purpose are written down |
| Browser and session hygiene | Separate browser profiles or workflows exist where needed |

## Common Mistakes

| Mistake | Why it hurts |
| --- | --- |
| Creating many compartments with no clear model | Complexity increases without real protection |
| Keeping one inbox as the hidden recovery path for everything | The real blast radius stays unchanged |
| Separating credentials but not sessions or browsers | Trust still bleeds across workflows |
| Using public-facing identifiers in high-trust environments | Correlation becomes easier |
| Ignoring maintenance | A clean model decays quickly if new services get added casually |

## A Good First Migration Order

If you are redesigning an already-messy setup, this order works well:

1. Stabilize the recovery compartment.
2. Separate administrative identities from daily use.
3. Move financial accounts onto deliberate anchors.
4. Create a public or low-trust compartment for ordinary signups.
5. Review real-name and pseudonymous overlap.
6. Record the final structure and schedule a review.

## A Beginner-Friendly Account Map

Beginners often think compartmentation means dozens of accounts and impossible memory work. A better way to picture it is as a small number of lanes with different consequences.

One workable map for many people looks like this:

| Lane | Real-world examples |
| --- | --- |
| Recovery lane | Quiet Gmail, Proton Mail, or Outlook inbox used for password resets, password manager, Apple ID, Google, Microsoft |
| Daily lane | Ordinary personal email, shopping, streaming, Discord, Reddit, food delivery, newsletters |
| Financial lane | Banking, PayPal, tax portal, payment apps, payroll, brokerage |
| Admin lane | GitHub admin, cloud dashboards, router admin, domain registrar, Microsoft 365 admin, Google Admin |
| Public lane | Mailing lists, public profile contact, giveaways, forums, community signups |

The point is not that every person needs every lane. The point is that Amazon, GitHub admin, bank access, and a public newsletter signup should not all quietly depend on the same inbox, same browser session, and same phone number unless you have consciously decided that risk is acceptable.

## How To Migrate Without Chaos

The mistake many beginners make is trying to move everything into compartments in one night. That usually leads to missed recovery settings, forgotten aliases, and lockouts.

A safer migration order is:

1. Stabilize the recovery lane first.
2. Move financial and admin accounts next because their consequences are high.
3. Move public and low-trust signups later, because they are noisy but less critical.

As you migrate, keep a short note:

- Which inbox now owns recovery for Google, Apple, Microsoft, and the password manager
- Which browser profile holds finance or admin sessions
- Which phone number still appears in high-trust recovery paths
- Which public services still reuse a high-trust handle or email

That note turns compartmentation from a clever idea into an operating model you can actually maintain.
