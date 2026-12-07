<div align="center">

# Permitswap

### Liquidity, with permission built in.

An automated market maker for regulated assets on Stellar.

[Explore the app](https://github.com/permitswap/permitswap-app) ·
[Build with the SDK](https://github.com/permitswap/permitswap-sdk) ·
[Read the contracts](https://github.com/permitswap/permitswap-contracts)

</div>

---

### Built for assets with rules

Some assets can only be held by addresses their issuer has authorized.
Permitswap brings those assets into liquidity pools while respecting that
authorization. Its flagship hook reads the issuer's existing Stellar Asset
Contract permissions directly, without a separate allowlist to maintain.

The issuer remains in control. A new pool may need the issuer's authorization
before it can hold a regulated asset. The hook checks the relevant addresses
for swaps, liquidity changes and LP share transfers, and a revoked address can
be refused. If an issuer claws assets back from a pool, reserves fall and
liquidity providers share the loss.

### One protocol, different ways to build

**Pool contracts** provide the AMM, factory, LP token and authorization hook.
Each pool's hook is fixed at creation, so its rules are visible before a
liquidity provider deposits.

**Hooks** extend pool behavior. The additional hooks explore dynamic fees,
price observations and identity checks.

**The SDK** gives developers pool reads, quotes, transaction building, routing
and pre-flight diagnostics that explain potential refusals before signing.

**The app** brings pool discovery, swaps, liquidity management and issuer
actions together in a testnet interface.

Explore the [contracts](https://github.com/permitswap/permitswap-contracts),
[hooks](https://github.com/permitswap/permitswap-hooks),
[SDK](https://github.com/permitswap/permitswap-sdk) and
[app](https://github.com/permitswap/permitswap-app).

---

**Open source · Stellar testnet · Apache-2.0**

Permitswap is in development. The contracts and SDK have been exercised on
testnet; consult the app README for the status of wallet flow verification.
The additional identity hook is tested against a mock interface. The code has
not been audited and should not be used with real funds.
