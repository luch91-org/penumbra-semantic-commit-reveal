# Penumbra · SemanticCommitReveal

> Part of [**Penumbra**](https://github.com/luch91/penumbra) -- a grimoire of GenLayer Intelligent Contract primitives that treat AI-validator disagreement as a measurement instrument, not a bug. This repo holds one primitive, extracted so it can be deployed, forked, and reused independently. The parent repo has the full 20-primitive catalog, the thesis, and cross-primitive design docs (CLAUDE.md, DECISIONS.md).

### 5. SemanticCommitReveal ✅ `contracts/semantic_commit_reveal.py`
- **Purpose.** Commit-reveal where a reveal is valid if it *means* the commitment, defeating a dishonest pivot at reveal time -- bind the hash deterministically, but let consensus judge whether the public statement is a faithful instantiation of the privately committed intent.
- **Consensus.** `comparative` on (decrypted commit intent) vs (revealed statement) under a "same intent" principle, run only after a plain deterministic `sha256(intent + salt) == committed hash` check binds the reveal to the pre-image -- exactly as the spec describes, no deviation on this point.
- **State.** No reveal-window timestamps (this runner has no clock at all -- see CLAUDE.md); an explicit `COMMIT`/`REVEAL` phase advanced by one owner-only call instead. Two independent append-only `DynArray` archives (`commits`, `reveals`) each paired with a `TreeMap[Address, u256]` "1 + index" existence map, rather than a single mutable `TreeMap[Address, Commit]` -- see the contract's docstring and DECISIONS.md for why.
- **API.** `commit(hash)` · `open_reveal_phase()` (owner-only) · `reveal(intent, salt, statement) -> bool` · `phase_now()` · `count()` · `reveal_count()` · `get(id)` · `get_reveal(id)` · `commit_of(who)` · `reveal_of(who)` · `has_revealed(who)`.
- **Reuse.** Sealed-bid auctions and votes where exact wording shouldn't be game-able.
- **Note.** Reveal is single-shot: consumed (via the `reveals`/`reveal_index` write) regardless of whether the semantic gate accepts, so there is no free retry loop to probe the LLM for wording that slips through.

## Deployed (studionet)

- **Address:** `0xb54322cc0FE6a8468F674B1A966792e50757B05A`
- **Deploy tx:** `0x373ff1331a0d0e24c542539078cdace01d19061a505547474e94f6805647fa1b`
- **Constructor args:** (none)

Studio's sandbox state can reset between sessions -- if this address no longer resolves, redeploy from `contracts/semantic_commit_reveal.py` with the same constructor args.

## Build & test

Targets the `py-genlayer` runner, pinned to a runner hash (see the `# { "Depends": ... }` header in `contracts/semantic_commit_reveal.py`) -- floating tags like `py-genlayer:test` are rejected at deploy, since every validator must resolve to the same runner binary or consensus breaks.

- **Studio:** paste `contracts/semantic_commit_reveal.py` into [studio.genlayer.com](https://studio.genlayer.com), deploy, and exercise the read/write methods directly.
- **CLI:** `genlayer deploy --contract contracts/semantic_commit_reveal.py --args ...`
- **Tests** (requires Python 3.12+):
  ```bash
  conda create -n genlayer python=3.12 -y && conda activate genlayer
  pip install -r requirements-dev.txt
  gltest --network studionet
  ```
  Tests assert invariants (preconditions, dedupe, ledger math, score ranges) rather than exact LLM wording -- a borderline case may occasionally need a re-run since the underlying model is non-deterministic; that's expected, not a bug.

## License

MIT. See `LICENSE`.
