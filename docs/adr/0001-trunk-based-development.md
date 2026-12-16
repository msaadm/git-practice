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
- Faida: main ki history saaf rahegi. Har PR ek commit ban jayega, aur us ka title changelog ki tarah parha jayega.
- Qeemat: chhoti si typo fix ke liye bhi branch aur PR banana parega. Bypass list khali hai, is liye emergency mein bhi main khud seedha push nahi kar sakta.
- Qeemat: squash ke baad branch ke andar ke chhote commits main mein nahi dikhte. Is liye PR ka title soch samajh kar likhna parega.
