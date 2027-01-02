# ADR 0003: Frontend and API description

- Status: Proposed (issue #7)
- Date: 2026-12-06

## Context

The MVP is responsive web for desktop and mobile (#1). Every client must use the same shared versioned player-facing API (#6). Contributors, including AI-assisted ones, need a well-known, strongly typed stack. The frontend technology choice is owned by #7.

## Decision

Build the frontend as a React and TypeScript single-page app with Vite. Describe the API in a hand-written OpenAPI 3.1 document (spec-first), validate it in CI, and generate the TypeScript client from it.

## Consequences

- The web app has no server of its own, so it uses the same player-facing API as every other client.
- The OpenAPI document is reviewed like code; the backend is tested against it (#11).
- No server-side rendering; acceptable because the app is used logged in.

## Alternatives

Next.js (adds a Node server alongside the Rust API), SvelteKit, Leptos (smaller ecosystems). Generating OpenAPI from Rust code (utoipa) is viable; spec-first was preferred so the contract is designed and reviewed before implementation (#10).
