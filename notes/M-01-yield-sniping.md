# [Medium] Settled yield can be captured by last-minute stakers due to decoupled settle/distributeYield

## Summary
Late stakers can capture already-settled yield by entering the stake pool after `settle()` but before `distributeYield()`. The protocol distributes yield based on the current `sUSDM` supply rather than the set of eligible shares that existed during the accrual period.

## Location
- **File**: `src/core/MonetrixVault.sol`
- **Contract**: `MonetrixVault`
- **Functions**: `settle` (lines 364-375) and `distributeYield` (lines 377-415)
- **Related file**: `src/tokens/sUSDM.sol`
- **Function**: `injectYield` (lines 234-244)

## Category
Economic / MEV / reward distribution logic bug

## Technical Description
The yield distribution flow is split into two separate phases:

1. `settle(proposedYield)` transfers the earned USDC from the vault to `YieldEscrow` and records the settled yield.
2. `distributeYield()` pulls the settled yield back into the vault, mints `USDM`, and calls `sUSDM.injectYield(userShare)`.

The bug is that `injectYield` distributes value to the current `sUSDM` holders at distribution time, without accounting for stake eligibility during the original accrual period. There is no snapshot of eligible shares, no minimum warm-up delay for new stake, and no separation of settled yield from shares minted after `settle()`.

## Impact
- Original stakers can lose a significant portion of already-earned yield to opportunistic late entrants.
- The protocol’s reward economics are undermined, eroding long-term staking incentives.
- The exact attack window is deterministic and visible: once yield is parked in `YieldEscrow`, a late entrant can join and capture a pro-rata share.

## Exploit Scenario
1. User A stakes **1,000 USDM** and receives roughly **1,000 sUSDM**.
2. Operator calls `vault.settle(300_000)` to park **0.3 USDC** in `YieldEscrow`.
3. Attacker B deposits **1,000 USDC**, mints **1,000 USDM**, and stakes it into `sUSDM`.
4. Operator calls `vault.distributeYield()`.
5. `userShare = 300_000 * 70% = 210_000` is injected into `sUSDM`.
6. Since supply is now ~2,000 sUSDM, B owns ~50% and captures roughly **105,000** of the yield value despite not being staked during the accrual period.

## PoC
- **File**: `test/c4/C4Submission.t.sol`
- **Function**: `test_submissionValidity()`
- **Command**:
  ```bash
  forge test --match-path "test/c4/C4Submission.t.sol" --match-test "test_submissionValidity" -vvv
  ```
- **Expected output**:
  ```text
  [PASS] test_submissionValidity()
  Logs:
    Attacker B captured yield (in assets): 104999
    Total user yield distributed: 210000
  ```

## Fix Recommendation
Redesign yield distribution to use only eligible shares at settlement time, not the current share supply at distribution time.

Safe patterns include:
- reward-index model with activation delay for newly minted stake;
- staking snapshots that record eligible supply when `settle()` happens;
- mandatory warm-up period before new stake participates in yield.

Example sketch:

```solidity
struct StakeState {
    uint256 activeShares;
    uint256 pendingShares;
    uint64 eligibleFrom;
}

mapping(address => StakeState) internal stakeState;
uint256 internal totalActiveShares;
uint256 internal accYieldPerActiveShare;

function _activate(address user) internal {
    StakeState storage s = stakeState[user];
    if (s.pendingShares != 0 && block.timestamp >= s.eligibleFrom) {
        s.activeShares += s.pendingShares;
        totalActiveShares += s.pendingShares;
        s.pendingShares = 0;
    }
}

function _distributeUserYield(uint256 userShare) internal {
    require(totalActiveShares != 0, "no eligible stake");
    accYieldPerActiveShare += userShare * 1e18 / totalActiveShares;
}
```

## Remaining Risk
Even after fixing this distribution model, the `settle()` / `distributeYield()` ordering remains sensitive to timing. Using private order flow for these calls is still recommended to reduce residual MEV risk.

## References
- `MonetrixVault.sol: settle` / `distributeYield`
- `sUSDM.sol: injectYield`
- `README.md` — “Accountant 4-gate settle pipeline” priority area

## Severity
**Medium** — material economic impact, aligned with the project’s highest audit priority, and not listed as a publicly known issue.
