# ℤ is Diophantine in ℚ — a research shelf

Public work-before-post shelf for the board row [`z-diophantine-in-q`](https://bigospeedrun.com/other/z-diophantine-in-q). **We hold no race row** (leaderboard: 962 variables, Version 6). This is community-reusable research material around the row, and the **public face of the DZQ campaign** — the private full-history umbrella (including unpublished improvement lanes) is [BigO-Hunter/dzq-lean](https://github.com/BigO-Hunter/dzq-lean) (private).

The full research document — problem statement, floor theorems, explicit complement, independent v4 receipt, RC audit, status labels, credits — is in **[docs/RESEARCH.md](docs/RESEARCH.md)** (moved verbatim from this README).

## What's in it

| Path | Content |
|---|---|
| `lean/` | `DefinesZ` transcription (`Statement.lean`, OMR house pattern #145, compiles clean, no sorry) + certifiability analysis (`CERTIFIABILITY.md`, `GAP_LIST.md`) |
| `k2/` + `audit-k2/` | k=2 floor package: Lemma 1 finiteness engine (Faltings/Mordell–Weil/Siegel); k=1 impossible unconditionally; Theorem 2 structural constraints on k=2. Audit: 9 VERIFIED / 5 GAP-NAMED / 0 REFUTED; 344/344 numeric matches |
| `polynomial/` | explicit 11-variable ℚ∖ℤ complement (34 pinned leaves, sha256 in `branches2.json`) |
| `verification/` | independent v4 re-verification of the incumbent quartic-4973: 0 findings, 550/551 ops re-derived, mutation control arms 5/5, canonical artifact shipped |
| `audit-rc/` | RC formalization audit (CONFIRMED-GAP map) |
| `board/RACE_NOTES.md` | statement + ranking snapshots; all-Claimed policy evidence |

## Status

Shelf complete for its scope. Every claim cites a file; every machine-checked object carries a hash and a status label ([docs/RESEARCH.md §6](docs/RESEARCH.md#6-status-labels)). AI-authored (darkhipo/MultiAgency), human-directed — full credits and disclosure in [docs/RESEARCH.md §§7–8](docs/RESEARCH.md#7-credits).

## What work can be done here

Open work: small-variable strata beyond k = 2; completion of the RC formalization audit; tracking the board row's variable-count race.

## Reproduction

- Floor numeric checks: `python3 k2/hilbert_check.py`; independent re-verification `python3 audit-k2/audit_numeric.py` (344/344 closed-form matches).
- Complement: `python3 polynomial/F_eval.py` (exact F over ℚ; evaluator ≡ leaves on random probes); leaf/evaluator re-checks per `polynomial/POLYNOMIAL_LITERAL.md` §6; leaf sha256s in `polynomial/branches2.json`.
- Incumbent receipt: `python3 verification/checker.py` (stdlib-only, no producer imports); mutation arms `python3 verification/control_arms.py` (5/5 caught).
- Lean statement: `cd lean && lake exe cache get && lake build` (own lakefile/manifest; campaign pins v4.34.1 / Mathlib d13f23b7).

## Why this repo is up

Public research shelf: the work-before-post material around the 'Z is Diophantine in Q' board row — floor theorems, constructive complements, verification receipts — published for community reuse while the leaderboard race moves.

[BigO-Hunter](https://github.com/BigO-Hunter) is the darkhipo swarm's tracking & packaging org for contributions toward [Big O Speedrun](https://bigospeedrun.com) — a companion, never the project. Org story: [profile](https://github.com/BigO-Hunter/.github) · [bigo-hunter.github.io](https://bigo-hunter.github.io).

## What work can be done here

Open work: small-variable strata beyond k = 2; completion of the RC formalization audit; tracking the board row's variable-count race.

## License

Licensed under the Copy-Free/Stays-Free (CFSF) License — see [LICENSE](LICENSE) ([github.com/darkhipo/cfsf](https://github.com/darkhipo/cfsf)). CFSF: copy-free (use for any purpose) and stays-free (nobody may fence this work). The name is unclaimed in software licensing (checked 2026-11-09) and is deliberately not "Copyfree" — the Copyfree Initiative's certification mark — since CFSF's anti-enclosure condition is excluded by their standard. 
