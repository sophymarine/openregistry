---
name: company-profile
description: Look up a company in its official government company registry through the OpenRegistry connector and build a sourced profile. Use when the user asks about a specific company - whether it exists, is active or dissolved, its registration number, registered address, incorporation date, directors or owners - or wants a quick company check in any country.
---

# Company profile

Build a profile of one company from its official government registry, using the OpenRegistry connector. Every fact must come from a tool result.

## Before you start

- If the OpenRegistry tools (such as `search_companies`) aren't available, tell the user to connect the OpenRegistry connector on this plugin's page, then stop.
- You need the country. If the user didn't say it and it isn't clear from the request, ask. Search one country at a time. Use the multi-country `jurisdictions` option of `search_companies` only when the user wants several countries; the user may be asked to confirm it.

## Steps

1. **Check coverage.** Call `list_jurisdictions` with `jurisdiction` set to the country code, such as `GB` or `FR`. Note which tools that registry supports and the format of its company IDs. Some countries have more than one register; use the one that fits the request and say which one you used.
2. **Find the company.** If the user gave an ID in that registry's format, use it. Otherwise call `search_companies` with `jurisdiction` and `query` set to the company's name or number. If several candidates fit, show the best few (name, ID, status, incorporation date, address) and ask which one, unless one clearly matches everything the user said.
3. **Get the profile.** Call `get_company_profile` with `jurisdiction` and the `company_id` from step 2. Never make up or reformat a company ID.
4. **Add what the user asked for**, using only tools the registry supports (step 1):
   - Directors and other officers: follow the `company-directors` skill
   - Shareholders or members: `get_shareholders`
   - Beneficial owners (PSC, UBO): `get_persons_with_significant_control`
   - Ownership chains: follow the `ownership-structure` skill
   - Annual accounts: follow the `company-accounts` skill

## Reading the results

- `status` is the registry's own wording, such as "Live" or "Good Standing". Quote it as given; you may explain what it means.
- An empty result or "Not found" usually means a wrong ID, or a register that doesn't publish that data. Check the ID before concluding anything.
- A 501 answer means that registry doesn't offer that data through OpenRegistry. Say so; don't report it as "none".
- Officer roles can be in the registry's language, such as "Styremedlem". Give the original and a translation.
- Rate limits, timeouts and upstream errors usually pass on a retry. If the retry fails too, say what failed. Never fill a gap with a guess.

## Output

Start with a short summary: name, status, country and register, company ID. Then a section for each kind of detail you fetched. Give the source of each fact: the register's name and the company ID. End with what you didn't check and why: not asked for, or not offered by that registry.
