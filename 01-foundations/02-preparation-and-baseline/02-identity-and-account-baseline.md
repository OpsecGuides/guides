# Identity And Account Baseline

Identity controls are usually the fastest way to reduce meaningful risk because they determine who gets access in the first place. If an attacker can reuse a password, abuse a reset flow, inherit a stale privilege, or continue using an old session, strong controls elsewhere may not matter.

This guide turns the audit from the previous step into a working identity baseline. The goal is not to create a perfect account model in one pass. The goal is to remove the most common failure modes first, make trust more intentional, and create a standard that can be maintained over time.

> [!IMPORTANT]
> Identity is often the control plane for everything else.

## If You Are Starting From Zero

If you are new to this topic, identity work can feel overwhelming because it touches almost everything at once. The key is to work in priority order instead of trying to fix every account in one day.

Start with the accounts that can recover or control other accounts. In most environments, this means your primary email, password manager, and any admin-capable accounts. Once those are stable, the rest becomes much easier.

It may help to keep these plain-language definitions in mind:

A credential is the secret you use to sign in, usually a password or passphrase. MFA means there is a second proof of identity beyond the password, such as an authenticator app code, security key, or approval on a trusted device. A recovery path is the fallback route that gets you back in when normal sign-in fails. A session is the "still logged in" state that continues after you already authenticated. Delegated access means another app or service is allowed to act on your account.

## Why This Matters

Identity is often the control plane for everything else. Email resets accounts. Password managers unlock other credentials. Administrative identities change policy. Cloud consoles grant broad reach. Weakness in this layer tends to spread outward.

That is why identity work should happen before deeper device and network work. When the identity layer is unstable, later improvements are easier to bypass and harder to trust.

A practical way to think about the baseline is this: if someone got the wrong account, the wrong session, or the wrong recovery path, how much could they do before you noticed? The baseline should reduce that answer as much as possible.

## What The Baseline Must Achieve

At a practical level, the baseline has to do five things. It has to stop password reuse from turning one leak into many account takeovers. It has to make high-value accounts harder to steal with a single password. It has to make recovery paths deliberate instead of accidental. It has to keep broad privileges from hiding inside old admin groups, shared accounts, or forgotten app grants. And it has to stop stale sessions and remembered devices from living forever after your security settings changed.

These are not advanced or enterprise-only goals. They are the ordinary conditions that keep everyday account problems from becoming full digital lockouts.

> [!TIP]
> If the account can reset, administer, or broadly expose other systems, treat it as a Tier 1 account even if it is not used every day.

## If You Can Only Do Five Things First

When time is limited, do these in order:

1. Secure your primary email with a unique password and strong MFA.
2. Secure your password manager as a crown-jewel account.
3. Remove password reuse from Tier 1 accounts.
4. Review and tighten recovery methods on high-trust accounts.
5. Revoke stale sessions, remembered devices, and old app grants.

This alone removes many high-frequency account takeover paths.

## Step 1: Establish A System Of Record

Before you change credentials, define how account information will be managed.

For most people, that means choosing one password manager or another secure record as the place where account truth lives. The point is not just convenience. The point is to stop account information from being scattered across Chrome, Safari, email threads, screenshots, sticky notes, and memory.

For each important account, you want to know a few basic things: what the account is for, what email or username signs in, whether the password is unique, what kind of MFA it uses, how recovery works, and whether the account has any special power such as admin access, billing authority, or the ability to reset other systems.

It also helps to sort accounts into simple trust levels. Tier 1 accounts are the ones that can recover or control the rest, such as your main inbox, Apple ID, Google account, Microsoft account, password manager, or an admin console. Tier 2 accounts are still sensitive, such as banks, payroll, cloud storage, or work accounts. Tier 3 accounts are ordinary lower-consequence services like forums, newsletters, or casual shopping sites. That ranking is enough to tell a beginner where to start.

## Step 2: Eliminate Password Reuse And Weak Credential Habits

Reused credentials create linked compromise. One exposed password can become a chain reaction across unrelated services. The baseline rule is simple: every account gets its own password, and important accounts get strong, randomly generated passwords that are not reused anywhere else.

Treat password quality as an operational issue, not a user preference. If people must remember many passwords manually, they will eventually simplify or reuse them. A password manager exists to make the stronger practice sustainable.

Apply the cleanup in this order:

1. Change credentials on Tier 1 accounts first.
2. Move to accounts with financial, legal, or sensitive communication exposure.
3. Replace reused or legacy credentials everywhere they appear.
4. Remove credentials for accounts that are no longer needed.

Protect the password manager itself like a crown-jewel account:

| Crown-jewel control | Practical expectation |
| --- | --- |
| Use a strong master secret. | It should not be guessable or reused elsewhere. |
| Enable MFA. | A password manager without MFA is too easy to lose. |
| Review recovery methods carefully. | Do not leave a weak reset path behind. |
| Limit who can access the vault or shared collections. | Only the right people should be able to see or change records. |

One important principle: do not keep plaintext credential exports as a normal workflow artifact. If an export is absolutely required for migration or backup, control it tightly and remove it as soon as the purpose is complete.

> [!WARNING]
> A password manager is only safer if its master access and recovery path are stronger than the accounts it protects.

## Step 3: Roll Out MFA In Priority Order

MFA should be applied by consequence, not by convenience alone. Start where a single compromise would have the highest impact:

| MFA priority target | Why it comes first |
| --- | --- |
| Primary email. | It often controls resets for everything else. |
| Password manager. | It protects the rest of the credentials. |
| Administrative consoles. | They can change systems broadly and quietly. |
| Financial accounts. | They have direct monetary impact. |
| Cloud storage and collaboration systems. | They often hold shared data and sensitive documents. |
| Identity providers and services that authenticate other services. | They can unlock many other systems at once. |

The guiding rule is straightforward: the more recovery power or administrative reach an account has, the stronger its MFA requirements should be.

When rolling out MFA, pay attention to the full authentication path rather than the checkbox that says MFA is enabled. A high-trust account is still weak if the fallback method is poorly controlled, the device enrollment is undocumented, or the recovery flow quietly drops back to a weaker channel.

Good MFA rollout practice includes:

| MFA rollout practice | Why it matters |
| --- | --- |
| Confirming which factor is primary. | You should know which factor gets used first. |
| Reviewing which fallback factors remain enabled. | Weak fallback methods often become the real attack path. |
| Documenting which devices or methods are authorized. | You need to know what is trusted. |
| Removing old or duplicate factor enrollments. | Old devices can keep access longer than expected. |
| Verifying that the account can still be recovered if one device is lost. | Real recovery should still work under stress. |

The goal is resilience without unnecessary sprawl. You want enough recovery to survive failure, but not so many paths that the weakest one becomes the real standard.

A practical example helps here. If your primary Gmail or Outlook account still uses SMS as the main recovery path while also having an authenticator app, the safer version is usually to make the app the normal factor and reduce the SMS fallback where the service allows it. If your password manager still opens from every old laptop or phone you ever used, the better baseline is to review and remove stale trusted devices. If an admin console or work system still relies on a shared MFA device, that is a sign the real identity model is too loose.

## Step 4: Review Recovery Paths Like Primary Access

Recovery is part of authentication. If an attacker can bypass the main login and go through recovery instead, your frontline controls are not the real control plane.

For each important account, review:

| Recovery path | What to check |
| --- | --- |
| Recovery email addresses. | Are they still needed and properly protected? |
| Recovery phone numbers. | Are they current and tied to the right person? |
| Backup codes. | Are they stored securely and not duplicated everywhere? |
| Trusted contacts, if used. | Do they still make sense? |
| Help desk or vendor-assisted reset procedures. | Are they documented and realistic? |
| Any linked identity provider that can re-establish access. | Would a compromise there affect this account too? |

Ask four practical questions:

1. Is this recovery path still needed?
2. Is it protected to the same standard as the account itself?
3. Is it documented and testable?
4. Would it still work during device loss or account lockout?

Recovery often fails in one of two ways. It is either too weak and easy to abuse, or so poorly planned that legitimate recovery is impossible under stress. The baseline should avoid both extremes.

For high-value accounts, store backup materials in a controlled location that is separate from the primary session. Recovery should be possible, but it should not depend on the same device or same live account that just failed.

## Step 5: Clean Up Privilege, Delegation, And Shared Access

Identity risk is not limited to login. It also includes what the account can do after authentication succeeds.

Privilege cleanup should cover:

| Privilege cleanup scope | What to look for |
| --- | --- |
| Administrative roles. | Named admins, inherited roles, old elevated access. |
| Group memberships. | Broad access granted through groups nobody remembers. |
| Shared or role accounts. | Logins that are used by more than one person. |
| Service accounts. | Credentials used by automation or integrations. |
| API tokens. | Long-lived access keys and personal access tokens. |
| Delegated application permissions. | Apps with broad or forgotten permissions. |
| Third-party access grants. | External services connected to core systems. |

Start by removing what is clearly unnecessary. Old administrators, forgotten integrations, unused application tokens, and abandoned shared accounts should not remain trusted by default.

Then tighten the remaining access:

| Access hardening action | Result |
| --- | --- |
| Replace shared identities with named identities where possible. | You can tell who did what. |
| Separate routine use from elevated use. | Normal work stays safer. |
| Grant the minimum practical privilege for the task. | Reduce the blast radius. |
| Make elevated access explicit, reviewable, and time-bounded when possible. | Make privileged use easier to audit. |

A useful test is this: if you discover an account today, can you explain why it has the access it has, who owns it, and when that access was last reviewed? If not, the privilege model is too loose.

## Step 6: Control Sessions, Tokens, And Remembered Devices

Authentication does not end at login. Sessions, browser cookies, remembered devices, mobile app tokens, and API credentials all extend trust beyond the original sign-in event.

That is useful for continuity, but dangerous when it goes unmanaged.

Review and control:

| Session and token scope | Why it matters |
| --- | --- |
| Active browser sessions. | A stolen session may bypass the password entirely. |
| Mobile app sessions. | Phones often stay trusted longer than expected. |
| Remembered device approvals. | Old devices can keep access silently. |
| OAuth grants. | Third-party apps may retain broad access. |
| Long-lived API keys and personal access tokens. | Tokens often outlive the people who created them. |
| Session persistence after a password change. | Password changes do not always end existing trust. |

Baseline rules should be simple:

| Baseline session rule | Expected behavior |
| --- | --- |
| End sessions that are no longer needed. | Keep only the trust that is still justified. |
| Revoke tokens after role changes or security events. | Old access should not survive a new role. |
| Remove device trust when the device is retired, lost, or reassigned. | A dead device should not stay trusted. |
| Review long-lived tokens on a fixed schedule. | Hidden access needs regular cleanup. |

This matters because many compromises persist through old trust artifacts, not through the original password alone.

## A Practical Beginner Sequence

If you need a concrete rollout for personal use, spend the first couple of days just identifying Tier 1 accounts and their recovery dependencies. That usually means the main inbox, password manager, Apple ID, Google account, Microsoft account, and any account that can reset or administer the rest. Over the next few days, change the passwords and MFA settings on those first. After that, clean up fallback methods, save recovery material, and review which devices or apps are still trusted. In the second week, move into privileges, shared access, stale sessions, and old app grants.

Keep notes as you go. Even simple notes like "Gmail done, Apple ID next, Microsoft still needs recovery review" make the work much easier to resume without confusion.

## Worked Example: Untangling One Gmail Recovery Hub

A very common baseline problem is one Gmail address doing everything at once: logging into GitHub, receiving bank alerts, resetting Microsoft, storing Google Photos, and serving as the backup email for a password manager. On paper, each account has its own password. In practice, Gmail is the master key.

| Weak setup | Better setup |
| --- | --- |
| Gmail handles routine newsletters, shopping, and critical recovery | A recovery mailbox is reserved for high-trust accounts only |
| SMS is enabled as the easiest fallback everywhere | SMS is kept only where unavoidable, with stronger factors on Tier 1 accounts |
| Browser-saved passwords are mixed with password-manager items | The password manager becomes the system of record and browsers store less |
| Old remembered devices stay trusted indefinitely | Trust is reviewed and stale devices are removed on purpose |

Readers usually feel the difference when they see the chain laid out this plainly. The baseline is not about collecting security settings. It is about shrinking the number of ways one inbox or one device can decide the fate of everything else.

## How To Verify The Baseline

Do not treat identity work as complete because settings were changed once. Verify that the new state is both real and usable.

Verification should confirm:

| Verification check | What good looks like |
| --- | --- |
| Every high-value account uses a unique credential. | No reuse across important services. |
| MFA is enabled where required and the enrolled methods are the intended ones. | The active factors are the ones you expected. |
| Recovery paths are current and documented. | You can explain how recovery works. |
| Privileged access is limited to named, justified accounts. | No hidden broad access remains. |
| Old sessions and stale app grants have been removed. | Old trust has been cleaned up. |
| Critical recovery still works under realistic failure conditions. | You can still regain access when something goes wrong. |

Verification should also include usability. If the new setup is so brittle that people immediately work around it, the baseline will decay quickly.

A good verification question is: if one device disappears today, can the account still be recovered without using the same weak path that caused the problem?

## Common Failure Modes

Several problems appear repeatedly during identity cleanup:

| Common failure mode | Why it is dangerous |
| --- | --- |
| MFA is enabled, but weak fallbacks remain active and undocumented. | The weak fallback becomes the real bypass path. |
| Passwords are unique for major accounts but still reused on lower-visibility accounts tied to the same identity. | A small compromise still chains into larger ones. |
| Shared accounts remain because nobody owns the migration work. | Nobody is accountable for the risk. |
| Recovery materials exist, but nobody knows where they are or whether they still work. | Recovery only exists on paper. |
| Old sessions, browsers, or tokens remain trusted after changes. | Stale access keeps working. |
| Privilege reviews happen once and are never repeated. | Access drifts back over time. |

These are not minor details. They are the points where a good-looking identity posture often breaks in practice.

## Identity Baseline Checklist

Before moving on, confirm that:

| Identity baseline checklist item | Pass condition |
| --- | --- |
| High-value accounts have unique, strong credentials. | No reused passwords on important accounts. |
| The password manager or secure record is the source of truth. | Identity data is stored in one reviewable place. |
| MFA is active on priority accounts and weaker fallback paths are understood or removed. | The strongest usable factor is active. |
| Recovery methods are intentional, documented, and still usable. | Recovery is controlled, not accidental. |
| Privileged access is narrow, named, and reviewed. | Broad standing access has been reduced. |
| Shared accounts and old tokens are reduced or eliminated. | Old trust is no longer carrying the environment. |
| Old sessions and trusted devices are cleaned up after major changes. | Stale trust has been removed. |
| Exceptions are recorded and scheduled for review. | Anything unusual is visible and owned. |

If those conditions are not true yet, continue here before investing in broader hardening work.

## Beginner And Advanced Focus

| If you are new | If you are experienced |
| --- | --- |
| Concentrate on high-trust accounts first and finish them fully. | Strengthen lifecycle management: provisioning, privilege review, and deprovisioning. |
| Keep one clear system of record for account state. | Integrate identity state into operational review and change control. |
| Prefer simple, strong defaults over complex custom setups. | Reduce long-lived trust artifacts and enforce tighter recovery governance. |

## How To Clean Up A Reused Password Environment

Many beginners arrive here knowing they reuse passwords but not knowing how to stop without locking themselves out. The key is to change by consequence, not alphabetically.

A realistic cleanup order looks like this:

1. Primary email accounts such as Gmail, Outlook, Proton Mail, or Apple ID-linked mail
2. Password manager or Apple Passwords / Google Password Manager if it is becoming your temporary system of record
3. Financial accounts like banking, PayPal, Venmo, payment processors, or brokerage accounts
4. Device-sign-in accounts such as Apple ID, Google account, Microsoft account
5. Work and developer accounts such as Microsoft 365, GitHub, Google Workspace, Slack, Dropbox, Notion, or VPN portals
6. Social media, shopping, forums, delivery apps, and older sites

For a beginner, the most dangerous pattern is often one password reused between a primary inbox and a low-trust site. If a small forum or old shopping account is breached, the attacker will try that same password on Gmail, Outlook, Apple, Microsoft, PayPal, and Amazon. That is the chain-reaction risk you are trying to break.

## Beginner-Friendly Implementation Order

If you are worried about breaking access, use this order inside each important account:

1. Make sure you can still sign in right now from a trusted device.
2. Confirm the recovery email and phone number before you change the password.
3. Save or print backup codes if the service offers them.
4. Change the password to a new unique one in the password manager.
5. Turn on stronger MFA if available and test it immediately.
6. Review signed-in devices and remove the ones you do not recognize or no longer use.

Here is what that looks like with named services:

| Account | What to look for |
| --- | --- |
| Gmail / Google | Recovery email, recovery phone, passkeys or 2-step verification, old trusted devices |
| Microsoft / Outlook | Security info, authenticator methods, aliases, recent sign-in activity |
| Apple ID | Trusted phone numbers, trusted devices, recovery contacts, app-specific passwords if used |
| GitHub | Recovery codes, security keys, authorized devices, old OAuth app access |
| Amazon / PayPal | Phone numbers, email alerts, saved devices, payment alerts |

If you already made a mess of this, slow down rather than improvising. A slower cleanup with notes is safer than a rushed "security sprint" that leaves you locked out of email, bank access, and the password manager on the same night.
