# Permitswap

**Compliant liquidity for regulated assets on Stellar.**

Permitswap is an open-source automated market maker built for assets whose
issuers control who can hold them. Its flagship pool hook checks the issuer's
existing Stellar Asset Contract authorization, so trading and liquidity follow
the issuer's rules without a separate authorization registry.

## How it works

1. An issuer authorizes eligible wallets to hold a regulated asset.
2. A pool is created with a hook that defines its rules. The hook is fixed at
   creation so liquidity providers can see the rules before depositing.
3. The issuer authorizes the pool to hold the asset. Until then, the pool is
   waiting for clearance and cannot accept that asset.
4. Traders and liquidity providers can check eligibility before signing. The
   hook checks authorization again when the transaction runs.

Liquidity provider shares represent exposure to both assets. The flagship hook
checks authorization for swaps, liquidity changes and share transfers. An issuer
can revoke authorization or claw back an asset according to its configured rules.
A pool clawback reduces its reserves, and liquidity providers share the loss.

## Repositories

| Repository | What it does |
| --- | --- |
| [permitswap-contracts](https://github.com/permitswap/permitswap-contracts) | Soroban pool, factory, LP token and issuer authorization hook |
| [permitswap-hooks](https://github.com/permitswap/permitswap-hooks) | Additional hooks for dynamic fees, price observations and identity checks |
| [permitswap-sdk](https://github.com/permitswap/permitswap-sdk) | TypeScript SDK for pool reads, quotes, pre-flight checks, transactions and routing |
| [permitswap-app](https://github.com/permitswap/permitswap-app) | Testnet app for exploring pools, swapping, providing liquidity and issuer actions |

## Principles

- **Issuer authorization is the source of truth.** The flagship hook reads the
  authorization already enforced by the asset contract.
- **Explain before signing.** Pre-flight checks help users understand why an
  action may be refused. The chain makes the final decision.
- **Make the rules visible.** A pool's hook is fixed at creation, and a pool
  awaiting issuer clearance is a normal part of its lifecycle.
- **Build in the open.** The project is open source under Apache-2.0.

## Try it

Start with the [app setup guide](https://github.com/permitswap/permitswap-app#running-it)
to run the interface against Stellar testnet. For integration examples, see the
[SDK README](https://github.com/permitswap/permitswap-sdk#the-pieces).

## Status

Permitswap is in development and targets Stellar testnet. The contracts and
SDK have been exercised on testnet; the app README describes the wallet flows
that still need end-to-end verification. The additional identity hook is tested
against a mock interface. The code has not been audited and should not be used
with real funds.
