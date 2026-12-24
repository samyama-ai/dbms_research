---
id: 14-main-memory-db/recovery-correctness-verification
title: "Provably-Correct Recovery Verification"
topic: 14-main-memory-db
status: open
first_added: 2026-06
last_reviewed: 2026-12
last_substantive_update: 2026-12
stale_since: ""
provenance: synthesized
refs_checked: 2026-12
---

# Provably-Correct Recovery Verification

> **Topic:** Main-Memory Databases · **ID:** `14-main-memory-db/recovery-correctness-verification` · **Status:** open

## 1. Problem Statement
An IMDB's durability relies on the interplay of **write-ahead logging, checkpointing/snapshotting, and replay**. A bug in any of these — a missed log record, a torn checkpoint, a replay that reorders dependent writes, a fuzzy-checkpoint inconsistency — silently corrupts the recovered state, often undetected until much later. The problem: **formally verify (machine-checked) that a given logging + checkpoint + replay design recovers, after any crash, a state that is *externally consistent* — i.e. reflects exactly a prefix-closed, serializable set of committed transactions consistent with what clients were told — under a realistic crash/persistence model.**

Variants:
- *Decision (verification):* given a recovery protocol $P$ and a crash model $\mathcal{C}$, does $P$ satisfy the recovery correctness specification $\varphi$? (Undecidable in general; the practical target is mechanized proof for a concrete $P$.)
- *Synthesis:* derive a provably-correct recovery procedure from a logging spec.
- *Bug-finding:* exhaustively/model-check small instances for counterexamples (bounded).

## 2. Mathematical Foundations
The specification is **opacity / strict serializability + crash-consistency (prefix recovery)**. Define histories of transactions; the recovered state after a crash at point $\pi$ must equal the state produced by some serial schedule of exactly the transactions whose commit was *durable* at $\pi$, and that set must be **prefix-closed** w.r.t. client acknowledgments (no acknowledged commit lost, no unacknowledged/uncommitted effect surviving) — this is **external consistency** in the Spanner sense (Corbett et al., OSDI 2012).

The crash model must capture **persistence semantics**: which stores have reached non-volatile/replicated stable storage at crash time, allowing reordering and partial (torn) writes within the not-yet-fenced window. This is formalized by **persistency memory models** (Pelley–Chen–Wenisch, "Memory Persistency", ISCA 2014) and crash-consistency logics: **separation logic under crashes** — notably **Perennial / Crash Hoare Logic** (Chajed et al., SOSP 2019; Chen et al., FSCQ, SOSP 2015), which add a *crash condition* and *recovery obligation* to Hoare triples $\{P\}\,c\,\{Q\}\,\{Q_{\text{crash}}\}$. ARIES (Mohan et al., TODS 1992) is the reference algorithm whose invariants (repeating history, redo/undo idempotence, CLRs) are exactly what must be proven: **idempotent replay** and **monotone recovery** are the core lemmas. Linearizability/strict-serializability of the live concurrency control is a precondition.

## 3. State of the Art (SOTA)
- **Systems-SOTA (verified storage):** **FSCQ** (Chen et al., SOSP 2015) — first machine-checked crash-safe file system (Coq, CHL); **Perennial/GoJournal** (Chajed et al., SOSP 2019, OSDI 2021) — verified concurrent crash-safe journaling; **VeriBetrKV** (Hance et al., OSDI 2020) — verified crash-safe key-value store with a B^ε-tree. Verified consensus: **Verdi/IronFleet** (Wilcox et al., PLDI 2015; Hawblitzel et al., SOSP 2015) machine-check replicated state machines (Raft/Paxos) including liveness. Model-checking: **TLA+/TLC** specs of ARIES-style recovery and of logging protocols; **MongoDB/AWS** use TLA+ for replication-recovery design.
- **Theory-SOTA:** ARIES correctness arguments (Mohan et al.) and serializability theory (Bernstein–Hadzilacos–Goodman) give the paper-proof foundation; opacity (Guerraoui–Kapałka) specifies transactional-memory correctness.

## 4. Upper Bound
The constructive upper bound is **existence of fully machine-checked crash-safe storage stacks**: FSCQ, Perennial/GoJournal, and VeriBetrKV demonstrate that logging + recovery for a storage engine can be proven correct end-to-end in a proof assistant under an explicit crash model, with idempotent-replay and prefix-recovery lemmas discharged. IronFleet shows the *full* RSM (incl. recovery-relevant safety and liveness) is mechanizable. These bound the problem: it is *achievable* for concrete systems, at high proof-engineering cost (proof-to-code ratios of $\sim$5–20×).

## 5. Lower Bound
General verification is **undecidable** (Rice's theorem / reduction from halting for arbitrary recovery code over unbounded state), so no algorithm verifies all protocols — only mechanized per-system proofs or bounded model checking are possible. **FLP** bounds verified *liveness* of recovery under asynchrony. Bounded model checking faces **state-explosion** (PSPACE-hard reachability), and the crash/persistency nondeterminism multiplies the state space (every store reordering within the unfenced window). Information-theoretically, recovery cannot reconstruct state that was never made durable — so any "loss-window" $W>0$ design provably cannot be verified to a $W=0$ spec; the spec must match the achievable guarantee (links to *durability-volatile-only*).

## 6. The Gap
We can verify *specific* engines at great cost, and we can model-check *bounded* instances, but there is **no scalable, reusable methodology** that takes a real IMDB's logging+checkpoint+replay and yields a machine-checked external-consistency proof against a realistic persistency model with concurrency — proofs don't compose across the live concurrency-control layer and the crash-recovery layer cleanly, and persistency-model fidelity to real hardware/replication is incomplete. Genuinely open: closing it needs compositional crash+concurrency logics and far lower proof cost (more automation/synthesis).

## 7. Current Research (as of December 2026)
Threads: compositional crash-and-concurrency separation logics (Perennial line) extended to full transactional engines; verified MVCC + recovery co-proofs; auto-active verification (Dafny/Verus) to cut proof cost; SMT/model-checking of persistency-model reorderings for recovery *(frontier — verify)*; verified durability over replicated (network-only) stable storage tying into consensus proofs. Groups: MIT (Kaashoek/Zeldovich — FSCQ/Perennial), CMU (Chajed), UW (Tatlock/Wang — verified systems, VeriBetrKV), Microsoft Research (IronFleet/Verus), Technion/EPFL (transactional opacity).

- **OpenAlex co-citation frontier (2024–2026):** Recent work simultaneously citing multiple foundational references of this problem includes Lattuada et al. (2024) on *Verus: A Practical Foundation for Systems Verification* ([DOI](https://doi.org/10.1145/3694715.3695952)).

## 8. Future Work
- Compositional logics proving concurrency control and crash recovery *together* for one engine.
- Drastically cheaper proofs via synthesis / auto-active verification at engine scale.
- High-fidelity persistency + replication models so the verified spec matches real durability ($W$).

## 9. Key References
- **[Foundational]** Mohan, C., Haderle, D., Lindsay, B., Pirahesh, H., Schwarz, P. *ARIES: A Transaction Recovery Method Supporting Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging.* ACM TODS, 1992. — [DOI](https://doi.org/10.1145/128765.128770)
- **[Foundational]** Pelley, S., Chen, P., Wenisch, T. *Memory Persistency.* ISCA, 2014. — [DOI](https://doi.org/10.1145/2678373.2665712)
- **[SOTA]** Chen, H., Ziegler, D., Chajed, T., Chlipala, A., Kaashoek, M. F., Zeldovich, N. *Using Crash Hoare Logic for Certifying the FSCQ File System.* SOSP, 2015. — [DOI](https://doi.org/10.1145/2815400.2815402)
- **[SOTA]** Chajed, T., Tassarotti, J., Kaashoek, M. F., Zeldovich, N. *Verifying Concurrent, Crash-Safe Systems with Perennial.* SOSP, 2019. — [DOI](https://doi.org/10.1145/3341301.3359632)
- **[SOTA]** Hance, T., et al. *Storage Systems are Distributed Systems (So Verify Them That Way) — VeriBetrKV.* OSDI, 2020. — [USENIX](https://www.usenix.org/conference/osdi20/presentation/hance)
- **[SOTA]** Hawblitzel, C., et al. *IronFleet: Proving Practical Distributed Systems Correct.* SOSP, 2015. — [DOI](https://doi.org/10.1145/2815400.2815428)
- **[Foundational]** Corbett, J., et al. *Spanner: Google's Globally-Distributed Database.* OSDI, 2012. — [USENIX](https://www.usenix.org/conference/osdi12/technical-sessions/presentation/corbett) — [DOI](https://doi.org/10.5555/2387880.2387905)
- **[SOTA]** Andrea Lattuada, Travis Hance, et al.. *Verus: A Practical Foundation for Systems Verification.* 2024. — [DOI](https://doi.org/10.1145/3694715.3695952)

## 10. Worked Example

Consider a tiny WAL with three records and a crash. The log (LSN : action) is:

$$1:\langle T_1\,\text{begin}\rangle,\;\; 2:\langle T_1\,\text{write } x{=}5\rangle,\;\; 3:\langle T_1\,\text{commit}\rangle,\;\; 4:\langle T_2\,\text{write } y{=}9\rangle$$

WAL invariant: a data page may persist only after its log record. Suppose the crash makes
LSNs $1$–$3$ durable but **not** $4$, and the page holding $x$ never flushed. ARIES
recovery runs three passes. *Analysis*: reconstructs that $T_1$ committed, $T_2$ did not.
*Redo (repeating history)*: replays LSN $2$, so $x{=}5$ is restored — idempotent, since
re-applying $x{=}5$ yields the same state. *Undo*: rolls back $T_2$'s uncommitted $y{=}9$
(none durable here, so a no-op), writing a CLR to keep undo idempotent under a second crash.

External-consistency check: the recovered set is exactly $\{T_1\}$, which is prefix-closed
w.r.t. acknowledgments — $T_1$'s client got its commit ack and $x{=}5$ survives; $T_2$ was
never acknowledged and leaves no trace. The proof obligation $\{P\}\,c\,\{Q\}\,\{Q_{\text{crash}}\}$
is discharged by showing redo and undo are idempotent and recovery is monotone.

---
*Part of the [DBMS Research catalog](../../README.md).*
