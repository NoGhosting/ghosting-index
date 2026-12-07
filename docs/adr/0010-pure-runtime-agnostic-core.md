# ADR-0010: Pure, zero-dependency, runtime-agnostic core package

**Status:** Accepted · **Date:** 2026-12-07

## Context

The logic has to run where each job board needs it: in the browser (tracker, prompts), in Node
backends, and in Deno (e.g. Supabase Edge Functions, imported via `npm:`). Dependencies and
runtime-specific APIs would break one of these or add supply-chain risk to job boards.

## Decision

`@noghosting/ghosting-index` is pure TypeScript, **ESM**, with **zero runtime dependencies** and
**zero I/O**. No `Date.now()` in logic (time is passed as `now`), no Node-specific APIs
(`Buffer`, `fs`, Node `crypto`). Crypto for signed answer links (`/server` subpath) uses
**WebCrypto** (`globalThis.crypto.subtle`) only. The repo is a monorepo with npm workspaces;
React hooks live in a separate package (`@noghosting/react`).

## Alternatives considered

- **Node-first package with polyfills**: heavier bundles and fragile in Deno.
- **Separate packages per runtime**: duplicated logic and risk of divergence.

## Consequences

- One code path for all runtimes, tested against the same vectors.
- Some conveniences (date libraries, schema validators) are unavailable in the core; small
  helpers are written in-house.
