# fevm-invariants

Independent invariant and property testing of three Filecoin EVM (FEVM) deployments:

- **Filecoin Pay v1** (FilOz): the payment-rail contract under Filecoin Onchain Cloud. **Filecoin Pay v2** is included
  only if a tagged release or an audit-frozen commit exists by 22 March 2027.
- **USDFC** (Secured Finance): a Liquity v1-style stablecoin backed by FIL.
- **Solstice** (filecoin-project): the FIP-0118 contracts `ServiceRewardsActor` (SRA) and `StreamWeightActor` (SWA),
  which write the service-stream share map and the stream weights into the f02 reward actor.

The plan was written for Filecoin Public Goods Funding (FilPGF), R&D RFP 1 "Complementary Security Testing of Filecoin
EVM Deployments". This is testing work, not a full audit, and it does not change the target contracts.

## Status

**Planning. Harness work starts in January 2027.**

There is no code in this repository yet. It holds the plan, the property list ([PROPERTIES.md](PROPERTIES.md)) and the
disclosure policy ([SECURITY.md](SECURITY.md)), so that the plan can be checked before any code exists.

## Method

1. **Coverage map and known-issue register, per target.** Before any property is written, the target's specification,
   tests, audit reports and open issues are read. The coverage map records which behaviours are already tested and how
   (unit test, invariant, symbolic check, audit finding). The known-issue register lists every issue already reported;
   a known issue becomes an expected failure, so the suite reports it as "known" and nobody receives a duplicate report.
   The map is shared with FF Security and the maintainers before any campaign runs, so that no property is written twice.
2. **Stateful invariant fuzzing.** For each target, a handler contract exposes every external entry point and is called
   in random order with random arguments. The handler keeps ghost variables, a running record of what the system should
   hold. After every call, invariant functions compare the real state with that record and with the specification, and
   a failing sequence is shrunk to the shortest one that still fails.
   - Foundry's invariant runner is the main engine. Medusa runs the same handlers as a second engine.
   - For USDFC, the existing Echidna tester is extended and run in CI. The unmodified Solidity 0.7.6 sources are compiled
     with solc 0.7.6 and the bytecode is deployed into a Solidity 0.8 test project, so the code under test is the
     audited code.
3. **Targeted symbolic checks.** Halmos proves a property for every input inside stated bounds, on small functions that
   move value. Every result states its bounds and assumptions; a check that times out is reported as a timeout, not as
   a pass.
4. **Replay on a real Filecoin VM.** The fuzz campaigns run on the Ethereum VM inside `forge`, where the FVM precompiles
   and the f02 actor are Solidity mocks. A replay tool sends every call sequence of the corpus, as real transactions, to
   [`fvm-anvil`](https://github.com/Kubuxu/fvm-anvil), a local node that executes them with `ref-fvm` and Filecoin's
   builtin actors. A Lotus local devnet is the fallback, for example if `fvm-anvil` lacks the FIP-0118 f02 actor. After
   each call the tool reads the same state on both sides and records every difference in result, revert or state. The
   same node measures, in Filecoin gas, the operations that must always stay possible.
5. **FEVM edge-case pack.** Tests for the places where the official Filecoin documentation says the FEVM behaves
   differently from Ethereum (one actor at two addresses, callers that are not Ethereum accounts, precompile exit codes,
   bare-value sends, the transfer gas stipend, 30-second epochs with null rounds), applied to all targets and reusable by
   other FEVM projects.

The full property list, with IDs, is in [PROPERTIES.md](PROPERTIES.md).

## Targets and pinned commits

Read on 11 December 2026. Each pinned commit was the head of the target's default branch when it was read. Filecoin
Pay v2 changes almost daily; if it enters scope, its suite uses the tagged release or audit-frozen commit that brought
it in.

| Target | Repository | Pinned commit | Toolchain |
|---|---|---|---|
| Filecoin Pay v1 | [FilOzone/filecoin-pay](https://github.com/FilOzone/filecoin-pay) | [`04ded6a`](https://github.com/FilOzone/filecoin-pay/commit/04ded6af6c15c4b5d98545f393dc656004d4aede) | Solidity 0.8.30, Foundry |
| USDFC | [Secured-Finance/stablecoin-contracts](https://github.com/Secured-Finance/stablecoin-contracts) | [`ea5e205`](https://github.com/Secured-Finance/stablecoin-contracts/commit/ea5e2053455f7febae0167ab2c4376856d493525) (branch `develop`) | Solidity 0.7.6, Hardhat, Echidna |
| Solstice SRA and SWA | [filecoin-project/solstice](https://github.com/filecoin-project/solstice) | [`7fb7b4e`](https://github.com/filecoin-project/solstice/commit/7fb7b4eda6d0718dcad70f0603af5484d144a966) (`version.json`: v1.0.2) | Solidity 0.8.36, Foundry, Halmos |
| Filecoin Pay v2 (only if stable) | [FilOzone/filecoin-pay-v2](https://github.com/FilOzone/filecoin-pay-v2) | [`665823e`](https://github.com/FilOzone/filecoin-pay-v2/commit/665823e846cab875b5c764b9d94c598ee5354050) (no release yet) | Solidity, Foundry |

The targets will be added as git submodules at these commits. CI runs every suite against the pinned commits, plus a
weekly job against each target's latest default branch that reports drift without failing the build.

## Milestones

Work starts on Monday 11 January 2027. If the start moves, every date moves by the same number of days.

| Milestone | Weeks | Dates |
|---|---|---|
| 1. Coverage maps and the Filecoin Pay v1 invariant suite | 1 to 5 | 11 January to 12 February 2027 |
| 2. USDFC invariant suite, symbolic checks and Filecoin-gas bounds | 6 to 10 | 15 February to 19 March 2027 |
| 3. Solstice SRA and SWA suites, FEVM pack, Filecoin Pay v2 if stable, final report | 11 to 14 | 22 March to 16 April 2027 |

## Planned repository layout

```
filecoin-pay/   Filecoin Pay v1 handler and properties PAY-*; v2 differential suite only if v2 is stable
usdfc/          USDFC harness over the unmodified 0.7.6 sources, properties USDFC-*, the extended Echidna tester
solstice/       SRA and SWA handlers, properties SOL-*
fevm-pack/      FEVM edge-case tests FEVM-*, each linked to the documentation sentence it comes from
replay/         real-FVM replay tool (fvm-anvil, Lotus local devnet as fallback)
```

Each target runs from a clean checkout with one command: `make filecoin-pay`, `make usdfc`, `make solstice`,
`make fevm-pack`. Published campaign results use fixed seeds, and the corpus is checked in so that anyone can replay it.
The documents (coverage maps, known-issue registers, the property catalogue, the Filecoin-gas table and the final
report) are published here as each milestone completes.

## How to follow progress

- Watch this repository on GitHub. Each milestone's code, campaign logs and documents are committed here, and the status
  line above is updated when a milestone completes.
- Questions about the plan or a property: open a GitHub issue. Do not use issues for security findings; see
  [SECURITY.md](SECURITY.md).
- Nothing about a finding in a target appears here before the maintainers confirm a fix or agree that it is not a
  vulnerability.

## Licence

Dual-licensed under the MIT licence ([LICENSE-MIT](LICENSE-MIT)) or the Apache License 2.0
([LICENSE-APACHE](LICENSE-APACHE)), at your option. This is the same licence pair that Filecoin Pay and Solstice use.
