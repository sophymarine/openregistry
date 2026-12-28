---
name: company-directors
description: Find the directors and other officers of a company in its official government registry through the OpenRegistry connector. Use when the user asks who runs a company, who its directors, secretaries, partners or board members are, whether a person is a director of a company, or when officers were appointed or resigned.
---

# Company directors

## Steps

1. Identify the company and its `company_id` by following steps 1 to 3 of the `company-profile` skill. Check in the `list_jurisdictions` answer that the registry supports `get_officers`.
2. Call `get_officers` with `jurisdiction` and `company_id`. It returns current and former officers. Set `include_resigned` to false if the user wants current officers only.
3. If the user asks about one person, find them in the list by name. Match on the name together with whatever else the register shows, such as birth date or appointment date. If two entries could be the same person, say so; don't merge them.

## Reading the results

- Each officer has a `name`, `role`, `appointed_on`, `resigned_on` and `is_active`.
- Roles can be in the registry's language, such as "Styremedlem". Give the original and a translation.
- Some registries mask or shorten names and birth dates. Report what the register shows; don't fill in the rest.
- Some registries don't list former officers. If the user asked for them, say they aren't available.
- An officer can be a company. Its entry can carry that company's own ID, which you can look up with the `company-profile` skill.
- A 501 answer means that registry doesn't offer officers through OpenRegistry. Say so; don't report it as "no officers".
- If a call fails, say what failed and offer a retry. Never make up names or dates.

## Output

Current officers first, then former officers: name, role, appointed, resigned. Give the register's name and the company ID as the source. End with anything the registry didn't provide.
