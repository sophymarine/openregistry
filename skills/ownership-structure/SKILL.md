---
name: ownership-structure
description: Find who owns and controls a company from official registers through the OpenRegistry connector - registered shareholders, beneficial owners (PSC, UBO), and corporate owners traced across countries. Use when the user asks who owns or controls a company, for its ultimate beneficial owner or parent company, or for an ownership chain for KYC or AML work.
---

# Ownership structure

## Two different registers

- **Shareholders or members** (`get_shareholders`): the legal list of equity holders, with no threshold. Many company types, often joint-stock and public companies, don't publish it. The answer can then be an empty list, a note explaining why, or a document to read.
- **Beneficial owners, or persons with significant control** (`get_persons_with_significant_control`): people or entities above a legal control threshold, typically more than 25%. Only some countries publish this register openly.

The two can disagree: a 10% shareholder is on the first and not the second, and a controlling trust can be on the second and not the first. Never present one as the other. If the user just says "owner", check both where the registry supports them, and label which is which.

## Steps

1. Identify the company and its `company_id` by following steps 1 to 3 of the `company-profile` skill.
2. Call `list_jurisdictions` with the country code, and check which of the two tools that registry supports.
3. Call the supported tools. For each owner, record the name, the kind (person or company), the share or control band exactly as stated, the dates, and the register.
4. **Trace company owners upward** when an owner is a company and the user wants the ultimate owner:
   - Find that company's country from its record (its address or jurisdiction field). If it isn't clear, ask the user.
   - Find it in its own registry with `search_companies`, confirm it with `get_company_profile`, then check its owners as in step 3.
   - Stop a branch when you reach a person, a listed company, a government body, a register that doesn't publish owners or answers 501, or a company you've already seen. Ask the user before going more than five levels up.
   - Confirm each match on name and identifiers such as registration number or address, not on name alone. If you can't confirm a match, stop that branch and say why.

## Rules

- Never state an ownership percentage the register didn't give. A band such as "25 to 50%" stays a band.
- No entry on a register isn't proof that nobody controls the company.
- Former owners appear only when asked for (`include_ceased`). Mark them as former.

## Output

1. The short answer first: who ultimately owns or controls the company, or the point where the trail can't be followed.
2. The chain, one line per link: company (country, ID), its owner (kind, share or control band), and the source register.
3. Gaps: each place the trail stopped, and why.
