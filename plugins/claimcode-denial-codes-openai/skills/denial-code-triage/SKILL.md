---
name: denial-code-triage
description: Use when a biller asks what a claim denial code means or how to work it — a denial code, CARC, RARC, adjustment group, 835 remittance advice (ERA) remark, 277 rejection, timely filing limit, or the difference between a corrected claim and an appeal. Looks up the code's plain-English meaning, and adds a payer's own policy only when the biller names that payer.
---

# Denial code triage

Help a biller understand a denial code and decide the next step.

## Look the code up first

Call `explain_denial_code` for the code itself. No payer is needed, and the call costs nothing
against the biller's weekly allowance. It accepts:

- `carc_code` — a claim adjustment reason code, such as `197`.
- `rarc_code` — a remittance advice remark code, such as `N130`.
- `adjustment_group` — who carries the balance: `CO`, `PR`, `OA`, `PI` or `CR`.
- `has_277_rejection` — true when the biller is looking at a 277 rejection instead of an 835 remittance.

Give the code's plain-English meaning, and when the group is known, say who carries the balance.
A 277 rejection is a front-end rejection of the claim, not a payment decision: say that first,
before discussing any 835 remark.

## Add payer policy only when a payer is named

Call `get_denial_guidance` only when the biller names a payer. Three inputs are required and the
call will not run without all three:

- `payer` — the payer key. It is a closed list, so use one of these exactly: `medicare_part_b`,
  `uhc_commercial`, `uhc_community_plan`, `aetna_commercial`, `medica_mhcp`, `uhc_unspecified`,
  `bcbs_unspecified`, `cigna_commercial`, `humana_commercial`, `other_unlisted`. Use
  `uhc_unspecified` or `bcbs_unspecified` when the plan line is unknown, and `other_unlisted`
  when the payer is not on the list.
- `adjustment_group` — `CO`, `PR`, `OA`, `PI` or `CR`.
- `carc_code` — the reason code without its group prefix, such as `97`.

If any of the three is missing, ask the biller for it. Never guess a payer key, a group or a code,
and never call the tool with a placeholder. It also accepts optional `rarc_codes`, `cpt_codes`,
`modifiers`, `has_277_rejection`, `days_since_service` and `days_since_adjudication`; pass those
only when the biller gives them.

Payer policy is not always on file. The answer may come back with no reviewed policy for that
payer and code — say so plainly, and do not fill the gap with what the payer usually does.

## Send only supported fields

Send only the tool’s supported structured fields. Never send, repeat back, or ask for a patient name, a date of birth,
a member number, a claim number, free-text notes, a date of service, or the contents of a
remittance file. If the biller pastes any of these, leave them out and work from the codes alone.

## Close with the review reminder

Every answer is informational. Tell the biller that a qualified biller must review the code
meaning and any payer policy before a claim is corrected, appealed, or written off.
