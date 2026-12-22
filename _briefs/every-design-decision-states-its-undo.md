---
layout: post
title: "Every Design Decision States Its Undo"
date: 2026-12-21
description: "Identity cleanups stall at the review board, not in the tooling. An approval costs the reviewer little and a removal carries a name. State the undo and the price changes: a removal that stays restorable for a stated window can move in waves, and a rollback rehearsed on the pilot is the evidence a board can approve against."
tags: [Security Architecture, Identity Governance, Change Management]
topic: "Identity & Access"
approved: true
---

Every identity cleanup proposes deleting or disabling accounts at population scale, and a plan that cannot say how it undoes itself gets paced by its worst irreversible step. The change review board is not being slow. It is pricing the one step nobody can take back, and it prices the whole program at that step.

The asymmetry is human before it is technical. An approval costs the reviewer little and leaves no record if the access later turns out to be needed. A removal carries a name, a ticket and a phone call when a report breaks, and the person who removed it answers for the break. Harm that follows an action is felt more sharply than the same harm left standing, so a review that asks for a yes or a no tends to produce yes, and the access everyone agrees is stale stays where it is. The reviewer is not lazy. The design makes caution free and action expensive.

Stating the undo moves that price. A removal that stays restorable for a stated window is not an irreversible decision: what the reviewer approves can be undone, and the person who performs it is not betting the record on being right. The undo statement (a stated restore window, a named reversal owner, a rehearsed rollback) converts a removal from an act of faith into a reversible step, and a reversible step is the thing a board can approve.

Zero trust programs stall the same way. Each layer arrives as an architecture decision whose worst step cannot be taken back: device compliance enforced estate-wide, network trust zones removed, access reissued per application. A pilot is the same move in every layer.

## The undo window sets the pace

The insufficiency is in how the plans are written. Rollout plans state their forward path in detail and their reversal path in a sentence. Approval then waits for the worst case, because the worst case is the only case the plan has actually described. Freeze windows fill the gap. The population under discussion regrows while the calendar waits.

The worked case behind this brief is a directory cleanup design for a major public healthcare system. The finding that shaped it was mechanical: synchronization recreated deleted accounts automatically, so deletion without addressing the sync loop was churn, not cleanup. The design separated the loop fix from the removals, and the removals carried their undos. Guest removal stayed restorable for a stated window after a confirmation period. A stale-account disable was reversible with a checklist, mailboxes preserved first. The legacy-domain retirement was gated on the smaller set of active people who actually needed a new sign-in name, so the irreversible step shrank to a named population before anyone approved it.

None of that made the decisions easier. It made each wave's risk a stated reversal instead of optimism about the forward path.

## Verification belongs inside the design, not after it

NIST's Engineering Trustworthy Secure Systems (SP 800-160 Vol. 1 Rev. 1) requires each system security requirement to be expressed so that verification is possible by analysis, observation, test, inspection or measurement. Verification is a property of the requirement, not a test appended at the end. The undo statement is that principle applied to a rollout plan: if reversal is a designed property, it is designed before approval; if it is a hope, it surfaces during the incident.

DORA's delivery research points the same way from the measurement side. Its change fail rate is the ratio of deployments that require immediate intervention, likely a rollback or a hotfix, and failed deployment recovery time, how long a failed change takes to recover, is one of its five delivery metrics (DORA, software delivery performance metrics guide). Its 2025 survey reports 36 percent of respondents at a change failure rate of 8 percent or below and 62 percent at 16 percent or below, which puts the middle respondent between 8 and 16 percent (DORA, State of AI-assisted Software Development 2025). Rollback is counted there as an intervention with a measured recovery time, which is the frame a rehearsal needs.

Conditional access shows the same pattern from the other direction. An organization can enforce strong identity checks and still trust everything downstream of the sign-in: an unhealthy device, a flat network, per-network rather than per-application access. The estate looks verified at the front door and implicit everywhere else. The undo statement is the way that coverage gets extended under change control instead of under a freeze.

## What the undo statement contains

Three elements, stated in the design record before approval.

First, the restore window. How long the removal or disable stays restorable, in days, with an expiry date. An open-ended restore promise is not reversibility, it is deferral with better branding. The expiry is the decision point: at expiry the change commits, or a named owner extends it with a reason recorded.

Second, the reversal path with an owner. What restores the account, the policy or the access, who performs it, and what it depends on. A disable reversible by checklist is a different approval object than a deletion reversible by restore from backup, and the plan should say which one it is.

Third, the rehearsal. The rollback is exercised on the pilot population before the first production wave, not described in the plan and discovered in production. Rehearsal converts the undo from a claim into evidence, and evidence is what a review board can approve against.

The second-order risk is real and should be named: stated undos can become a license to defer hard decisions, with windows extended indefinitely. The control is the expiry with a named owner. A window that rolls forward without a recorded decision is the same failure as a cleanup plan without an undo, one level up.

## Where this stops

Reversibility does not make a wrong decision right. It bounds the cost of being wrong long enough to learn. A removal restored inside its window still cost a wave of support work, a communications cycle and some trust. The undo also has to be paid for while nothing is going wrong: a restore window is a capability someone maintains, and it looks like waste to an efficiency review until the day it is used.

Programs with legally driven retention duties gain nothing here: a mailbox under litigation hold has to follow the retention process rather than a project clock, and the design has to route around it rather than through it.

The thesis is also falsifiable, and the test is cheap. If designs with stated undos still wait on calendar freezes at the same rate as designs without them, the undo statement is not the binding constraint and this argument is wrong. Measure wave approval against rollback rehearsal, not against plan submission dates.

The evidence base should also be stated exactly. The worked case is four delivered designs on one engagement. Execution had not started when the designs were delivered, so the claim is about design practice and approval mechanics, not about a completed cleanup. The principle generalizes; this one-engagement case does not prove it.

## The ask

Adopt the undo statement as a required section of every security design record for a change that is hard to reverse: restore window with expiry date, named reversal owner, and rollback rehearsal completed on the pilot before the first production wave. The CISO, or the risk owner the CISO designates, owns the standard and reports it.

Report monthly to the change advisory board or the risk committee: the share of that month's approved security designs that carry a complete undo statement, the count of production waves approved on a rehearsal completed on the pilot, and the count of restore windows extended past expiry without a recorded decision. That third number is the self-test. A program reporting zero extensions is either committing on time or not reading its own windows, and the board should ask which. A design approved without a complete undo statement sits on the exception list until it has one.

The board does not need a faster rollout plan. It needs a plan whose worst step is reversible, rehearsed and owned.
