# clone-lin-uniswap-v4-balancedelta

Experimental **LIN** clone of Uniswap v4 `BalanceDelta` leftover (uint64-scale
signed pair pack + checked component add/sub).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
  - `src/types/BalanceDelta.sol` sha256 `320d9c13dec135c3903729e66d3a1040fe86d537a7ee53728915012ca183af32` blob `4dca00e0bab69e1620830bdd7fcff1d284bfd6a8`
  - License MIT. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_balancedelta.lin`](src/lin_uniswap_v4_balancedelta.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_balancedelta_c11.c`](test/oracles/uniswap_v4_balancedelta_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_balancedelta_kernel.c`](test/oracles/uniswap_v4_balancedelta_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_balancedelta/` and `make uniswap-v4-balancedelta-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet int256. Not a production Uniswap v4 PoolManager.

Named goldens (uint64-scale, 16+16 two's-complement pack leftover of `or(shl(128,a0),and(MASK128,a1))`):

| id | inputs | result |
|---|---|---|
| pack(1,2) | a0=1 a1=2 | **65538** |
| unpack | slot=65538 | amount0=**1** amount1=**2** |
| pack(1,-2) | a0=1 a1=-2 | **131070** unpacks 1\|-2 |
| pack(-1,2) | a0=-1 a1=2 | **4294901762** |
| add credit/debt | (1000,-400)+(0,500) | **(1000,100)** pack **65536100** |
| sub to ZERO | (1000,100)-(1000,100) | **0** |
| swap net-zero | (-1000,997)+(1000,-997) | **0** |
| WAD / I16MAX+1 / I16MIN-1 | | **ok=0** |

amount0 / amount1 are arguments (Solidity uses Yul `shl`/`sar`/`signextend` of
int128 packed in int256, then `SafeCast.toInt128`). Distinct from CurrencyDelta
leftover (unsigned account\|currency pack) and PackedUint128Math leftover
(unsigned halves).

## Reproduce proofs (in lin-open)

```
make uniswap-v4-balancedelta-proof
```

## Not claimed

Yul / `int256` / `int128` / `SafeCast` / `sar` / `signextend` / `shl`.
LIN replacing Uniswap or the EVM. TVL or dollar savings. zk soundness.
CurrencyDelta leftover (cloned separately). PackedUint128Math leftover
(cloned separately). LiquidityMath.addDelta leftover (cloned separately).
