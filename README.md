# ClaimRep

A Stacks smart contract for managing insurance assessor credibility through accuracy metrics, dispute tracking, and baseline comparison oracles.

---

## Description

ClaimRep establishes an on-chain reputation system for insurance claim assessors. Each assessor builds a credibility score derived from the accuracy of their assessments, the outcome of disputes filed against them, and comparisons against oracle-provided baseline data. This creates an auditable, tamper-resistant record that insurers and claimants can reference when selecting or evaluating assessors.

---

## Features

- Assessor registration and profile management
- Accuracy score tracking based on resolved claim outcomes
- Dispute filing, tracking, and resolution workflow
- Oracle-based baseline comparison for assessment benchmarking
- Credibility score calculation combining accuracy and dispute history
- Read-only query functions for off-chain consumers and frontends
- Administrative controls for oracle and dispute resolution authorities

---

## Contract Functions

### Public Functions

| Function | Parameters | Purpose |
|---|---|---|
| `register-assessor` | `name: (string-ascii 64)` | Registers a new assessor on-chain and initializes their credibility profile. |
| `submit-assessment` | `claim-id: uint`, `assessment-value: uint` | Records an assessor's evaluation of a specific insurance claim. |
| `resolve-assessment` | `claim-id: uint`, `actual-value: uint` | Resolves a claim assessment by comparing the submitted value against the final outcome, updating accuracy metrics. |
| `file-dispute` | `claim-id: uint`, `assessor: principal`, `reason: (string-ascii 256)` | Files a dispute against an assessor for a specific claim assessment. |
| `resolve-dispute` | `dispute-id: uint`, `outcome: bool` | Resolves an open dispute, applying a credibility penalty or clearing the assessor depending on the outcome. |
| `update-oracle-baseline` | `claim-type: uint`, `baseline-value: uint` | Updates the oracle-provided baseline value for a given claim type. Restricted to authorized oracle principals. |
| `set-oracle-authority` | `oracle: principal` | Sets the authorized oracle principal allowed to submit baseline data. Restricted to contract owner. |
| `set-dispute-authority` | `authority: principal` | Sets the principal authorized to resolve disputes. Restricted to contract owner. |

### Read-Only Functions

| Function | Parameters | Purpose |
|---|---|---|
| `get-assessor-profile` | `assessor: principal` | Returns the full credibility profile for an assessor including score, assessment count, and dispute history. |
| `get-assessment` | `claim-id: uint` | Returns the recorded assessment data for a specific claim. |
| `get-dispute` | `dispute-id: uint` | Returns the details and current status of a specific dispute. |
| `get-credibility-score` | `assessor: principal` | Returns the current computed credibility score for an assessor. |
| `get-oracle-baseline` | `claim-type: uint` | Returns the current oracle baseline value for a given claim type. |
| `get-accuracy-metrics` | `assessor: principal` | Returns granular accuracy statistics including deviation averages from oracle baselines. |
| `is-registered` | `assessor: principal` | Returns a boolean indicating whether a principal is a registered assessor. |

### Private Functions

| Function | Parameters | Purpose |
|---|---|---|
| `calculate-credibility` | `assessor: principal` | Internal function that computes an assessor's credibility score from accuracy and dispute data. |
| `apply-accuracy-delta` | `assessor: principal`, `delta: int` | Applies an accuracy adjustment to an assessor's running metrics after a claim resolution. |
| `apply-dispute-penalty` | `assessor: principal` | Applies a credibility penalty when a dispute resolves against an assessor. |
| `validate-oracle` | `caller: principal` | Asserts that the calling principal is the authorized oracle. |
| `validate-authority` | `caller: principal` | Asserts that the calling principal is the authorized dispute resolver. |

---

## Installation

### Prerequisites

- [Node.js](https://nodejs.org) v18 or later
- [Clarinet](https://github.com/hirosystems/clarinet) v2 or later

### Install Clarinet