# Aegis Finance Web3 Incident Academy Design

## Purpose

Build a beginner-friendly, locally isolated Web3 security academy around one fictional incident at Aegis Finance. A linear campaign connects brand abuse, phishing, identity compromise, malicious dependencies, blockchain-native attacks, incident response, and vulnerability disclosure.

The hybrid simulation combines executable Foundry exercises with synthetic evidence and analyst decision points. Contract exploits and a harmless supply-chain fixture execute locally. Email, domain, social-media, IAM, and bug-bounty exercises use inert artifacts.

The project is for authorized education only. It will not contain public-network deployment configuration, real private keys, funded accounts, or instructions targeting third-party systems.

## Audience and Learning Goals

The primary audience is developers new to Solidity security. After completing the lab, a learner should be able to:

- Correlate off-chain and on-chain evidence into an incident timeline.
- Detect brand impersonation, phishing, and malicious wallet prompts.
- Evaluate Web3 IAM, signer, multisig, hardware-key, and offboarding controls.
- Explain the root cause and impact of each executable contract vulnerability.
- Run a deterministic exploit against a deliberately vulnerable local contract.
- Identify the relevant security invariant.
- Compare vulnerable and patched implementations.
- Verify that the patch rejects the exploit without breaking intended behavior.
- Triage a vulnerability report and plan coordinated remediation and disclosure.

## Scope

The initial release follows six connected campaign phases:

1. Reconnaissance and brand impersonation.
2. Phishing and malicious wallet prompts.
3. Signer compromise and excessive access.
4. Malicious software dependency investigation.
5. On-chain exploitation and contract remediation.
6. Incident response, bug-bounty triage, and coordinated disclosure.

The executable Foundry portion includes reentrancy, broken access control, `tx.origin`, unchecked external calls, and spot-price oracle manipulation. Bridge attacks, flash-loan attacks, governance attacks, integer overflow, and broader business-logic failures are included as guided case-study extensions, not executable exploit modules in the initial release.

Real email delivery, credential collection, domain registration, social-account interaction, public-chain transactions, malware, and third-party product integrations are outside scope.

## Architecture

The academy has four bounded components:

- `campaign`: the incident clock, fictional identities, evidence manifest, learner checkpoints, and final-report template.
- `contracts`: Foundry modules containing vulnerable contracts, local exploit tests, patches, and regression tests.
- `detections`: vendor-neutral email and digital-risk rules with positive and negative fixtures.
- `operations`: IAM evidence, dependency investigation, bug-bounty reports, severity rubrics, remediation plans, and disclosure artifacts.

Each executable contract module contains:

- A deliberately vulnerable contract.
- A patched contract implementing the same intended behavior.
- A Foundry exploit test proving the vulnerable behavior.
- Positive tests for intended behavior.
- Regression tests proving the patch rejects the exploit.
- A guided Markdown lesson.

Shared test utilities provide actors, funding, and reusable assertions without coupling production contracts. The campaign links modules through evidence and narrative, while technical exercises remain independently testable.

Docker provides a reproducible Foundry environment. Native Foundry usage remains supported for users who already have the toolchain installed. Anvil is available for local experimentation and binds to localhost only.

## Proposed Repository Layout

```text
web3-threat-lab/
├── .github/workflows/test.yml
├── campaign/
│   ├── evidence-manifest.json
│   ├── incident-timeline.md
│   ├── learner-guide.md
│   └── report-template.md
├── detections/
│   ├── brand-abuse/
│   └── email/
├── docs/
│   ├── lessons/
│   │   ├── 00-campaign-brief.md
│   │   ├── 01-reentrancy.md
│   │   ├── 02-access-control.md
│   │   ├── 03-tx-origin.md
│   │   ├── 04-unchecked-call.md
│   │   └── 05-oracle-manipulation.md
│   ├── case-studies/
│   │   ├── bridge-attacks.md
│   │   ├── flash-loan-attacks.md
│   │   └── governance-attacks.md
│   └── superpowers/specs/
├── fixtures/
│   ├── domains/
│   ├── email/
│   ├── iam/
│   ├── social/
│   ├── token-listings/
│   └── websites/
├── operations/
│   ├── bug-bounty/
│   ├── disclosure/
│   ├── iam/
│   └── supply-chain/
├── script/
├── src/
│   ├── access-control/
│   ├── oracle-manipulation/
│   ├── reentrancy/
│   ├── tx-origin/
│   └── unchecked-call/
├── test/
│   ├── access-control/
│   ├── oracle-manipulation/
│   ├── reentrancy/
│   ├── tx-origin/
│   ├── unchecked-call/
│   └── helpers/
├── .gitignore
├── Dockerfile
├── LICENSE
├── README.md
├── docker-compose.yml
└── foundry.toml
```

## Campaign Flow

### Phase 1: Reconnaissance and Impersonation

Learners inspect synthetic domain records, cloned-site metadata, fake token listings, and impersonating Discord and Telegram messages. Reserved `.test` domains and fictional brands prevent accidental targeting. Vendor-neutral digital-risk rules identify typosquatting, visual or textual brand reuse, suspicious registration patterns, and fraudulent listing indicators.

### Phase 2: Phishing

Learners analyze inert airdrop emails, wallet-connect prompts, headers, URLs, and transaction language. Vendor-neutral email rules model the detection logic associated with modern email-security platforms without claiming compatibility with or reproducing proprietary Sublime behavior. Fixtures include benign lookalikes to test false-positive handling.

### Phase 3: Initial Access and IAM

Synthetic authentication, authorization, device, and multisig logs reveal a compromised operational signer with excessive treasury privileges. Learners evaluate least privilege, hardware-backed keys, multisig thresholds, privileged-access review, break-glass access, and offboarding discipline. All identities and keys are disposable local fixtures.

### Phase 4: Supply Chain

A harmless local npm fixture changes a dummy transaction destination in a test application. Learners compare package metadata, lockfiles, checksums, dependency trees, and application behavior. The fixture cannot access real wallets, networks, credentials, or user files.

### Phase 5: On-Chain Exploitation

Learners run the five Foundry modules, correlate transaction traces with earlier evidence, apply patches, and verify security invariants. Bridge, flash-loan, governance, integer-overflow, and logic-error case studies explain blockchain-native risk beyond the executable core.

### Phase 6: Response and Disclosure

Learners validate a synthetic researcher report, distinguish contract-critical findings from low-impact UI issues, assign severity, preserve evidence, propose containment, plan signer rotation, validate patches, and build a coordinated-disclosure timeline. The phase ends with an incident report using evidence gathered throughout the campaign.

Each technical lesson follows the same sequence:

1. Describe the intended behavior and security invariant.
2. Explain the vulnerable implementation without revealing unnecessary attack variations.
3. Run the module's vulnerable test and observe the exploit succeeding.
4. Inspect state changes such as balances, ownership, or debt.
5. Compare the vulnerable and patched contracts.
6. Run the regression tests and observe the exploit being rejected.
7. Complete a short review checklist covering cause, impact, detection, and mitigation.

## Threat Module Designs

### Reentrancy Vault

The vulnerable vault sends Ether before updating the caller's balance. A local attacker contract re-enters the withdrawal function and drains funds beyond its recorded deposit. The patched vault follows checks-effects-interactions and uses a reentrancy guard. Tests assert conservation of funds and per-user balance correctness.

### Access-Control Treasury

The vulnerable treasury exposes an administrative withdrawal without enforcing ownership. An unauthorized actor can transfer treasury funds. The patched implementation performs explicit owner checks with a custom error. Tests cover authorized use, unauthorized rejection, and ownership state.

### `tx.origin` Phishing Wallet

The vulnerable wallet authorizes transfers using `tx.origin`. A phishing intermediary causes the owner to initiate a transaction that drains the wallet. The patched wallet authenticates the immediate caller with `msg.sender`. Tests show the phishing path succeeding only against the vulnerable contract.

### Unchecked-Call Payment Processor

The vulnerable processor records a payment as complete even when a low-level Ether call fails. A receiver contract deliberately rejects Ether, producing inconsistent accounting. The patched implementation checks the call result and reverts atomically on failure. Tests assert that delivery and accounting cannot diverge.

### Oracle-Manipulation Lending Pool

The vulnerable pool values collateral using the instantaneous reserve ratio of a small local automated market maker. An attacker temporarily moves the spot price, borrows more than the collateral's fair value, and restores or abandons the distorted market. The patched design uses a simple mock time-weighted oracle with freshness and validity checks. This module demonstrates the concept without reproducing a production protocol or public-market attack path.

## Error Handling

Patched contracts use explicit custom errors for unauthorized access, failed transfers, invalid oracle data, stale prices, insufficient balances, and violated preconditions. Tests use exact revert expectations where practical. Vulnerable contracts preserve their intentional flaws, but unrelated invalid states are rejected so each lesson demonstrates one primary weakness.

Docker commands fail fast when compilation or tests fail. Documentation includes troubleshooting for missing Docker, occupied local ports, and incompatible native Foundry versions.

Artifact parsers reject malformed fixture data with clear file and field errors. Detection tests distinguish malformed inputs from valid non-matches. Campaign scripts never silently skip missing evidence.

## Testing Strategy

Each module includes:

- Intended-behavior tests for vulnerable and patched contracts.
- One deterministic exploit test against the vulnerable contract.
- One regression test showing the same exploit path fails against the patch.
- Invariant assertions covering balances, authorization, accounting, or collateralization.

Detection and operational validation includes:

- Positive fixtures for every phishing and brand-abuse rule.
- Negative fixtures for common benign messages, domains, and listings.
- Schema validation for campaign evidence and synthetic logs.
- Hash verification for immutable evidence fixtures.
- A safe supply-chain test proving the dummy destination change is detected.
- Rubric checks ensuring bug-bounty severity and disclosure exercises have defined expected outcomes.

The full verification workflow runs:

1. `forge fmt --check`
2. `forge build`
3. `forge test -vvv`
4. Detection fixture tests.
5. Evidence schema and integrity checks.
6. Secret scanning.

CI runs the same workflow on every push and pull request. Docker and native executions must yield the same passing test suite.

## Local Safety Boundaries

- All accounts and funds are disposable test fixtures.
- Anvil binds to `127.0.0.1` and uses its standard deterministic development accounts.
- All simulated domains use reserved names such as `.test`.
- Aegis Finance and every person, project, token, and organization in the campaign are fictional.
- Phishing artifacts cannot collect credentials, signatures, or wallet approvals.
- Social, token-listing, and cloned-site artifacts are static local fixtures.
- Sublime-style email detection and Doppel-style digital-risk monitoring are descriptive, vendor-neutral simulations; the project does not integrate with, represent, or claim exact behavior of either product.
- The supply-chain fixture operates only on dummy transaction data and has no external network access.
- No public RPC URL, chain deployment target, explorer API key, or wallet seed is accepted by project scripts.
- Deployment helpers refuse unsupported chain IDs and are limited to the local Anvil chain ID.
- Lessons emphasize defensive understanding and remediation.
- The README includes a clear authorized-use disclaimer.

## Success Criteria

The project is complete when:

- All five modules compile and have readable vulnerable and patched contracts.
- All six campaign phases form one internally consistent incident timeline.
- Each vulnerable exploit test succeeds deterministically on a clean local environment.
- Each corresponding patched regression test rejects the exploit.
- The complete native and Docker test workflows pass.
- Every module includes a guided lesson and review checklist.
- Brand-abuse and phishing rules pass positive and negative fixture tests.
- IAM, supply-chain, bug-bounty, and disclosure phases include complete synthetic evidence and expected analyst outcomes.
- Learners can produce a final incident report using the shared evidence manifest.
- CI validates formatting, compilation, and tests.
- No secrets or public-network deployment paths are present.
