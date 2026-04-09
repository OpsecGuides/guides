# Threat Modeling Yourself

Threat modeling starts with a simple question: what are you trying to protect, from whom, and under what conditions? Without that question, OpSec turns into generic advice that sounds good but often misses the real weak points.

A personal threat model does not need to be complicated. It needs to be accurate enough to help you decide what matters first. The goal is not to predict every possible attack. The goal is to identify the risks that are most plausible, most damaging, and most worth reducing now.

> [!NOTE]
> The purpose is not to predict every possible attack. The purpose is to identify the risks that are most plausible, most consequential, and most worth reducing first.

## If You Have Never Built A Threat Model Before

Start with a simpler objective: build a useful first draft in one sitting. You can improve it later.

For beginners, threat modeling often feels intimidating because it sounds like a specialist activity. It is not. You are mostly answering practical questions about your own life and work:

- What would hurt most if it went wrong?
- Who could realistically take advantage of it?
- Which weak paths are easiest to abuse today?

If you can answer those clearly, you already have a functional model.

## A 90-Minute Starter Workflow

If you want a concrete starting point, spend the first 20 minutes listing the things that would hurt most if they were lost, exposed, or taken over. That usually means your main email accounts, phone number, password manager, bank access, work account, important cloud storage, private documents, and devices.

In the next 20 minutes, ask who could realistically cause trouble in your actual life. For many beginners, that list is not mysterious. It may include scammers, phishers, someone using a password from a breach, a hostile ex-partner, a nosy acquaintance, or an employer or service provider with more visibility than expected.

Then spend another 20 minutes connecting the two. Which easy path would those people or systems use first? A fake Gmail login page? A reused password on an old forum? A phone number still tied to critical recovery? A lost iPhone or MacBook still trusted by major accounts?

Use the remaining time to rank the top problems and choose the first few fixes. That is enough to move from vague anxiety to a useful plan.

## Why This Matters

Generic security advice fails when it ignores context. A control that is smart for one person may be noise for another. A workflow that is safe in one environment may be a problem in another.

Threat modeling fixes that by making the environment specific. It helps you decide:

| Threat modeling helps you decide | Why it matters |
| --- | --- |
| Which assets matter most | Lets you focus on the things that would hurt most if exposed or lost. |
| Which adversaries are realistic | Prevents wasted effort on unlikely scenarios. |
| Which exposure paths deserve attention first | Shows where problems are most likely to start. |
| Which controls are worth the cost | Keeps the work proportional to the risk. |
| Which risks you can accept for now | Prevents low-value worries from taking over the plan. |

Without a model, people usually do one of two things. They either underreact and protect obvious targets badly, or they overreact and spend time on dramatic but unlikely scenarios while routine exposures remain untouched.

## What A Personal Threat Model Is

A personal threat model is just a clear description of what matters to you, why it matters, who might realistically interfere with it, how they could reach it, and what would happen if they succeeded. That is all. It does not need a formal chart, security jargon, or special software.

For example, "my Gmail matters because it resets other accounts" is part of a threat model. So is "my phone number matters because banks, Signal, and Google recovery still depend on it." So is "my private photo archive matters because it contains children, home details, and years of family history." These are simple statements, but they lead directly to better decisions.

## What You Are Actually Protecting

Most beginners start by thinking only about accounts, but an asset is anything that would matter if it were exposed, altered, misused, or lost. That includes obvious things like Gmail, Outlook, Apple ID, Google Drive, Dropbox, a bank account, or GitHub. It also includes less obvious things like your phone number, private messages, contact list, browsing history, family photos, home address, travel routines, work reputation, and the devices that approve sign-ins for everything else.

This matters because some assets are valuable not because they hold money or secrets directly, but because they give leverage. A contact list can support impersonation. A photo library can reveal children’s names, your home, or your schedule. A trusted phone can approve logins that bypass a password. A quiet recovery inbox can matter more than the cloud service you are emotionally focused on.

## Step 1: Define The Asset In Practical Terms

For each asset, write down:

| For each asset, write down | What to capture |
| --- | --- |
| What it is | The actual item, not a vague label. |
| Why it matters | The consequence if it is exposed, altered, or lost. |
| Who depends on it | You, your team, your work, or your recovery path. |
| What happens if it is exposed | The real-world effect, not just the technical outcome. |
| What happens if it is altered or lost | What breaks next and how far the damage spreads. |

This is the difference between "email account" and "primary email account used for resets, private correspondence, and service notifications." The second version is easier to prioritize because it tells you what role the asset actually plays.

## Step 2: Identify Realistic Adversaries

Threat models become useful when they are concrete. Avoid designing around the most dramatic possible attacker unless there is a real reason to do so.

| Example adversary | Why they matter |
| --- | --- |
| Opportunistic attacker with leaked credentials | Often the most likely problem if passwords are reused. |
| Scammer trying to impersonate trusted contacts | Can use social context to get around weak verification. |
| Harasser, stalker, or hostile acquaintance | Already knows personal details and may not need technical skill. |
| Employer, client, or partner with too much visibility | Can correlate activity you thought was separate. |
| Platform or service provider | Can see patterns at scale, even without direct access. |
| Criminal group looking for exposed systems | Usually starts with the easiest reachable path. |

The goal is not to label everyone an adversary. The goal is to understand who has motive, who has capability, and who has enough visibility to create risk even without direct access.

## Step 3: Understand What Each Adversary Can Actually Do

A useful threat model does not stop at naming an adversary. It asks what that adversary can realistically do.

For each one, consider:

| For each one, consider | What you are checking |
| --- | --- |
| What can they already observe? | Public data, metadata, visible behavior, and obvious identifiers. |
| What information do they already have? | Reused names, old contacts, leaked details, or prior access. |
| What access path would they likely try first? | The cheapest and most reliable route. |
| How much effort would they spend? | Whether the threat is routine or highly targeted. |
| What constraints limit them? | Time, access, trust, visibility, or technical skill. |

This step keeps the model realistic. A person who can see your public schedule and knows your email address is a different risk than a person who already has access to a trusted device or recovery channel.

## Step 4: Map Exposure Paths

Once the assets and adversaries are defined, map the paths between them. This is where the model becomes operational.

| Exposure path | Example |
| --- | --- |
| Public profiles and discoverable identifiers | A username reused across social, work, and admin services. |
| Reused usernames, aliases, or contact details | One identity links multiple accounts together. |
| Recovery email addresses and phone numbers | A weak inbox or number becomes a reset path. |
| Shared devices and local storage | A device with broad trust can expose more than the account itself. |
| Synced cloud folders and backups | Copies spread far beyond the original location. |
| Messaging metadata and social graph visibility | Who talks to whom becomes part of the risk. |
| Workflows that mix public-facing and sensitive activity | Correlation becomes easier and mistakes become more likely. |
| Location sharing, timing patterns, and travel routines | Someone can predict where you are or when you will respond. |
| Trusted third parties with delegated access | Another system or person can reach your data through a side path. |

When mapping exposure, focus on the whole path, not only the final system. A compromise rarely starts at the most sensitive point. It starts at the reachable edge that leads inward.

## Step 5: Rank Risk With A Simple Method

You do not need a formal scoring system to get value from threat modeling. A simple ranking based on impact, likelihood, and exposure is usually enough.

### Impact

If the asset is exposed, altered, or lost, how serious is the consequence?

| Impact question | What to think about |
| --- | --- |
| Does this create financial loss? | Direct cost, recovery cost, or downstream cost. |
| Does this expose other assets? | Whether one compromise opens the door to more. |
| Does this harm safety, privacy, credibility, or continuity? | Whether the damage affects more than one area. |
| Is the effect temporary or long-lasting? | Whether you can recover quickly or not. |

### Likelihood

How plausible is the threat in your actual environment?

| Likelihood question | What to think about |
| --- | --- |
| Has this kind of exposure happened before? | Past incidents usually predict future risk. |
| Is the asset already visible or easy to reach? | Easy targets are attacked first. |
| Does an adversary have a clear reason to target it? | Motivation matters. |
| Does the attack require unusual effort or only routine mistakes? | Routine mistakes are much more likely. |

### Exposure

How reachable is the asset today?

| Exposure question | What to think about |
| --- | --- |
| Is it tied to public identifiers? | Public links make correlation easier. |
| Is it recoverable through weaker systems? | Recovery often becomes the real attack path. |
| Is it accessed from many places? | More touchpoints usually means more risk. |
| Is it mixed with low-trust workflows? | Shared paths reduce the value of the control. |

High-impact, high-likelihood, and high-exposure items should rise to the top. Low-impact items can wait even if they are interesting.

## A Practical Example

Consider a simple example:

Take a primary email account. On the surface it is just "where mail goes." In real life it may also receive password resets, login alerts, bank notices, school or work communication, photo-sharing invitations, and security warnings. If it is a Gmail or Outlook account tied to many other services, it can quietly become the control point for your whole digital life.

Now think about who might realistically target it. A scammer may send a fake "your mailbox is full" message. Someone using a leaked password from an old site may try the same password on Gmail. A hostile person who knows your birthday, old phone number, or recovery email may try to abuse support or recovery flows. None of that requires a movie-style adversary. It only requires a weak enough path.

That is why threat modeling changes priorities. Even before you choose tools, it becomes obvious that the primary inbox is not just another app. It is a trust anchor and should be treated like one.

## Step 6: Turn The Model Into Priorities

The model only matters if it changes what you do next.

| Good priority | What it looks like |
| --- | --- |
| Narrow enough to act on | You can start without boiling the ocean. |
| Ordered by real risk | The first fixes matter most. |
| Easy to explain | Someone else can understand the logic. |
| Stable enough to remain useful | It stays relevant long enough to guide real work. |

A practical priority statement might look like this:

| Priority order | Action |
| --- | --- |
| First | Reduce exposure around the accounts and workflows that can reset or control other systems. |
| Second | Separate sensitive activity from routine or public activity where correlation creates risk. |
| Third | Reduce visibility around behavioral patterns that make targeting easier. |

That is much more useful than a long list of unranked concerns.

## Worked Example: Gmail, GitHub, And A Small Cloud Server

Consider a freelancer who uses Gmail for recovery, GitHub for code, Stripe for payments, and a DigitalOcean or Hetzner VPS to host a client demo. If an attacker gets into GitHub, the immediate loss might be code. If they get into Gmail, they may reset GitHub, Stripe, cloud access, and client communications in sequence. That means the inbox is the Tier 1 asset even if the person feels most attached to the server.

| Asset | Real consequence |
| --- | --- |
| Gmail | Recovery control over GitHub, Stripe, and client accounts |
| GitHub | Private code, deployment tokens, reputation, and supply-chain risk |
| VPS account | Live services, logs, keys, and customer data exposure |
| Phone number | SMS recovery, Signal registration, and support verification |

This kind of example keeps the model honest. People often think first about the "technical" asset and miss the quieter control points that actually decide who can recover or impersonate the rest.

## A Beginner-Friendly Worksheet Example

If blank pages slow you down, use this format and fill it quickly.

```text
Asset:
Why it matters:
Who might target or misuse it:
Most likely exposure path:
Impact (low/medium/high):
Likelihood (low/medium/high):
Exposure (low/medium/high):
First control improvement:
Owner:
Review date:
```

Filled example:

- Asset: Primary email account
- Why it matters: Resets other accounts and receives sensitive communication
- Who might target or misuse it: Opportunistic attacker, scammer, known contact
- Most likely exposure path: Weak recovery plus reused identifier
- Impact: High
- Likelihood: Medium to high
- Exposure: High
- First control improvement: Tighten recovery and remove stale sessions
- Owner: Me
- Review date: 2026-04-15

Repeated across your top assets, this worksheet creates a clear action queue.

## Common Mistakes

The same modeling mistakes appear often:

| Mistake | Why it hurts |
| --- | --- |
| Modeling imaginary adversaries while ignoring routine ones | Leads to effort spent in the wrong place. |
| Treating every asset as equally important | Makes prioritization impossible. |
| Ignoring indirect exposure such as metadata and recovery paths | Misses the weak points attackers often use first. |
| Failing to distinguish between observation, access, and control | Blurs the actual level of risk. |
| Writing a model once and never revisiting it | Lets the model drift away from reality. |
| Turning the model into an anxiety exercise | Produces stress instead of useful action. |

The fix is to keep the model grounded. If a scenario is unlikely, expensive for the adversary, and low impact even if it occurs, it should not displace more plausible problems.

## Review The Model When The Environment Changes

A threat model is not a one-time document. Review it when:

| Review trigger | Why it matters |
| --- | --- |
| You take on a new role or public profile | Your exposure and value change. |
| You begin handling more sensitive information | The stakes are different now. |
| You change primary devices, services, or identity workflows | Your trust paths may have changed. |
| A trust relationship changes | A path that used to be safe may no longer be. |
| A close call or security incident reveals a new path | Reality has already shown you a gap. |

The purpose of review is not paperwork. It is to make sure your priorities still match reality.

## What A Useful Output Looks Like

At the end of this exercise, you should be able to produce a short, defensible summary:

| Defensible summary output | Meaning |
| --- | --- |
| These are the assets that matter most | The things that would hurt most if exposed or lost. |
| These are the most realistic adversaries | The threats you actually need to plan around. |
| These are the easiest or most likely exposure paths | The places where the risk is most reachable. |
| These are the first risks worth reducing | The work you should do first. |
| These are the lower-priority concerns that can wait | The items that should not distract you yet. |

If you can explain your model in those terms, it is already useful. It does not need to be exhaustive to guide the next stage well.

## Beginner And Advanced Focus

| If you are new | If you are experienced |
| --- | --- |
| Keep the model short, practical, and tied to your top 5 to 10 assets. | Add deeper dependency mapping, trust boundaries, and adversary capability assumptions. |
| Revisit it after major changes or close calls. | Integrate model review into formal change and incident processes. |
| Prioritize three concrete fixes, not a long wish list. | Prioritize control coverage and drift detection across high-value assets. |

## A Simple Threat Model You Can Actually Write Down

Beginners often freeze because "threat model" sounds formal. In practice, a useful first version can fit on one page.

Try writing it like this:

| Question | Example answer |
| --- | --- |
| What do I most need to protect? | Gmail, Apple ID, bank access, phone number, family photos, work account |
| Who am I realistically worried about? | Phishing scams, account thieves using breached passwords, abusive ex-partner, nosy contact, casual device thief |
| How could they reach me? | Email, SMS, fake Google or Microsoft login pages, social media DMs, stolen laptop, carrier account changes |
| What would hurt most? | Losing the main email, losing access to the phone number, exposed address, exposed family photos, bank fraud |
| What are the first fixes? | Unique passwords, MFA, recovery cleanup, device encryption, separate browser contexts |

This is enough to start. A beginner does not need a perfect adversary matrix before changing bad defaults.

One very common example is a person who uses Gmail for everything, stores password reset messages in that inbox, signs in to Chrome with the same account, and uses the same phone number for WhatsApp, banking alerts, and account recovery. Their threat model is not "nation-state surveillance." It is that one convincing phishing page or one successful carrier issue could open too many doors at once.

## If You Already Had A Security Scare

People often take threat modeling seriously only after something goes wrong. That is fine. A scare can be turned into a very useful map if you review it carefully.

Suppose you clicked a fake Dropbox login page sent by email. Or you entered a Microsoft 365 password into a lookalike page after being told your mailbox was full. Or your phone carrier suddenly sent a password reset text you did not request. Those are not random stories. They are clues about the paths your real environment exposes.

Turn the scare into five notes:

1. What exact system was targeted: Gmail, Outlook, Apple ID, bank login, Discord, GitHub, or something else?
2. How did the attacker reach you: email, text, phone call, DM, shared document, or fake support contact?
3. What made the attempt believable: urgency, familiar branding, a real contact, a real invoice, or a device already signed in?
4. What would have been exposed if it succeeded?
5. Which one change would have made the attack harder?

For example, if a fake PayPal email worked because you tapped a link from your phone while distracted, the fix may be less about malware and more about a new rule: open banks, PayPal, and Apple ID only through the app or your own bookmark, never from an email. If a Discord DM sent you to a fake GitHub login while your main browser already held privileged sessions, the fix may be browser separation plus phishing-resistant MFA on GitHub.

That is threat modeling at its most useful. It takes a scary event and turns it into a practical design change.
