<!-- lang-bar -->
🌐 **English** · [Bahasa Indonesia](ID-Pain-Points) · [简体中文](ZH-Pain-Points) · [日本語](JA-Pain-Points)

# Pain Points

Grouped by who feels them.

## Everyday users (developers, analysts, support)

- **One query can take everything down.** No row cap and no cancel button. A careless `SELECT * FROM events` freezes the browser tab and can take the server with it (#243, #245).
- **Queries in the wrong database.** On MySQL/SQL Server, switching databases sometimes doesn't "stick" to the connection that runs the query (#242). This is the kind of bug that destroys trust.
- **Most of the UI isn't translated.** Choosing 简体中文 still shows a lot of English (#258).
- **No editor tabs.** Investigations usually need several queries at once; today you have to go back and forth or save first (#276).
- **No SSO.** One more password to remember, and offboarding is manual (#260).

## Operators (deploying and running Nias)

- **The sample config didn't start.** `.env.example` used a `DB_PATH` setting nothing reads, so copying it made the server fail to start (#248, now fixed).
- **No horizontal scaling.** Two replicas means backups and scheduled queries run twice, and transactions break when a request lands on another replica (#270).
- **No metrics or probes.** No `/metrics`, `/livez`, `/readyz` for Nias itself, and no Helm chart yet (#266, #271).
- **The encryption key can't be rotated.** If `NIAS_ENCRYPTION_KEY` leaks, the only way out is re-entering every credential (#272).
- **Connections to production DBs pile up.** The pool never closes idle entries and can leak under parallel requests (#239, #240).
- **The audit log grows forever** and can't be shipped to a SIEM (#268).

## Security teams and auditors

- SSH host keys aren't verified (#250).
- Tokens in URLs and in `localStorage` (#249, #251).
- Exec sessions (kube, docker) record only that they happened, not what was typed (#269).
- Write access is permanent; there's no temporary access that expires automatically (#264).
- No PII column masking yet (#265).

## Contributors

- **Lint is broken.** `npm run lint` fails because ESLint isn't installed (#252).
- **Giant files.** Changing one button in Kafka means opening a 159 KB file. PR reviews are heavy and conflicts are frequent (#255, #256).
- **No frontend tests**, and backend tests don't run with `-race` (#252, #254).
- **Fragile migrations.** Adding a column means appending another `ALTER TABLE` to a long list executed on every boot (#257).
- **Two lockfiles, two code editors, an unused Pinia.** Many half-finished decisions leave new contributors unsure which way is "right".
- **No quick way to try it.** There's no demo mode with sample data yet (#288).
