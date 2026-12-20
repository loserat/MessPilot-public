# Third-Party Notices

MessPilot is licensed under the MIT License. See [LICENSE](LICENSE).

This project currently uses Node.js packages from the npm ecosystem. Direct runtime dependencies include the following packages.

| Package | License | Purpose |
| --- | --- | --- |
| `express` | MIT | HTTP server and routing |
| `@clerk/backend` | MIT | Session verification in the optional Clerk development environment |
| `@clerk/localizations` | MIT | German translations for Clerk components |

The transitive dependencies recorded in `package-lock.json` are currently licensed under MIT, ISC, or BSD-3-Clause terms.

## License Summary

| License | Seen in dependency tree |
| --- | --- |
| MIT | Express and most transitive packages |
| ISC | `inherits`, `setprototypeof` |
| BSD-3-Clause | `qs` |

This file is a practical project notice, not legal advice. Before production distribution, review the exact dependency tree from the current lockfile.
