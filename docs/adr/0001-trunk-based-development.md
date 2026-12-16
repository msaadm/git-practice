# ADR 0001: Trunk-based development with squash merge

## Status
Accepted (2026-12-16)

## Context
Main branch ko isliye protect karna tha, ke koi ghalti ya jaan boojh kar direct push na karde, kiunke main branch humesha stable or ready to deploy honi chahiye.

## Decision
Ruleset banaya hai default branch ke liye jisme yeh rules hain:
- Restrict deletions
- Block force pushes
- Require Linear History
- Require Signed Commits
- Require a pull Request
- Allowed merge methods: Squash Only

## Consequences
Ab kisi bhi change ke liye PR banani hogi, or woh squash hokar Main branch me merge hojayegi.
