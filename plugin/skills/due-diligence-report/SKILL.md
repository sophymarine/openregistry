---
name: due-diligence-report
description: Prepare a due diligence or KYC report on a company from official government registry data through the OpenRegistry connector, with every fact sourced and red flags listed. Use when the user asks for due diligence, a KYC or AML check, counterparty or supplier vetting, or a background report on a company.
---

# Due diligence report

Combine the other OpenRegistry skills into one report. Check only what the company's registry offers, and list everything else as not checked.

## Steps

1. **Identity:** follow the `company-profile` skill for the country, register, `company_id`, name, status, incorporation date and registered address.
2. **Officers:** `get_officers`, current and former.
3. **Ownership and control:** follow the `ownership-structure` skill.
4. **Red flags:** list each one with its evidence. For example:
   - a status other than active, or a status that shows liquidation or strike-off
   - many officer changes in a short time
   - an ownership trail that stops at a register that doesn't publish owners

   Flag only what the data shows, and draw no conclusion it doesn't support.

## Output

Use these sections:

1. Summary: one paragraph, including what was and wasn't checked
2. Identity
3. Officers
4. Ownership and control
5. Red flags, each with its evidence and source
6. Not checked, and why: not asked for, or not offered by the registry
7. Sources: register names, IDs and the official links returned

End with: "Based on official registry records as returned at the time of the search. This is not legal advice or a compliance decision."
