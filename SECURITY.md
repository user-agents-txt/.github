# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use **GitHub private vulnerability reporting** on the affected repository (Security tab → "Report a vulnerability"),
for example [user-agents.txt](https://github.com/user-agents-txt/user-agents.txt/security/advisories/new).

We aim to acknowledge reports within 3 days and to fix confirmed issues as quickly as possible.

## What counts

- A bug in the package that misclassifies traffic in a harmful way, for example a pattern that matches regular browsers.
- A list entry that would cause legitimate visitors to be blocked.

## Important limitation

User-agent strings are easily faked. The lists identify what a request *claims* to be; they are not authentication.
To verify AI bots by their official IP ranges, use [AI Bots DB](https://aibotsdb.com/check).
