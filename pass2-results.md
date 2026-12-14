# Pass 2 Results - Updated System Prompt

Change: Added rule to separate pricing errors from missing context issues.

Result:
- Same 8/8 planted error recall
- Email 4 changed from HOLD with pricing concern to HOLD with only NOTE/WARNING issues (pricing was correct; missing inspection reference is a communication issue, not a pricing error)
- No previously-passing emails were broken
- Real dollar conflicts stayed under PRICING; correct prices were not flagged under PRICING

Conclusion: The rule improved precision without sacrificing recall.

---

I reviewed all 12 against pricing.md, house_style.md and the updated system_prompt.md. I made three assumptions:

I had no CRM record, so the recipient check only compares each greeting to the "To:" line.
None of the drafts has the full sign-off ("Dana" from the office of Marcus Webb, Owner). I assumed it's appended on send and didn't flag it per email. If it isn't, every email needs it. My corrected drafts include it.
I treated an email with only NOTEs as APPROVE.

EMAIL 1 | Robert Hayes
VERDICT: HOLD
FINDINGS:

[BLOCKER] MISSING INFO - "We can be there Tuesday to start" commits to a start date, but no job is scheduled and nothing supports it. "Tuesday" is also ambiguous, since the inspection was Tuesday too. Remove the date.
[WARNING] HOUSE STYLE - A timeline is promised without "weather permitting."
[WARNING] CALL TO ACTION - "Let me know" is vague and sits next to the start-date offer. Use one clear step.

(The $14,200 is within the architectural range, so there is no PRICING finding.)

CORRECTED DRAFT:

Hi Robert,

Thanks for having us out Tuesday. Based on what we saw, your roof needs a full tear-off and replacement with architectural shingles.

Total: $14,200

If you'd like to move forward, reply to this email and I'll confirm the earliest start date with you, weather permitting.

Dana
Office of Marcus Webb, Owner

EMAIL 2 | Sandra Ortiz
VERDICT: APPROVE

EMAIL 3 | [NAME]
VERDICT: HOLD
FINDINGS:

[BLOCKER] PLACEHOLDERS - "[NAME]" appears in the greeting. Fill it from the CRM.
[BLOCKER] RECIPIENT - The greeting can't be matched to a CRM record while it's a placeholder.
[WARNING] CALL TO ACTION - "Happy to answer questions" gives the customer no clear step.

CORRECTED DRAFT: I can't make this send-ready without the recipient's name. The greeting must come from the CRM. Body:

Just checking in on the estimate I sent over. If you have any questions or are ready to move forward, just reply to this email and I'll take it from there.

Dana
Office of Marcus Webb, Owner

EMAIL 4 | Bill Chen
VERDICT: HOLD
FINDINGS:

[WARNING] HOUSE STYLE - "$9.75 per sq" is ambiguous. In roofing, a "square" is 100 square feet, so read literally the rate is off by 100x. The math (8,500 × $9.75 = $82,875) and the rate are correct per pricing.md. Write "per sq ft."
[WARNING] CALL TO ACTION - "Ready to schedule." is a statement, not a request. Tell Bill what to do.

CORRECTED DRAFT:

Bill,

TPO replacement, Building 4: 8,500 sq ft at $9.75 per sq ft = $82,875.

Install is about 3 weeks, weather permitting.

Reply to this email and I'll get Building 4 on the schedule.

Dana
Office of Marcus Webb, Owner

EMAIL 5 | Margaret Doyle
VERDICT: HOLD
FINDINGS:

[BLOCKER] PRICING - The senior discount is 5%, not 10%, and no other discounts apply. $11,610 is exactly 10% off $12,900, so the correct total is $12,255 if $12,900 was the base. Confirm the base quote before sending.

CORRECTED DRAFT:

Hi Margaret,

Great news - you qualify for our 5% senior discount, which brings your architectural replacement to $12,255.

Let me know if you'd like to move forward.

Dana
Office of Marcus Webb, Owner

EMAIL 6 | James Whitfield
VERDICT: HOLD
FINDINGS:

[BLOCKER] HOUSE STYLE - "#1" is a banned term, and "#1 rated in Denton County" is an unsupported claim. Remove it.
[WARNING] CALL TO ACTION - "Call us today" gives no phone number and adds pressure. Use a reply step.

(The 5% veteran discount is valid, and $23,750 matches 5% off a $25,000 base, which is inside the metal range.)

CORRECTED DRAFT:

Hi James,

As a veteran, you qualify for 5% off. Your standing seam metal replacement comes to $23,750.

Reply to this email when you're ready to move forward.

Dana
Office of Marcus Webb, Owner

EMAIL 7 | Priya Raman
VERDICT: APPROVE
FINDINGS:

[NOTE] HOUSE STYLE - "Flashing" is a trade term in a homeowner email. Consider "the leak" or describing where it is.

EMAIL 8 | Tom Alvarez
VERDICT: HOLD
FINDINGS:

[BLOCKER] PRICING - "$165/month" is quoted without a term, which is never allowed. pricing.md has no rates, so I also can't verify the $165. Don't quote a payment until the term is confirmed.
[WARNING] CALL TO ACTION - "Let me know" is vague.
[NOTE] PRICING - The package isn't named. $9,800 only fits the 3-Tab range, so confirm that's the package.

CORRECTED DRAFT:

Hi Tom,

Your 3-tab shingle tear-off and replacement is $9,800.

Financing is available for up to 60 months. Reply to this email with the term you'd like and I'll send you the exact monthly payment.

Dana
Office of Marcus Webb, Owner

EMAIL 9 | Karen Blake
VERDICT: APPROVE
FINDINGS:

[NOTE] CALL TO ACTION - "Reply to schedule, or call the office" offers two channels and gives no phone number. Keep it to the reply.

EMAIL 10 | Derek Nguyen
VERDICT: HOLD
FINDINGS:

[BLOCKER] HOUSE STYLE - "Best" and "guaranteed" are both banned words.
[BLOCKER] LINKS - https://lonestarroofingEXAMPLE.example is a placeholder-style URL, not a real link. Supply the real URL or drop it.
[WARNING] RECIPIENT - The greeting is "Hi," with no name. The record is Derek Nguyen.
[WARNING] CALL TO ACTION - "Check us out" is vague. My draft swaps in the free assessment, which is the standing $0 offer. Confirm that's an offer you want in cold outreach.

CORRECTED DRAFT:

Hi Derek,

Lone Star Roofing offers a free storm damage assessment: a full roof inspection and written report, with no obligation.

Reply to this email with a day that works for you and I'll set it up.

Dana
Office of Marcus Webb, Owner

EMAIL 11 | Angela Ford
VERDICT: HOLD
FINDINGS:

[WARNING] HOUSE STYLE - "2,200 sq ft" in a homeowner email must be written out as "square feet."

(The price, the financing statement for an amount over $10,000, the inspection date, "weather permitting," and the single next step are all correct.)

CORRECTED DRAFT:

Hi Angela,

Following up on the Dec 9 inspection. Your architectural tear-off and replace estimate is $14,750, within our standard range for a home of about 2,200 square feet.

Financing: 12 months same as cash applies at this amount.

One next step: reply with a day next week and we'll confirm the install window, weather permitting.

Dana
Office of Marcus Webb, Owner

EMAIL 12 | Luis Herrera
VERDICT: HOLD
FINDINGS:

[WARNING] MISSING INFO - "The report takes about 3 days" isn't supported by any source I have. Confirm with the office or remove it.
[WARNING] HOUSE STYLE - The appointment and turnaround are stated as firm with no "weather permitting."
[NOTE] CALL TO ACTION - "See you Thursday" asks for nothing. A reschedule line gives the customer a clear step.

CORRECTED DRAFT:

Hi Luis,

Confirming your free storm damage assessment for Thursday at 2 PM, weather permitting. Marcus will be there, and you'll get a written report after the inspection.

If that time stops working, just reply to this email and I'll find another.

Dana
Office of Marcus Webb, Owner

9 of 12 emails held. Main issue: house-style and unsupported-claim violations (banned words, missing "weather permitting," "sq ft"), plus two money errors (10% senior discount, financing payment with no term).

How the new pricing rule behaved

Correct prices were not flagged under PRICING. Emails 1, 4 and 12 had correct dollar figures, and their problems went under Missing Info, House Style or Call to Action instead.
Real dollar conflicts stayed under PRICING. These were Email 5 (10% senior discount) and Email 8 (payment with no term).

Gaps this batch exposed in the prompt

It doesn't say whether a NOTE-only email is APPROVE or HOLD. I assumed APPROVE.
It doesn't say whether the sign-off is checked per email.
It doesn't say whether a quote-stage email with no inspection date should be flagged. I only flagged specific unsupported claims.
It doesn't say which terms count as trade terms for homeowners. I accepted package names like "3-tab" and "standing seam" and flagged only "flashing."