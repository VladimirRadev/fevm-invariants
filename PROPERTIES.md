# Properties

This is the starting property catalogue. No property is implemented yet (see the status line in [README.md](README.md)).

- Each invariant is checked after every handler call unless marked otherwise.
- "(extends existing)" marks a property that an existing suite of the target already checks; it is re-run on the real
  Filecoin VM instead of being rewritten.
- Where a public open issue already describes a deviation from a property, that issue is in the known-issue register and
  the suite reports it as "known", not as a new finding.
- When a property is implemented, its entry gains the source it was derived from (specification section, audit finding
  or issue) and a statement of what it does not prove.

## Filecoin Pay v1 (`FilecoinPayV1`)

| ID | Property | Contract / function |
|---|---|---|
| PAY-1 | Solvency per token: for each token, native FIL included, the contract's balance is at least the sum of all accounts' `funds`, including the contract's own fee account. | `Account.funds`; every deposit, withdraw, settle and fee path |
| PAY-2 | Conservation: for each token, the sum of `funds` plus everything withdrawn plus everything burned equals everything deposited, tracked with ghost totals (fee-on-transfer tokens are modelled separately). | `deposit*`, `withdraw`, `withdrawTo`, `burnForFees`, settlement |
| PAY-3 | Lockup cover: after settlement, every account's `lockupCurrent` is at most its `funds` (SPEC.md: "account locked funds are always covered by account balance"). | `settleAccountLockup`, `Account.lockupCurrent` |
| PAY-4 | Settlement progress: a rail's `settledUpTo` never decreases and never passes the current epoch, or `endEpoch` for a terminated rail. | `settleRail`, `Rail.settledUpTo`, `Rail.endEpoch` |
| PAY-5 | No overpayment: the total a payee receives on a rail never exceeds the sum of rate times epochs over its rate segments plus its one-time payments, and a validator can only lower a payment. | `settleRail`, `modifyRailPayment`, validator `validatePayment` |
| PAY-6 | Termination guarantee: once a rail is terminated, the remaining obligation up to `endEpoch` is fully covered by the payer's lockup, and settlement up to `endEpoch` needs no new deposit. | `terminateRail`, `settleRail`, `finalizeTerminatedRail` |
| PAY-7 | Operator usage: an operator's `rateUsage` and `lockupUsage` equal the sums over that operator's live rails for the payer and token (open issue #274, listed under "Known Issues" in the Filecoin Pay documentation, is registered as an expected deviation). | `OperatorApproval.rateUsage`, `OperatorApproval.lockupUsage`; `createRail`, `modifyRailPayment`, `modifyRailLockup`, `terminateRail` |
| PAY-8 | Rate-change queue: queued rate changes are in increasing epoch order and are consumed in that order. | `Rail.rateChangeQueue`, `modifyRailPayment`, `settleRail` |
| PAY-9 | Fee split: payee amount plus operator commission plus network fee equals the settled amount, and the network fee is the rounded-up share the contract defines. | `calculateAndPayFees`, `NETWORK_FEE_NUMERATOR`, `NETWORK_FEE_DENOMINATOR` |
| PAY-10 | Withdrawal liveness: a user can always withdraw `funds - lockupCurrent` of a standard token. | `withdraw`, `withdrawTo` |
| PAY-11 | Native payouts and burns: every native-FIL payout delivers exactly the stated amount to the intended recipient or reverts with no state change, and a fee burn lowers the contract's FIL balance by exactly the fee. | `withdraw`, `withdrawTo` (`FVMPay.pay`); fee burns (`FVMPay.burn`) |

### Filecoin Pay v2 (`FilecoinPayV2`), only if a tagged release or audit-frozen commit exists by 22 March 2027

| ID | Property | Contract / function |
|---|---|---|
| PAYV2-1 | Differential: the same payment schedule run on v1 and v2 gives the same amounts paid by the payer and received by the payee; every difference is reported. | `FilecoinPayV1` and `FilecoinPayV2` rail and settlement functions |
| PAYV2-2 | Permission isolation: a grantee can act only inside the permission it was granted. | `FilecoinPayV2` permission layer |

## USDFC

| ID | Property | Contract / function |
|---|---|---|
| USDFC-1 | Debt conservation: USDFC total supply equals the active debt plus the defaulted debt recorded in ActivePool and DefaultPool (extends existing Echidna property). | `DebtToken.totalSupply`, `ActivePool.getDebt`, `DefaultPool.getDebt` |
| USDFC-2 | Collateral tracking: each pool's internal FIL total is at most its real FIL balance, and the sum of the pools' internal totals equals all collateral deposited minus all collateral paid out. | `getFIL` of `ActivePool`, `DefaultPool`, `StabilityPool`, `CollSurplusPool` |
| USDFC-3 | Sorted troves: the trove list is sorted by nominal collateral ratio and its size equals the number of active troves (extends existing). | `SortedTroves`, `TroveManager.getNominalICR` |
| USDFC-4 | Borrower safety: no borrower operation leaves the borrower's trove below the minimum collateral ratio in normal mode, and no operation in recovery mode lowers the total collateral ratio below what the rules allow. | `BorrowerOperations` (`openTrove`, `adjustTrove`, `withdrawColl`, `withdrawDebtToken`), `TroveManager.getTCR` |
| USDFC-5 | Liquidation eligibility: only troves below the liquidation threshold for the current mode can be liquidated. | `TroveManager.liquidate`, `liquidateTroves`, `batchLiquidateTroves` |
| USDFC-6 | Redemption: redemptions start from the trove with the lowest collateral ratio that is not below the minimum, and the redeemer receives FIL worth the redeemed USDFC minus the fee at the price used. | `TroveManager.redeemCollateral` |
| USDFC-7 | Stability Pool: the sum of compounded deposits never exceeds the USDFC held by the pool, and every depositor can withdraw (extends the existing "all depositors can withdraw" test; open issues #51 and #53 are registered as known). | `StabilityPool.getCompoundedDebtTokenDeposit`, `getTotalDebtTokenDeposits`, `withdrawFromSP` |
| USDFC-8 | Price feed: `fetchPrice` never returns zero, and the primary-to-fallback state machine only moves along the transitions the code documents, with time advanced in 30-second epochs. | `PriceFeed.fetchPrice` |
| USDFC-9 | Token signatures: an EIP-2612 permit or EIP-3009 authorisation can be used once only and only by the intended party. | `DebtToken.permit`, `transferWithAuthorization`, `receiveWithAuthorization`, `cancelAuthorization` |
| USDFC-10 | Native payouts: every FIL payout path delivers exactly the stated amount to the intended recipient or reverts with no state change, and FIL that arrives through a bare-value send never changes any accounting result. | FIL payouts of `ActivePool`, `StabilityPool`, `CollSurplusPool` |

## Solstice (`ServiceRewardsActor` = SRA, `StreamWeightActor` = SWA)

| ID | Property | Contract / function |
|---|---|---|
| SOL-1 | Share total: every share map written to f02 sums to exactly 1e18 (extends existing; now also checked against the real f02 actor). | SRA `submitShares`, `_computeShares` |
| SOL-2 | Proportionality: each orchestrator's share is within one unit of its exact proportion of the quarter's volume, and an orchestrator with more volume never receives a smaller share. | SRA `_computeShares` |
| SOL-3 | One wallet, one orchestrator: no two admitted orchestrators resolve to the same Filecoin actor ID. | SRA `addOrchestrator`, `replaceWallet` |
| SOL-4 | Quarter windows: volumes are posted only in the posting window, corrected only in the verification window, shares are submitted once per quarter, and an older quarter can never overwrite a newer one. | SRA `postVolume`, `correctVolume`, `submitShares` |
| SOL-5 | Capacity: admitted orchestrators never exceed 64, the f02 recipient limit. | SRA `addOrchestrator`, `setAdmittedLists` |
| SOL-6 | Governance: every governed change needs both owners' approval of identical calldata, a reverted execution leaves the task pending, and a single owner can cancel only what the code allows. | SRA governed functions (`UnanimousGovernance`, `PendingTask`) |
| SOL-7 | SWA weights (new suite): every weight write that f02 accepts keeps the non-burn weights at most 1, quarterly gate steps never exceed 5 percent (`STEP = 5e16`), and the permissionless `quarterlyGateCheck` takes effect at most once per quarter, including when it lands between two writes of a retune (closed issue #60). | SWA `setWeightRecords`, `setDistribution`, `quarterlyGateCheck` |
| SOL-8 | Error translation: every call to f02 either returns exit code 0, or the SRA or SWA reverts or records the failure, and no success event follows a non-zero exit code (closed issues #55 and #74). | `FVMRewards` calls through the `CALL_ACTOR_BY_ID` precompile |
| SOL-9 | Mock fidelity (checked by replay, not after every handler call): for every corpus sequence, the Solidity f02 mock and the real f02 actor return the same exit code and leave the same readable state. | `test/mocks/FVMRewardActor.sol` against the real f02 actor |

## FEVM edge-case pack (applies to every target)

Each item is a behaviour stated in the official Filecoin documentation (docs.filecoin.io, source in
`filecoin-project/filecoin-docs`). Each test will link to the sentence it comes from.

| ID | Property | Documentation page |
|---|---|---|
| FEVM-1 | One actor, two addresses: every per-party record and every uniqueness check gives a defined, documented result when one actor is named by both its f410 address and its masked ID address. | Difference with Ethereum |
| FEVM-2 | Callers that are not Ethereum accounts: every handler also calls as actors whose CALLER is a masked ID address (for example f1 and f3 accounts), and every property must still hold. | Difference with Ethereum |
| FEVM-3 | Precompile exit codes: every call through a call-actor precompile is exercised with exit codes equal to, above and below 0, and a non-zero code never produces a success event or a state change that assumes success. | Precompiles |
| FEVM-4 | Precompile gas: the gas of every precompile path is measured in Filecoin gas, because the FEVM does not usually enforce gas limits on precompile calls. | Difference with Ethereum |
| FEVM-5 | Bare-value sends: FIL that arrives through `method 0`, which runs no contract code, never breaks any accounting, and no logic depends on `address(this).balance` equalling an internal total. | Difference with Ethereum |
| FEVM-6 | Gas stipend: re-entrancy through every payout path is checked with the FEVM budget for Solidity `transfer` and `send` (10 million Filecoin gas instead of 2,300 Ethereum gas). | Difference with Ethereum |
| FEVM-7 | Epochs: handlers advance time in 30-second epochs with random null rounds, against every time-dependent rule of each target. | Blocks and tipsets |
| FEVM-8 | ID addresses are not re-org stable: a review item, not a fuzz test, for every place a contract stores an actor ID assigned in the same epoch. | Address types |

## Filecoin-gas liveness bounds (measured on the real-FVM node)

Each bound is measured at the largest state the contract allows, or the largest state tested, and reported in the
Filecoin-gas table.

| ID | Operation that must stay possible | Contract / function |
|---|---|---|
| GAS-1 | A payee can settle a rail. | Filecoin Pay `settleRail` |
| GAS-2 | A user can withdraw unlocked funds. | Filecoin Pay `withdraw` |
| GAS-3 | An undercollateralised trove can be liquidated. | USDFC `TroveManager.liquidate` |
| GAS-4 | USDFC can be redeemed. | USDFC `TroveManager.redeemCollateral` |
| GAS-5 | A share map with the maximum of 64 orchestrators fits in a block. | Solstice SRA `submitShares` |

## Symbolic checks (Halmos, bounded)

Each check states its bounds and assumptions. A check that times out is reported as a timeout, not as a pass.

| ID | Property | Contract / function |
|---|---|---|
| SYM-1 | For up to a bounded number of orchestrators, the shares sum to exactly 1e18 and no share differs from its exact proportion by more than one unit. | Solstice SRA `_computeShares` |
| SYM-2 | For one settled segment, payee amount plus commission plus network fee equals the settled amount, and the fee is the rounded-up value the specification defines. | Filecoin Pay settlement and `calculateAndPayFees` |
| SYM-3 | For bounded inputs, the decayed base rate and the Stability Pool product-and-sum update do not underflow and stay within their stated bounds. | USDFC `ProtocolMath`, `StabilityPool` |
