# GIWA PUMP

A new GIWA PUMP repository based directly on the official Ammora SDK examples.

## Implementation baseline
- Network: GIWA Sepolia
- Chain ID: `91342`
- SDK: `@ammora-protocol/sdk@0.4.3` (the supplied official Launchpad examples and lockfile pin 0.4.3)
- Node: `24.18.0` (`.nvmrc`)
- Environment template: `.env.giwa.example`
- Transaction sending is disabled by default: `AMMORA_SEND=0`

This preserves the official TypeScript examples and launchpad workflow. It is a code/CLI foundation, not yet a browser-based wallet UI.

## First read-only setup

```bash
npm ci
cp .env.giwa.example .env
npm run quickstart:verify
npm run quickstart:configs -- 5
```

Never upload `.env`, private keys, seed phrases, or wallet recovery phrases to GitHub. Do not enable transaction sending until deployment, Config, fees, wallet, and transaction preview are independently reviewed.

## Launchpad workflow

Read `LAUNCHPAD.md` first. The official examples cover Config inspection/creation, token launch, curve quotes, trading, final fill, and migration. Key files:
- `src/launch/create-launch.ts`
- `src/launch/quote-curve.ts`
- `src/launch/final-fill-and-graduate.ts`
- `src/launch/migrate.ts`
- `src/shared/env.ts`
- `src/shared/run.ts`

## Version note

The uploaded official examples archive explicitly pins SDK `0.4.3`. This project retains that pin so the supplied examples and lockfile stay aligned. The initial product brief mentioned `0.4.4`; upgrading must wait until the corresponding 0.4.4 API and launchpad examples are verified. No compatibility is assumed.

## Next stage

Build the browser interface and connect it to the verified SDK flow. The UI must show transaction plans before wallet approval and must not expose a server-side private key.
