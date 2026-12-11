# Security and responsible disclosure

This repository tests contracts that other teams maintain. A suspected vulnerability found by these tests is reported
privately to the maintainers first. Nothing about it is published here until the maintainers confirm a fix or agree
that it is not a vulnerability.

## How a finding is handled

1. A suspected finding is first reproduced as a minimal test and checked against the known-issue register, so that an
   issue that is already known is not reported again.
2. It is reported privately within two working days of confirmation, through the channel each project names:

   | Target | Private channel |
   |---|---|
   | Filecoin Pay v1 | GitHub private vulnerability reporting on [FilOzone/filecoin-pay](https://github.com/FilOzone/filecoin-pay), as FilOz's [SECURITY.md](https://github.com/FilOzone/.github/blob/main/SECURITY.md) asks |
   | Filecoin Pay v2 (if in scope) | the private channel FilOz's [SECURITY.md](https://github.com/FilOzone/.github/blob/main/SECURITY.md) names at that time; never a public issue |
   | Solstice | GitHub private vulnerability reporting on [filecoin-project/solstice](https://github.com/filecoin-project/solstice) |
   | USDFC | the channel listed in Secured Finance's documentation: the [USDFC bug bounty](https://r.xyz/bug-bounty/programs/usdfc-bug-bounty-by-secured-finance) |
   | The FVM, the builtin actors or Lotus | the Filecoin bug bounty on Immunefi, as the [Filecoin Coordinated Disclosure Policy](https://fil.org/security/coordinated-disclosure-policy) asks |

   FF Security is informed of each report in parallel.
3. Nothing about a finding appears in this public repository, in CI logs, in commit messages or in reports until the
   maintainers confirm a fix or agree that it is not a vulnerability. This repository never holds an exploit for an
   unfixed issue. Before disclosure, the repository records only the date a report was sent, not its content.
4. The Filecoin policy aims to complete its process within 90 days. If a finding is still unfixed when the final report
   is due, the report holds a placeholder for it, and the finding is published in an addendum after the fix.
5. A finding made with grant funding is not submitted to a paid bug-bounty programme before the funder has been asked
   how it wants that handled.

## Reporting a problem in this repository

To report a security problem in this repository's own code (for example in the replay tool or a CI workflow), use
GitHub private vulnerability reporting on this repository (Security tab, "Report a vulnerability"). Do not open a
public issue for it.
