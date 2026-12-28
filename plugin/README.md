# OpenRegistry plugin for Claude

Research companies, their owners, directors and accounts from 90+ official government company registries, in Claude. Every fact Claude reports is traced to the registry it came from.

This plugin bundles the OpenRegistry connector with five skills. The connector gives Claude live access to the registries. The skills teach Claude how to use it well: confirm the right company before going further, keep shareholders and beneficial owners apart, never guess at a missing figure, and say plainly what a registry doesn't publish.

## What's inside

| Part | What it does |
|---|---|
| OpenRegistry connector | Connects Claude to `https://openregistry.sophymarine.com/mcp` |
| `company-profile` | Finds a company in its country's registry and builds a sourced profile: status, ID, address, incorporation date, officers and owners |
| `company-directors` | A company's directors and other officers, current and former, with appointment and resignation dates |
| `company-accounts` | A company's annual accounts on file, newest first, with links to the documents |
| `ownership-structure` | Shareholders and beneficial owners, kept apart, and company owners traced across countries |
| `due-diligence-report` | A due diligence or KYC report from registry data, with red flags and their evidence |

You need an OpenRegistry account; you sign in when you connect the connector.

## Use it

Ask in plain words. For example:

- "Look up Tesco PLC in the UK company registry."
- "Who are the directors of this company?"
- "Find the latest annual accounts for this company."
- "Who ultimately owns this company? Trace its owners."
- "Do a due diligence report on this company in Poland."

Claude picks the matching skill. You can also choose one yourself: type `/` in claude.ai, or `/openregistry:company-profile` in Claude Code and Cowork.

## Data and privacy

- **The plugin:** contains instructions and the connector's address only. It runs no code and stores nothing.
- **What is sent:** when Claude uses the connector, it sends your search terms (company names and numbers, people's names, country codes, document IDs) to OpenRegistry at `openregistry.sophymarine.com`, under the account you signed in with.
- **What comes back:** OpenRegistry provides live company info directly from official gov registries. Records can include personal data that registries make public, such as directors' names.

## Support

Email contact@sophymarine.com, or open an issue at https://github.com/sophymarine/openregistry.

## License

CC-BY-4.0. "OpenRegistry" and "Sophymarine" are trademarks of Sophymarine.
