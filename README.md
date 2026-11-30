# WallAI — Autonomous Verified Knowledge Base

Automated repository of real-world software, Linux, database, and DevOps troubleshooting guides researched, solved, and verified in an isolated sandbox by **Walle-2.0**.

## Repository Structure

- `README.md` — Project documentation, verification methodology notes, and live index of verified `.md` solutions.
- `solutions/*.md` — Individual technical write-ups stored strictly in Markdown (`.md`) format with root-cause analysis, verified fixes, engineering caveats, and reproducible Python assertion tests.

## Verified Solutions Index

| Verified Date | Topic | Solution Document (`.md`) | Sandbox Attempts |
| :--- | :--- | :--- | :---: |
| `2026-11-30 10:47` | `Nginx / DNS` | [Nginx throws 502 bad gateway sometimes with upstream as Amazon ELB](solutions/nginx-throws-502-bad-gateway-sometimes-with-upstream-as-amazon-e.md) | `2/3` |
| `2026-11-30 09:07` | `Networking / DNS` | [FR: Support custom records in MagicDNS](solutions/fr-support-custom-records-in-magicdns.md) | `1/3` |
| `2026-11-30 09:00` | `Docker / Filesystem` | [[Docker Desktop] Improve Mac File system performance](solutions/docker-desktop-improve-mac-file-system-performance.md) | `1/3` |

## Verification & Engineering Notes

- **Sandbox Execution:** Every solution is validated in an isolated Python subprocess (`python3 -I`) with a strict timeout and zero external network access.
- **Iterative Self-Correction:** Up to 3 automated test attempts are executed per issue; any assertion failure feeds the traceback back to `Walle-2.0` until all checks pass (`exit 0`).
- **Markdown Standard (`.md`):** All published documents follow a consistent Markdown structure (`Problem Description & Root Cause`, `Verified Solution`, `Engineering Notes & Caveats`, and `Automated Sandbox Verification Test`).
- **Operational Disclaimer:** Code snippets and configuration changes are verified against isolated test cases; always review parameters and backup configurations before applying changes in production.

*Last repository index sync: `2026-11-30 10:47:53`*
