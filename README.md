# Opsec Guides

This directory is a practical operational security guide library written in Markdown.

The goal of the library is simple: help ordinary people make safer decisions around accounts, devices, communication, browsing, storage, recovery, and day-to-day digital habits.

These guides are written for real life, not for ideal lab conditions. They are meant to be useful to:

- people who are just starting to learn about OpSec
- people who want calmer, more deliberate security habits
- people who need practical examples, not just slogans
- people who want guidance they can actually apply without already being highly technical

The writing is intentionally defensive and beginner-friendly. The focus is on reducing avoidable exposure, understanding common mistakes, and building workflows that are easier to maintain over time.

## Scope

This guide library focuses on lawful, defensive topics such as:

- account hygiene
- device hardening
- safer communication habits
- privacy-aware browsing
- storage and backup decisions
- incident response and recovery
- research and trace minimization

It is not a collection of offensive tradecraft, intrusion guidance, evasion techniques, or instructions for illegal activity.

## How The Library Is Organized

The guides are grouped by section, then by subsection, then by individual guide.

General structure:

`<section>/<subsection>/<guide>.md`

Examples:

- `01-foundations/`
- `02-practical/`
- `03-accounts-and-identity/`
- `04-communications-and-public-presence/`

Each section covers a different area of practical security work.

## Section Overview

### 01 Foundations

Core concepts, mindset, threat modeling, baseline review, and operational habits.

### 02 Practical

Hands-on device hardening guidance for Windows, Linux, and macOS.

### 03 Accounts And Identity

Account separation, authentication, password hygiene, recovery design, and identity exposure.

### 04 Communications And Public Presence

Messaging, email, collaboration, social media, metadata exposure, and public-facing behavior.

### 05 Web And Browser Workflows

Browser separation, session handling, downloads, research habits, and web tracking realities.

### 06 Mobile Device Hardening

iPhone and Android safety, backups, permissions, number exposure, and carrier-related risk.

### 07 Network And Home Infrastructure

Routers, wireless networks, remote access, home infrastructure, and service exposure.

### 08 Data Storage And Secrets

Encryption, sync, backups, sensitive records, secret handling, and data retention problems.

### 09 Travel And Physical Security

Travel preparation, observation risk, device loss, theft, coercion, and movement-related safety.

### 10 Self-Hosting And Administration

Safer self-hosting workflows, service exposure, operator habits, and infrastructure hygiene.

### 11 Shared Environments And Small Teams

Households, shared devices, contractors, small team operations, and access boundaries.

### 12 Incident Response And Recovery

Detecting trouble, handling account or device compromise, recovery sequencing, and post-incident cleanup.

### 13 Research And Trace Minimization

Self-audits, data brokers, research environments, publication choices, and collaborator protection.

## Naming And Ordering

This library uses numeric prefixes in file and folder names to keep the reading order stable.

Examples:

- `01-foundations`
- `02-preparation-and-baseline`
- `01-digital-surface-audit.md`

These prefixes are there for ordering and organization. The meaningful part of the name is the descriptive slug that comes after the number.

## What A Strong Guide Looks Like

The best guides in this library usually do a few things well:

1. Explain the problem in plain English.
2. Show who the guide is for.
3. Use realistic examples and scenarios.
4. Give practical steps in a sensible order.
5. Explain how to verify the result.
6. Mention tradeoffs, common mistakes, and recovery paths.

The goal is not to sound impressive. The goal is to be clear, usable, and honest.

## Contributing

If you want to add a guide or improve an existing one, read [CONTRIBUTE.md](./CONTRIBUTE.md).
