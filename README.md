# Loan & Raffles

On-chain lending and raffle smart contracts paired with a Next.js, TypeScript, tRPC, and Prisma web interface.

## Contract architecture and verification

- **Formally verified contract artifacts (`js/build/`).** Smart contracts compiled with Reach/SMT verification for state transitions and asset-conservation invariants.
- **ABI and network integration (`js/`).** Includes compiled contract bytecode (`bytecode.ts`), lending and raffle ABIs (`loanaib.json`, `raffleabi.json`), and TronWeb integration (`tronweb.js`).
- **Web application (`src/`).** Type-safe full-stack interface built on Next.js, tRPC, Prisma, and Tailwind CSS.

## Local setup

```bash
pnpm install
cp .env.example .env
pnpm dev
```
