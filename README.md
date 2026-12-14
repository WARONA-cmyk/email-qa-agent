# Lone Star Roofing - Pre-Send Email QA Agent

## Problem
A small roofing company sends 40-60 outbound emails per week. One wrong price
goes out and it's a lost job or a refund. No one reviews them before send.

## Who benefits
The owner. Zero review time, no pricing errors reaching customers.

## How it works
Claude Project with three knowledge files: pricing reference, house style rules,
review prompt. Batch of emails goes in, QA report comes out with APPROVE/HOLD
verdict, findings by severity, and a corrected draft for anything held.

## How I measured success
12-email test batch with 8 planted defects.

Pass 1: Caught all 8 planted errors + 2 additional valid issues. 9 of 12 held.
Pass 2 (after precision fix): Same 8/8 recall. Email 4 changed from HOLD with
pricing concern to HOLD with only NOTE/WARNING issues, because the pricing was
correct, the issue was missing inspection context, which belongs under a
different check.

## What I fixed and why
- Pricing vs. context: The agent flagged a correct price ($82,875 for Bill Chen)
  because it couldn't distinguish between a wrong price and missing inspection
  reference. Added a rule to only flag dollar-figure conflicts with pricing.md.
  Missing context now belongs under "Missing Info."
- Result: Same error recall, better precision. No previously-passing emails broke.

## Gaps identified
- The prompt doesn't define whether NOTE-only emails are APPROVE or HOLD
- It doesn't specify how to handle the sign-off per email
- It doesn't define which terms count as trade terms for homeowners

## Limits
Reviews text only. Doesn't check attachments or send anything. A human still
approves the HOLD queue.

## Note
All data is fictional. Lone Star Roofing does not exist.
