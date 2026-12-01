<script lang="ts">
	import { onMount } from "svelte";
	import { base } from "$app/paths";
	import Icon from "@iconify/svelte";
	import { profile } from "$lib/data/portfolio";

	/* ───────────────────────── types ───────────────────────── */

	type Owner = "mine" | "team" | "shared";

	type Lang = "lean" | "rust" | "config";

	type CodeBlock = {
		lang?: Lang;
		label: string;
		file: string;
		code: string;
		gloss: string;
	};

	type TheoremData = {
		kicker: string;
		title: string;
		em: string;
		owner: Owner;
		credit: string;
		points: string[];
		lean?: CodeBlock;
		rust?: CodeBlock;
		note?: string;
		rustFirst?: boolean;
	};

	type Slide = {
		id: string;
		short: string;
		part: string;
		theorem?: TheoremData;
	};

	/* ───────────────────── theorem slide content ───────────────────── */

	const kr3Threshold: TheoremData = {
		kicker: "KR3 · Weighted quorum",
		title: "Strict two-thirds,",
		em: "with no division.",
		owner: "mine",
		credit: "Weights.lean · PR #204 → #217",
		points: [
			"Votes are weighted by stake, not counted by head. A set's weight is the sum of its members' weights.",
			"“More than 2/3 of the total” is written as 3 · support > 2 · total — whole numbers only, no rounding.",
			"Lean proves its threshold predicate is exactly the inequality the Rust code evaluates."
		],
		lean: {
			label: "strict_two_thirds_iff_openTheta",
			file: "lean/LeanVerification/Weights.lean",
			code: `abbrev wt (w : Validator → ℕ) (S : Finset Validator) : ℕ :=
  ∑ p ∈ S, w p
abbrev OpenTheta w p q S : Prop :=
  q * wt w S > p * totalWeight w        -- wt(S) > (p/q)·W

theorem strict_two_thirds_iff_openTheta (w) (S) :
    wt w S * 3 > totalWeight w * 2 ↔ OpenTheta w 2 3 S`,
			gloss:
				"The general “more than p/q of the weight” predicate, specialised to 2/3, is the Rust inequality."
		},
		rust: {
			label: "strict_two_thirds",
			file: "consensus/cordiality.rs:655",
			code: `fn strict_two_thirds(support_weight: u128, total_weight: u128) -> bool {
    let Some(weighted_support) = support_weight.checked_mul(3) else {
        return false;
    };
    let Some(threshold) = total_weight.checked_mul(2) else {
        return false;
    };
    weighted_support > threshold
}`,
			gloss:
				"Same cross-multiplication. Overflow returns false, so it can only fail a quorum, never pass one."
		}
	};

	const kr3Overlap: TheoremData = {
		kicker: "KR3 · Weighted quorum",
		title: "Two quorums always",
		em: "share weight.",
		owner: "mine",
		credit: "Weights.lean · commit 7de7cce1",
		points: [
			"If A holds more than p₁/q and B more than p₂/q of the weight, their overlap holds more than (p₁+p₂−q)/q.",
			"With 2/3 + 2/3 − 1 the overlap is more than 1/3 of all weight.",
			"Add an honest set H above 2/3 and the triple overlap A ∩ B ∩ H is never empty: some honest validator is in both quorums."
		],
		lean: {
			label: "weighted_overlap · honest_triple_intersection",
			file: "lean/LeanVerification/Weights.lean",
			code: `lemma weighted_overlap (w) (p₁ p₂ q : ℕ) (hpq : q ≤ p₁ + p₂)
    (A B : Finset Validator)
    (hA : OpenTheta w p₁ q A) (hB : OpenTheta w p₂ q B) :
    OpenTheta w (p₁ + p₂ - q) q (A ∩ B)

theorem honest_triple_intersection (w) (p q : ℕ) (hθ : q * 2 ≤ p * 3)
    (H A B : Finset Validator) (hH : OpenTheta w p q H)
    (hA : OpenTheta w p q A) (hB : OpenTheta w p q B) :
    (A ∩ B ∩ H).Nonempty`,
			gloss: "Proved for arbitrary natural-number weights, not just the four-validator example."
		},
		note: "An honest validator never approves two conflicting blocks, so two conflicting quorums cannot both form."
	};

	const kr3Twined: TheoremData = {
		kicker: "KR3 · Weighted quorum",
		title: "Not just two:",
		em: "n-twinedness.",
		owner: "mine",
		credit: "Weights.lean · commit 7de7cce1",
		points: [
			"Generalises the overlap to any number n of quorums: they all share at least one common validator.",
			"The condition is arithmetic on the threshold: q · (n − 1) ≤ p · n.",
			"A second family, n_twinedness_F, states the same thing for “at most F weight excluded” quorums."
		],
		lean: {
			label: "n_twinedness_theta",
			file: "lean/LeanVerification/Weights.lean",
			code: `theorem n_twinedness_theta (w) (p q n : ℕ) (hq : 0 < q) (hn : 0 < n)
    (hθ : q * (n - 1) ≤ p * n) (O : ℕ → Finset Validator)
    (hO : ∀ i < n, OpenTheta w p q (O i)) :
    ((Finset.range n).inf O).Nonempty`,
			gloss:
				"If each of the n sets O 0 … O (n−1) clears the threshold, their common intersection is non-empty."
		},
		rust: {
			label: "weighted_super_ratifies",
			file: "consensus/cordiality.rs:459",
			code: `// Related scenario test (docs/lean/05b):
test_weighted_ratification::
  weighted_super_ratifies_same_creator_conflicts_cannot_both_pass`,
			gloss:
				"Rust never computes an n-way intersection; the test exercises a related concrete scenario only."
		}
	};

	const kr2Two: TheoremData = {
		kicker: "KR2 · Alignment with runtime semantics",
		title: "Rust has two notions —",
		em: "so Lean does too.",
		owner: "shared",
		credit: "Equivocation.lean · with Simon · commit 6234e060",
		points: [
			"Rust's detector reports same-creator forks at one depth; its approval rule rejects any observed incomparable same-creator sibling.",
			"I split the first round-free definition into Fork (any depth) and Equivocation (Fork at the same depth).",
			"Depth is computed exactly as Rust does: 0 for genesis, 1 + max over predecessors."
		],
		lean: {
			label: "Fork · Equivocation · blockDepth",
			file: "lean/LeanVerification/Equivocation.lean",
			code: `def Fork (B) (b₁ b₂) : Prop :=
  b₁ ∈ B.keys ∧ b₂ ∈ B.keys ∧ creatorOf B b₁ = creatorOf B b₂ ∧
  b₁ ≠ b₂ ∧ ¬ Observes B b₁ b₂ ∧ ¬ Observes B b₂ b₁

def Equivocation (B) (hV) (b₁ b₂) : Prop :=
  Fork B b₁ b₂ ∧ blockDepth B hV b₁ = blockDepth B hV b₂`,
			gloss:
				"A fork is two incomparable blocks by one creator; an equivocation is a fork at the same depth."
		},
		rust: {
			label: "equivocation_blocks_at_round · approves",
			file: "consensus/cordiality.rs:66 · consensus/approval.rs:33",
			code: `equivocation_blocks_at_round(..)  // same-creator forks at one depth
approves(..)                      // rejects any observed incomparable
                                  // same-creator sibling`,
			gloss: "Each Rust check now has a Lean definition that says exactly the same thing."
		}
	};

	const kr2Depth: TheoremData = {
		kicker: "KR2 · Alignment with runtime semantics",
		title: "Same depth means",
		em: "they cannot see each other.",
		owner: "shared",
		credit: "Equivocation.lean · commits d595c0f3, 6234e060",
		points: [
			"Observing a block strictly lowers its depth, so two distinct blocks at the same depth are incomparable.",
			"This is the fact KR4 needs: two rival leaders of one wave are automatically an equivocation.",
			"I also modelled “validate before insert” (CandidateObserves / CandidateAcknowledges), because Rust checks a block before adding it."
		],
		lean: {
			label: "depth_strict_of_precedes · same_depth_incomparable",
			file: "lean/LeanVerification/Equivocation.lean",
			code: `theorem depth_strict_of_precedes ...
    (h : Relation.TransGen (DirectPred B) b₁ b₂) :
    blockDepth B hV b₂ < blockDepth B hV b₁

theorem same_depth_incomparable ... (hne : b₁ ≠ b₂)
    (hd : blockDepth B hV b₁ = blockDepth B hV b₂) :
    ¬ Observes B b₁ b₂ ∧ ¬ Observes B b₂ b₁`,
			gloss:
				"Ancestors are always shallower; equal depth plus distinct means neither observes the other."
		},
		note: "HonestIn is deliberately stronger than “not flagged by Rust's same-depth detector”: it rules out forks at any depth."
	};

	const kr4Defs: TheoremData = {
		kicker: "KR4 · Finalized-leader safety",
		title: "Votes on votes,",
		em: "all stake-weighted.",
		owner: "mine",
		credit: "Approval.lean · 194 lines, 100% mine · PR #229",
		points: [
			"Ratifies: a block observes approvals of the leader from a validator set with a strict 2/3 bond majority.",
			"SuperRatifies: a strict 2/3 set of validators each produced a block that ratifies the leader.",
			"Both are monotone: adding blocks never removes a ratification (ratifies_mono, superRatifies_mono)."
		],
		lean: {
			label: "StrictTwoThirdsMaj · Ratifies · SuperRatifies",
			file: "lean/LeanVerification/Approval.lean (simplified)",
			code: `def StrictTwoThirdsMaj bonds validators S : Prop :=
  3 * bondOf bonds S > 2 * bondOf bonds validators

def Ratifies bonds validators B r b : Prop := ∃ S ⊆ validators,
  (∀ v ∈ S, ∃ a, Observes B r a ∧ creatorOf B a = some v ∧
     Approves B a b) ∧ StrictTwoThirdsMaj bonds validators S

def SuperRatifies bonds validators B witness b : Prop := ∃ R ⊆ validators,
  (∀ v ∈ R, ∃ r ∈ witness, creatorOf B r = some v ∧
     Ratifies bonds validators B r b) ∧ StrictTwoThirdsMaj …`,
			gloss: "The same 3 · support > 2 · total rule from KR3, applied at two levels."
		},
		rust: {
			label: "weighted_ratifies · weighted_super_ratifies",
			file: "consensus/cordiality.rs:324 · :459",
			code: `weighted_ratifies(..)        // ratification by bonded stake
weighted_super_ratifies(..)  // super-ratification by bonded stake
approval::approves(..)       // consensus/approval.rs:33`,
			gloss: "One Lean definition per Rust predicate."
		}
	};

	const kr4Helper: TheoremData = {
		kicker: "KR4 · Finalized-leader safety",
		title: "Reusing KR3",
		em: "over a finite committee.",
		owner: "mine",
		credit: "Approval.lean · commit 478abd40",
		points: [
			"KR3 assumed a finite validator type. The protocol model uses NodeId = Nat, which is infinite.",
			"So I re-proved the triple intersection over an explicit validators : Finset, with bonds as weights.",
			"approves_exclusion connects KR2: a block that acknowledges an equivocation approves neither branch."
		],
		lean: {
			label: "finset_honest_triple_intersection",
			file: "lean/LeanVerification/Approval.lean",
			code: `theorem finset_honest_triple_intersection (bonds) (validators)
    (H A B : Finset NodeId)
    (hH : H ⊆ validators) (hA : A ⊆ validators) (hB : B ⊆ validators)
    (hHmaj : StrictTwoThirdsMaj bonds validators H)
    (hAmaj : …A) (hBmaj : …B) :
    (A ∩ B ∩ H).Nonempty`,
			gloss: "Any two 2/3-bond quorums and the 2/3-bond honest set share at least one validator."
		},
		rust: {
			lang: "lean",
			label: "approves_exclusion",
			file: "lean/LeanVerification/Approval.lean",
			code: `theorem approves_exclusion (B) (hV) (b₁ b₂ approver)
    (heq : Equivocation B hV b₁ b₂)
    (hack : Acknowledges B approver b₁ b₂) :
    ¬ Approves B approver b₁ ∧ ¬ Approves B approver b₂`,
			gloss: "The KR2 bridge: a block that has seen both branches approves neither."
		}
	};

	const kr4Theorem: TheoremData = {
		kicker: "KR4 · The headline theorem",
		title: "One wave,",
		em: "one final leader.",
		owner: "mine",
		credit: "Finality.lean · 225 lines, 100% mine · commit fca9e055",
		points: [
			"If honest validators hold a strict 2/3 bond majority and none of them forks, two blocks that are both final leaders of the same wave are the same block.",
			"Every hypothesis is an explicit argument — nothing is hidden in an axiom.",
			"#print axioms reports only Lean's standard three."
		],
		lean: {
			label: "no_conflicting_finals",
			file: "lean/LeanVerification/Finality.lean",
			code: `theorem no_conflicting_finals
    (bonds : NodeId → ℕ) (validators : Finset NodeId)
    (B : Blocklace) (hV : ValidBlocklace B)
    (wave wavelength : ℕ) (_hwl : 0 < wavelength)
    (sel : ℕ → Option NodeId)
    (honestNodes : Finset NodeId)
    (hH_sub : honestNodes ⊆ validators)
    (hH_maj : StrictTwoThirdsMaj bonds validators honestNodes)
    (hHonest : ∀ v ∈ honestNodes, HonestIn B v)
    (b₁ b₂ : BlockId)
    (hb₁ : FinalLeader bonds validators B hV wave wavelength sel b₁)
    (hb₂ : FinalLeader bonds validators B hV wave wavelength sel b₂) :
    b₁ = b₂`,
			gloss: "Read the last three lines: two final leaders of one wave must be equal."
		},
		rust: {
			label: "is_weighted_final_leader",
			file: "consensus/finality.rs:230 · :319 · :349",
			code: `is_weighted_final_leader(..)
weighted_final_leader_for_wave(..)
latest_weighted_final_leader(..)`,
			gloss: "The Rust finality path this theorem is about (via checkFinal_iff in the KR5 replay)."
		}
	};

	const kr4Mono: TheoremData = {
		kicker: "KR4 · Finality monotonicity",
		title: "Once final,",
		em: "always final.",
		owner: "mine",
		credit: "Ordering.lean · commits 236d4faa, a1a25ff6",
		points: [
			"A SubBlocklace B ⊆ B′ keeps every block of B unchanged. That is what “the DAG grew” means.",
			"I proved every ingredient survives growth: observation, creator, depth, approval, ratification, super-ratification.",
			"So a leader that is final in B is still final in any larger B′. Finality never reverts."
		],
		lean: {
			label: "FinalLeader_of_subBlocklace",
			file: "lean/LeanVerification/Ordering.lean",
			code: `def SubBlocklace (B B' : Blocklace) : Prop :=
  ∀ b blk, B.lookup b = some blk → B'.lookup b = some blk

theorem FinalLeader_of_subBlocklace (bonds) (validators)
    (B B' : Blocklace) (hV) (hV') (wave wavelength) (sel)
    (hsub : SubBlocklace B B') (b : BlockId)
    (hfin : FinalLeader bonds validators B hV wave wavelength sel b) :
    FinalLeader bonds validators B' hV' wave wavelength sel b`,
			gloss: "Adding blocks can never un-finalize a leader."
		},
		rust: {
			label: "weighted_tau_with_cache",
			file: "consensus/ordering.rs",
			code: `// Mapped test (docs/lean/05b):
test_ordering::
  weighted_tau_with_cache_updates_when_latest_weighted_leader_changes`,
			gloss: "This is the ingredient the later τ prefix-safety proof builds on."
		}
	};

	const kr4Sel: TheoremData = {
		kicker: "KR4 · Type alignment & honest boundary",
		title: "Match Rust's types,",
		em: "name the trust.",
		owner: "shared",
		credit: "Mine: commit 3e86c799 · τ proofs: nursu79 & ermijeremy",
		points: [
			"Rust's leader selector returns None when a wave has no leader, so I changed sel to ℕ → Option NodeId.",
			"In my KR4 version, τ was opaque and its prefix property was an axiom — a deliberate, documented trust boundary.",
			"That axiom is gone: nursu79 made τ executable (tauRef, PR #247) and ermijeremy proved prefix safety (PR #247, #269). Today the project has 0 axioms."
		],
		lean: {
			label: "sel : ℕ → Option NodeId",
			file: "lean/LeanVerification/Finality.lean",
			code: `def leaderBlocksOfWave B hV wave wavelength
    (sel : ℕ → Option NodeId) : Set BlockId :=
  {b | b ∈ B.keys ∧ creatorOf B b = sel wave ∧
       blockDepth B hV b = leaderRoundOfWave wave wavelength}`,
			gloss: "A leader block: created by the selected leader, at the wave's leader round."
		},
		rust: {
			label: "leader selector",
			file: "consensus/wave.rs:67 · :79",
			code: `Fn(u64) -> Option<NodeId>   // None: no leader this wave
leader_round_of_wave(..)
leader_blocks_of_wave(..)`,
			gloss: "Same shape on both sides, so a wave with no leader is modelled, not ignored."
		}
	};

	const r06Snapshot: TheoremData = {
		kicker: "Issue 06 · Rust refactor",
		title: "Freeze the weights",
		em: "you decide with.",
		owner: "mine",
		credit: "weight_snapshot.rs · 275 lines, 10 tests · commit 33107440",
		rustFirst: true,
		points: [
			"Before, weighted decisions read stake from a live, mutable map.",
			"Now each decision runs against an immutable WeightSnapshot with a fingerprint id — the same weight_table_hash the trace and the Lean replay use.",
			"Finality captures the snapshot once per scan, so a weight change cannot split one scan across two tables."
		],
		rust: {
			label: "WeightSnapshot",
			file: "consensus/weight_snapshot.rs",
			code: `pub struct WeightSnapshot {
    id: WeightSnapshotId,
    bonds: Arc<BTreeMap<NodeId, u64>>,
}

pub fn total(&self) -> Option<u128> {
    self.bonds.values().try_fold(0u128, |total, weight| {
        total.checked_add(u128::from(*weight))
    })
}`,
			gloss: "Sorted, shared, read-only weights; the total fails closed (None) on overflow."
		},
		lean: {
			lang: "config",
			label: "Trace sidecar: weight table hash",
			file: "lean/traces/*.weights.json",
			code: `"weight_table_hash": "b6f0dc51bec55cd8"
-- Lean recomputes this hash itself.
-- "A hash alone is never treated as quorum evidence."`,
			gloss: "WeightSnapshotId = the trace's FNV-1a-64 fingerprint over sorted node_id:weight rows."
		}
	};

	const r06Cert: TheoremData = {
		kicker: "Issue 06 · Rust refactor",
		title: "Return the evidence,",
		em: "not just true.",
		owner: "mine",
		credit: "certificate.rs · 336 lines, 10 tests · commits d2d94dae, 799b5d56",
		rustFirst: true,
		points: [
			"Rust used to work out who formed the quorum and with how much stake — then return only a bool.",
			"Now weighted ratification, super-ratification and finality return a ThresholdCertificate; the bool versions delegate via .is_some().",
			"Anyone can re-check a certificate against a weight table without the blocklace."
		],
		rust: {
			label: "verify_quorum_against",
			file: "consensus/certificate.rs:150 (trimmed)",
			code: `pub fn verify_quorum_against(&self, weights: &WeightSnapshot) -> bool {
    if weights.id() != &self.weight_snapshot { return false; }
    // reject repeated approvers; recompute support from \`weights\`
    support == self.approver_weight
        && weights.total() == Some(self.total_weight)
        && self.satisfies_threshold()   // 3·support > 2·total
}`,
			gloss:
				"Recomputes stake from the supplied table; rejects duplicates, wrong totals and a wrong snapshot id."
		},
		lean: {
			label: "Lean counterpart: WCert",
			file: "lean/LeanVerification/WCert.lean",
			code: `structure WCert (Validator : Type*) where
  accepted : Finset Validator
  weight : ℕ
def WCert.Invariant (w) (c : WCert Validator) : Prop :=
  c.weight = wt w c.accepted`,
			gloss: "Conceptual match — accepted set plus weight. Not yet linked one-to-one."
		}
	};

	const r06Cache: TheoremData = {
		kicker: "Issue 06 · Rust refactor",
		title: "Caches keyed by",
		em: "the real table.",
		owner: "mine",
		credit: "ordering.rs · commits 30e937d5, 799b5d56",
		points: [
			"The ordering cache used a DefaultHasher fingerprint, which is not stable across Rust releases.",
			"It is now keyed by WeightSnapshotId — the canonical, trace-compatible fingerprint.",
			"A 64-bit id “catches accidents, not substitution”, so the cache also compares the full snapshot. A forced-collision test proves another table's result is never returned."
		],
		rust: {
			label: "forced-collision regression test",
			file: "consensus/ordering.rs · weight_snapshot.rs",
			code: `// A forced id collision between two genuinely different tables.
assert_eq!(left.id(), colliding.id(), "collision not forced");
// … the cache must still treat them as different tables.`,
			gloss:
				"Same fingerprint, different weights → different answers. Collision isolation is tested, not assumed."
		}
	};

	/* ───────────────────────── slide list ───────────────────────── */

	const slides: Slide[] = [
		{ id: "cover", short: "Cover", part: "Intro" },
		{ id: "agenda", short: "Agenda", part: "Intro" },
		{ id: "why", short: "Why formal verification", part: "Intro" },
		{ id: "lean60", short: "Lean in 60 seconds", part: "Intro" },
		{ id: "plan", short: "The quarter plan", part: "Plan & status" },
		{ id: "deps", short: "Issue dependency graph", part: "Plan & status" },
		{ id: "status", short: "Scoreboard per KR", part: "Plan & status" },
		{ id: "stats", short: "Headline numbers", part: "Plan & status" },
		{ id: "timeline", short: "Timeline", part: "Plan & status" },
		{ id: "mymap", short: "My contribution map", part: "Plan & status" },
		{ id: "boot-pin", short: "Pinned project & scaffold", part: "Issue 00" },
		{ id: "boot-ci", short: "CI gate against sorry", part: "Issue 00" },
		{ id: "boot-branch", short: "Branching & PR checklist", part: "Issue 00" },
		{ id: "kr3-threshold", short: "Strict 2/3, no division", part: "KR3", theorem: kr3Threshold },
		{ id: "kr3-quorum", short: "Interactive quorum overlap", part: "KR3" },
		{ id: "kr3-overlap", short: "Quorum overlap theorem", part: "KR3", theorem: kr3Overlap },
		{ id: "kr3-twined", short: "n-twinedness", part: "KR3", theorem: kr3Twined },
		{ id: "kr3-boundary", short: "Exactly 2/3 does not count", part: "KR3" },
		{ id: "kr3-wcert", short: "WCert incremental evidence", part: "KR3" },
		{ id: "kr3-rust", short: "KR3 Lean ↔ Rust map", part: "KR3" },
		{ id: "kr2-two", short: "Fork vs Equivocation", part: "KR2", theorem: kr2Two },
		{ id: "kr2-depth", short: "Depth lemmas", part: "KR2", theorem: kr2Depth },
		{ id: "kr4-intuition", short: "Waves, leaders, votes", part: "KR4" },
		{ id: "kr4-defs", short: "Ratifies & SuperRatifies", part: "KR4", theorem: kr4Defs },
		{ id: "kr4-helper", short: "Triple intersection helper", part: "KR4", theorem: kr4Helper },
		{ id: "kr4-theorem", short: "no_conflicting_finals", part: "KR4", theorem: kr4Theorem },
		{ id: "kr4-proof", short: "Proof sketch", part: "KR4" },
		{ id: "kr4-mono", short: "Finality monotonicity", part: "KR4", theorem: kr4Mono },
		{ id: "kr4-sel", short: "sel type & τ boundary", part: "KR4", theorem: kr4Sel },
		{ id: "kr4-assume", short: "What KR4 assumes", part: "KR4" },
		{ id: "r06-why", short: "Proofs drove the refactor", part: "Issue 06" },
		{ id: "r06-snapshot", short: "WeightSnapshot", part: "Issue 06", theorem: r06Snapshot },
		{ id: "r06-cert", short: "ThresholdCertificate", part: "Issue 06", theorem: r06Cert },
		{ id: "r06-cache", short: "Cache isolation", part: "Issue 06", theorem: r06Cache },
		{ id: "r06-result", short: "Diff, tests, deferred gaps", part: "Issue 06" },
		{ id: "integrate", short: "Integration · PR #252", part: "Issue 06" },
		{ id: "team-found", short: "KR1 & KR2 foundations", part: "Team context" },
		{ id: "team-pipeline", short: "KR5 trace → replay → CI", part: "Team context" },
		{ id: "team-mapping", short: "Negative tests & mapping", part: "Team context" },
		{ id: "team-tau", short: "τ ordering proofs", part: "Team context" },
		{ id: "team-equiv", short: "τ equivocation safety", part: "Team context" },
		{ id: "team-slash", short: "PoR slashing track", part: "Team context" },
		{ id: "caveat-proof", short: "What the proofs do not say", part: "Caveats & next" },
		{ id: "caveat-eng", short: "Engineering & doc gaps", part: "Caveats & next" },
		{ id: "next", short: "Next steps", part: "Caveats & next" },
		{ id: "close", short: "Q&A", part: "Caveats & next" }
	];

	const slideCount = slides.length;
	const slideIndex = (id: string) => slides.findIndex((slide) => slide.id === id);

	const agendaParts = Array.from(new Set(slides.map((slide) => slide.part)))
		.filter((part) => part !== "Intro")
		.map((part) => {
			const members = slides.filter((slide) => slide.part === part);
			return {
				part,
				start: slideIndex(members[0].id),
				items: members.map((slide) => slide.short)
			};
		});

	/* ───────────────────────── navigation ───────────────────────── */

	let activeSlide = $state(0);
	let deckElement = $state<HTMLElement>();

	function goToSlide(index: number) {
		activeSlide = Math.max(0, Math.min(slideCount - 1, index));
	}

	function toggleFullscreen() {
		if (!document.fullscreenElement) {
			deckElement?.requestFullscreen();
			return;
		}

		document.exitFullscreen();
	}

	onMount(() => {
		const handleKeydown = (event: KeyboardEvent) => {
			const target = event.target as HTMLElement | null;
			if (target?.closest("button") && (event.key === " " || event.key === "Enter")) return;

			if (event.key === "ArrowRight" || event.key === " " || event.key === "PageDown") {
				event.preventDefault();
				goToSlide(activeSlide + 1);
			}

			if (event.key === "ArrowLeft" || event.key === "PageUp") {
				event.preventDefault();
				goToSlide(activeSlide - 1);
			}

			if (event.key === "Home") {
				event.preventDefault();
				goToSlide(0);
			}

			if (event.key === "End") {
				event.preventDefault();
				goToSlide(slideCount - 1);
			}
		};

		window.addEventListener("keydown", handleKeydown);
		return () => window.removeEventListener("keydown", handleKeydown);
	});

	/* ───────────────────── quorum playground (KR3) ───────────────────── */

	const validators = [
		{ id: "A", w: 40 },
		{ id: "B", w: 30 },
		{ id: "C", w: 20 },
		{ id: "D", w: 10 }
	];
	const TOTAL = 100;

	type Rule = "two-thirds" | "majority";
	type Row = "q1" | "q2" | "faulty";

	let q1 = $state<string[]>(["A", "B"]);
	let q2 = $state<string[]>(["A", "C", "D"]);
	let faulty = $state<string[]>([]);
	let rule = $state<Rule>("two-thirds");

	const weightOf = (ids: string[]) =>
		validators.filter((v) => ids.includes(v.id)).reduce((sum, v) => sum + v.w, 0);

	function toggleMember(row: Row, id: string) {
		const flip = (list: string[]) =>
			list.includes(id) ? list.filter((x) => x !== id) : [...list, id].sort();
		if (row === "q1") q1 = flip(q1);
		if (row === "q2") q2 = flip(q2);
		if (row === "faulty") faulty = flip(faulty);
	}

	function rowHas(row: Row, id: string) {
		if (row === "q1") return q1.includes(id);
		if (row === "q2") return q2.includes(id);
		return faulty.includes(id);
	}

	function preset(name: "paper" | "majority" | "broken") {
		if (name === "paper") {
			rule = "two-thirds";
			q1 = ["A", "B"];
			q2 = ["A", "C", "D"];
			faulty = [];
		}
		if (name === "majority") {
			rule = "majority";
			q1 = ["A", "C"];
			q2 = ["B", "C", "D"];
			faulty = ["C"];
		}
		if (name === "broken") {
			rule = "two-thirds";
			q1 = ["A", "B"];
			q2 = ["A", "C", "D"];
			faulty = ["A"];
		}
	}

	const passes = (w: number) => (rule === "two-thirds" ? 3 * w > 2 * TOTAL : 2 * w > TOTAL);
	const inequality = (w: number) =>
		rule === "two-thirds"
			? `3·${w} = ${3 * w} ${3 * w > 2 * TOTAL ? ">" : "≤"} 200`
			: `2·${w} = ${2 * w} ${2 * w > TOTAL ? ">" : "≤"} 100`;

	const w1 = $derived(weightOf(q1));
	const w2 = $derived(weightOf(q2));
	const ok1 = $derived(passes(w1));
	const ok2 = $derived(passes(w2));
	const overlap = $derived(q1.filter((id) => q2.includes(id)));
	const overlapHonest = $derived(overlap.filter((id) => !faulty.includes(id)));
	const faultyWeight = $derived(weightOf(faulty));
	const honestAssumption = $derived(3 * (TOTAL - faultyWeight) > 2 * TOTAL);
	const threshold = $derived(rule === "two-thirds" ? (2 / 3) * 100 : 50);

	const verdict = $derived.by(() => {
		if (!ok1 || !ok2)
			return {
				tone: "neutral",
				text: "At least one set is not a quorum under this rule, so there is nothing to conflict."
			};
		if (overlapHonest.length > 0)
			return {
				tone: "safe",
				text: `Safe: the overlap contains honest ${overlapHonest.join(", ")}. An honest validator never approves two conflicting blocks.`
			};
		if (overlap.length === 0)
			return { tone: "danger", text: "Danger: the two quorums are disjoint." };
		return {
			tone: "danger",
			text:
				`Danger: the overlap {${overlap.join(", ")}} is entirely faulty — it can vote for both sides.` +
				(rule === "two-thirds" && !honestAssumption
					? " This breaks the theorem's assumption: faulty stake must stay below 1/3."
					: "")
		};
	});

	/* ───────────────────── WCert stepper (KR3) ───────────────────── */

	let certAccepted = $state<string[]>([]);
	let certWeight = $state(0);
	let certLog = $state<{ key: number; text: string; dup: boolean }[]>([]);
	let logKey = 0;

	function acceptSigner(id: string) {
		const v = validators.find((x) => x.id === id);
		if (!v) return;
		logKey += 1;
		if (certAccepted.includes(id)) {
			certLog = [
				{ key: logKey, text: `accept ${id} → already counted, certificate unchanged`, dup: true },
				...certLog
			].slice(0, 5);
			return;
		}
		certAccepted = [...certAccepted, id];
		certWeight = certWeight + v.w;
		certLog = [
			{
				key: logKey,
				text: `accept ${id} → weight ${certWeight - v.w} + ${v.w} = ${certWeight}`,
				dup: false
			},
			...certLog
		].slice(0, 5);
	}

	function resetCert() {
		certAccepted = [];
		certWeight = 0;
		certLog = [];
	}

	const certInvariant = $derived(certWeight === weightOf(certAccepted));

	/* ───────────────────────── static data ───────────────────────── */

	const krPlan = [
		{
			kr: "KR1",
			name: "Blocklace core",
			text: "Validators, blocks, ids, predecessor links, closure; observe = transitive closure.",
			done: "Closed & Observes defined; well-founded partial order proved."
		},
		{
			kr: "KR2",
			name: "Equivocation & exclusion",
			text: "Same-creator incomparable blocks; honest chains linear; conflicting branches excluded.",
			done: "Exclusion property proved, zero sorry."
		},
		{
			kr: "KR3",
			name: "Weighted quorum",
			text: "Weights & thresholds; quorum-intersection lemmas; connect to approval/ratification.",
			done: "n-twinedness lemmas proved, zero sorry."
		},
		{
			kr: "KR4",
			name: "Finalized-leader safety",
			text: "Waves, leaders, approval, (super-)ratification; no two conflicting finals; τ append-only.",
			done: "no_conflicting_finals & τ prefix compile, assumptions documented."
		},
		{
			kr: "KR5",
			name: "Proofs → executable checks",
			text: "Map Lean predicates to Rust tests; proof-to-test checklist; stay aligned with the Rust files.",
			done: "Theorem → file:line + test; replay checker; conformance CI."
		}
	];

	const deliverables = [
		{ d: "Lean project skeleton", where: "Issue 00 · #203", mine: true },
		{ d: "Core blocklace definitions", where: "KR1 · #216", mine: false },
		{ d: "Equivocation & quorum lemmas", where: "KR2 #222/#229 · KR3 #217", mine: true },
		{ d: "Finality safety theorem draft", where: "KR4 · #229 — proved, not a draft", mine: true },
		{
			d: "Proof-to-implementation mapping doc",
			where: "docs/lean/05b · 117 rows · #238",
			mine: false
		},
		{ d: "D6 replay checker · D7 conformance CI", where: "KR5 · #238", mine: false },
		{ d: "D8 Rust module boundaries (Step 5)", where: "Issue 06 · #249", mine: true }
	];

	const statusRows = [
		{
			item: "Issue 00",
			name: "Bootstrap",
			who: "Nama21yo (me)",
			pr: "#203 · #217",
			status: "Done",
			mine: true
		},
		{
			item: "KR1",
			name: "Blocklace core",
			who: "ermijeremy",
			pr: "#216",
			status: "Done",
			mine: false
		},
		{
			item: "KR2",
			name: "Equivocation & exclusion",
			who: "Simon · me (alignment) · ermijeremy (whole output)",
			pr: "#222 · #229 · #308",
			status: "Done",
			mine: false
		},
		{
			item: "KR3",
			name: "Weighted quorum",
			who: "Nama21yo (me)",
			pr: "#204 → #217",
			status: "Done",
			mine: true
		},
		{
			item: "KR4",
			name: "Finalized-leader safety",
			who: "me · τ prefix: nursu79, ermijeremy",
			pr: "#229 · #247 · #269",
			status: "Done",
			mine: true
		},
		{
			item: "KR5",
			name: "Proofs → executable checks",
			who: "ermijeremy",
			pr: "#238",
			status: "Core done · doc gaps",
			mine: false
		},
		{
			item: "Issue 06",
			name: "Rust module boundaries",
			who: "Nama21yo (me)",
			pr: "#249",
			status: "Done · 2 gaps deferred",
			mine: true
		},
		{
			item: "Extra",
			name: "PoR slashing (not in plan)",
			who: "ermijeremy",
			pr: "#293 – #302",
			status: "Done",
			mine: false
		}
	];

	const stats = [
		{ value: "24", label: "Lean library modules", sub: "+ root + 3 executables = 28 files" },
		{ value: "8,515", label: "lines of Lean", sub: "at dev @ 146dbdc0" },
		{ value: "323", label: "theorem / lemma declarations", sub: "line-start grep count" },
		{ value: "0", label: "sorry", sub: "CI fails the build on any", proof: true },
		{ value: "0", label: "axiom declarations", sub: "τ prefix axiom removed in #244", proof: true },
		{
			value: "8,731",
			label: "jobs · lake build OK",
			sub: "“Build completed successfully”",
			proof: true
		},
		{
			value: "3",
			label: "standard axioms only",
			sub: "propext · Classical.choice · Quot.sound",
			proof: true
		},
		{ value: "117", label: "proof-to-test mapping rows", sub: "docs/lean/05b" }
	];

	const timeline = [
		{
			month: "Aug 2026",
			events: [
				{
					date: "08-13",
					text: "Design layout doc into dev",
					pr: "#191",
					who: "Simon",
					mine: false
				},
				{
					date: "08-14",
					text: "Module scaffold for all KRs",
					pr: "05b2218c",
					who: "me",
					mine: true
				},
				{ date: "08-17", text: "Lean 4 project setup", pr: "#203", who: "me", mine: true },
				{
					date: "08-21",
					text: "KR3 weighted quorum onto lean-q1",
					pr: "#217",
					who: "me",
					mine: true
				},
				{
					date: "08-26",
					text: "KR1 blocklace & closure",
					pr: "#216",
					who: "ermijeremy",
					mine: false
				},
				{ date: "08-30", text: "KR2 equivocation proof", pr: "#222", who: "Simon", mine: false }
			]
		},
		{
			month: "Sep 2026",
			events: [
				{ date: "09-01", text: "KR4 finalized-leader safety", pr: "#229", who: "me", mine: true },
				{
					date: "09-16",
					text: "KR5 trace-replay conformance",
					pr: "#238",
					who: "ermijeremy",
					mine: false
				},
				{ date: "09-27", text: "τ ordering formalized", pr: "#247", who: "nursu79", mine: false },
				{
					date: "09-27",
					text: "Issue 06 Rust module boundaries",
					pr: "#249",
					who: "me",
					mine: true
				},
				{ date: "09-27", text: "lean-q1 integrated into dev", pr: "#252", who: "me", mine: true }
			]
		},
		{
			month: "Oct 2026",
			events: [
				{
					date: "10-14",
					text: "τ prefix growth, no axiom",
					pr: "#269",
					who: "ermijeremy",
					mine: false
				},
				{
					date: "10-24",
					text: "Slashing evidence & authorization",
					pr: "#293",
					who: "ermijeremy",
					mine: false
				},
				{
					date: "10-26",
					text: "Tiered slashing arithmetic",
					pr: "#295",
					who: "ermijeremy",
					mine: false
				},
				{
					date: "10-28",
					text: "Slashing transition & ejection",
					pr: "#297",
					who: "ermijeremy",
					mine: false
				},
				{
					date: "10-30",
					text: "Executable slashing reference",
					pr: "#299",
					who: "ermijeremy",
					mine: false
				}
			]
		},
		{
			month: "Nov 2026",
			events: [
				{
					date: "11-05",
					text: "Slashing Rust→Lean conformance in CI",
					pr: "#302",
					who: "ermijeremy",
					mine: false
				},
				{
					date: "11-12",
					text: "Equivocation safety of full τ output",
					pr: "#308",
					who: "ermijeremy",
					mine: false
				}
			]
		}
	];

	const contribution = [
		{ file: "Weights.lean", kr: "KR3", total: 212, mine: 212 },
		{ file: "WCert.lean", kr: "KR3", total: 48, mine: 48 },
		{ file: "Approval.lean", kr: "KR4", total: 194, mine: 194 },
		{ file: "Finality.lean", kr: "KR4", total: 225, mine: 225 },
		{ file: "Ordering.lean", kr: "KR4", total: 305, mine: 230 },
		{ file: "Equivocation.lean", kr: "KR2", total: 617, mine: 364 }
	];
	const maxLines = 617;

	const scaffoldModules = [
		"Prelude",
		"Weights",
		"WCert",
		"Block",
		"Blocklace",
		"Observe",
		"Equivocation",
		"Approval",
		"Finality",
		"Ordering",
		"Trace",
		"Replay"
	];

	const kr3Map = [
		{ lean: "wt · OpenTheta", rust: "is_weighted_supermajority", where: "cordiality.rs:620" },
		{
			lean: "strict_two_thirds_iff_openTheta",
			rust: "strict_two_thirds",
			where: "cordiality.rs:655"
		},
		{ lean: "honest_triple_intersection", rust: "weighted_ratifies", where: "cordiality.rs:324" },
		{ lean: "n_twinedness_theta", rust: "weighted_super_ratifies", where: "cordiality.rs:459" },
		{
			lean: "WCert.accept_invariant",
			rust: "ThresholdCertificate",
			where: "certificate.rs (Issue 06)"
		}
	];

	const ladder = [
		{
			step: "Wave & leader",
			plain:
				"Time is cut into waves of a fixed number of rounds. Each wave may have one selected leader.",
			lean: "waveOfRound · leaderRoundOfWave"
		},
		{
			step: "Approval",
			plain: "A block approves the leader if it sees it and has not seen a conflicting fork of it.",
			lean: "Approves"
		},
		{
			step: "Ratification",
			plain: "A block ratifies the leader if it sees approvals from more than 2/3 of the stake.",
			lean: "Ratifies"
		},
		{
			step: "Super-ratification",
			plain: "More than 2/3 of the stake has blocks that ratify the leader.",
			lean: "SuperRatifies"
		},
		{
			step: "Final leader",
			plain: "A leader block of the wave that is super-ratified by witnesses inside the wave.",
			lean: "FinalLeader"
		}
	];

	const proofSteps = [
		{
			title: "Suppose b₁ ≠ b₂",
			text: "Both are leader blocks of the same wave: same creator, same depth. same_depth_incomparable makes them an Equivocation.",
			tag: "KR2"
		},
		{
			title: "Intersect the ratifiers",
			text: "R₁ ∩ R₂ ∩ H is non-empty: there is an honest ratifier with blocks r₁, r₂ and approver sets S₁, S₂.",
			tag: "KR3"
		},
		{
			title: "Intersect the approvers",
			text: "S₁ ∩ S₂ ∩ H is non-empty: an honest approver a* has a block a₁ approving b₁ and a₂ approving b₂.",
			tag: "KR3"
		},
		{
			title: "Honest chains are linear",
			text: "a* never forks, so a₁ and a₂ are comparable. The later one observes both b₁ and b₂ — it acknowledges the equivocation.",
			tag: "KR2"
		},
		{
			title: "Contradiction",
			text: "approves_exclusion: a block that acknowledges an equivocation approves neither branch. So b₁ = b₂.",
			tag: "∎"
		}
	];

	const assumptions = [
		{
			title: "Honest stake > 2/3",
			text: "An honest set inside validators holds a strict 2/3 bond majority. Standard BFT premise (faulty stake < 1/3). A hypothesis, not derived.",
			code: "hH_maj : StrictTwoThirdsMaj bonds validators honestNodes"
		},
		{
			title: "Honest means no forks at all",
			text: "Each honest validator is HonestIn B — stronger than “not flagged at one depth”.",
			code: "hHonest : ∀ v ∈ honestNodes, HonestIn B v"
		},
		{
			title: "One global view",
			text: "The theorem is about a single blocklace B. It does not model two nodes with different partial views.",
			code: "(B : Blocklace) (hV : ValidBlocklace B)"
		},
		{
			title: "ℕ arithmetic, wavelength > 0",
			text: "Lean uses unbounded ℕ; Rust uses checked u128 that fails closed and returns Option for wave math.",
			code: "(_hwl : 0 < wavelength)"
		}
	];

	const r06Commits = [
		{ c: "b831765d", t: "Extract weight_table_hash_sorted (shared FNV-1a-64 fold)" },
		{ c: "33107440", t: "New WeightSnapshot + WeightSnapshotId" },
		{ c: "5887ae44", t: "Thread &WeightSnapshot through approval & ratification" },
		{ c: "f7fac892", t: "Finality captures one snapshot per scan" },
		{ c: "30e937d5", t: "Ordering cache keyed by WeightSnapshotId" },
		{ c: "d2d94dae", t: "New ThresholdCertificate (mirrors trace event)" },
		{ c: "ff79053a", t: "*_certificate APIs; witnesses sorted in every build" },
		{ c: "799b5d56", t: "verify_quorum_against + forged-cert & collision tests" }
	];

	const r06Gaps = [
		{ gap: "Evidence object exposed", status: "Done", done: true },
		{ gap: "Immutable snapshot at decision points", status: "Done", done: true },
		{
			gap: "tau() exposes a prefix proof or hash",
			status: "Deferred · coordinate with #244",
			done: false
		},
		{ gap: "Prefix-extension enforced at every emission point", status: "Deferred", done: false }
	];

	const pipeline = [
		{
			icon: "simple-icons:rust",
			title: "Rust execution",
			sub: "Cargo feature trace · 24 emit sites"
		},
		{ icon: "iconoir:page", title: "NDJSON trace", sub: "15 typed event kinds, strict schema" },
		{
			icon: "iconoir:filter",
			title: "Lean parser",
			sub: "unknown / missing / extra fields = error"
		},
		{
			icon: "iconoir:refresh-double",
			title: "CMRef replay",
			sub: "rebuild ValidBlocklace, re-decide every event"
		},
		{
			icon: "iconoir:check-circle",
			title: "CONFORMANT ✓",
			sub: "or the first mismatch, by event number"
		}
	];

	const ciSteps = [
		"cargo test ± --features trace",
		"regenerate traces · git diff --exit-code",
		"lake build replay_runner conformance_tests",
		"replay_runner (3 positive)",
		"conformance_tests (negatives)",
		"slashing_conformance.sh",
		"quorum_threshold_mutation_test.sh",
		"fail on sorry"
	];

	const mutations = [
		"invalid-finality",
		"insufficient-quorum",
		"invalid-certificate",
		"duplicate-approver",
		"duplicate-evidence",
		"false-equivocation",
		"missing-predecessor",
		"incorrect-tau",
		"incorrect-output-prefix",
		"wrong-weight-table",
		"low-stake-false-finality"
	];

	const mappingSample = [
		{
			lean: "Blocklace::insertRequiresPredecessors",
			rust: "blocklace::insert",
			test: "inserting_block_with_unknown_predecessor_fails"
		},
		{
			lean: "Equivocation::equivocation_exclusion",
			rust: "approval::approves_with_memo",
			test: "rejects_target_with_observed_equivocating_sibling"
		},
		{
			lean: "WCert::WCert.accept_invariant",
			rust: "cordiality::weighted_ratifies_with_memo",
			test: "weighted_ratifies_counts_each_approving_creator_once"
		},
		{
			lean: "Finality::no_conflicting_finals",
			rust: "cordiality::weighted_super_ratifies",
			test: "weighted_super_ratifies_same_creator_conflicts_cannot_both_pass"
		}
	];

	const slashing = [
		{
			pr: "#293",
			date: "10-24",
			mod: "Slashing",
			what: "Four separate evidence stages: claim → valid → authenticated → authorized."
		},
		{
			pr: "#295",
			date: "10-26",
			mod: "SlashingArithmetic",
			what: "Tier selection and rounding; checked u128/u64 model refines the math."
		},
		{
			pr: "#297",
			date: "10-28",
			mod: "SlashingTransition",
			what: "Ejection is permanent, non-offenders untouched, failures atomic, order-independent."
		},
		{
			pr: "#299",
			date: "10-30",
			mod: "SlashingRef",
			what: "Executable reference with proved equivalence to the spec."
		},
		{
			pr: "#302",
			date: "11-05",
			mod: "SlashingReplay",
			what: "34 production PoR fixtures from Rust replayed in Lean, in CI."
		}
	];

	const proofCaveats = [
		{
			t: "Conditional safety",
			d: "no_conflicting_finals holds under honest stake > 2/3 and HonestIn. Those are hypotheses."
		},
		{
			t: "Conformance, not refinement",
			d: "Lean does not prove the Rust source. It proves the model and replays exercised Rust behaviour."
		},
		{
			t: "One global view",
			d: "No model of two nodes with different partial views; τ results do not cover Rust's cached, checkpoint or epoch-boundary paths."
		},
		{
			t: "ℕ vs u128",
			d: "Lean weights are unbounded. Rust overflow is outside the model, but fails closed."
		},
		{
			t: "Open protocol decision",
			d: "Rust's verifier accepts equivocating blocks at different depths; Lean requires the same depth. Restrict Rust or broaden Lean?"
		},
		{
			t: "Small loose ends",
			d: "ValidBonds is defined but unused; HonestIn is stronger than Rust's detector (converse not claimed)."
		}
	];

	const engCaveats = [
		{
			t: "Issue 06 deferred gaps",
			d: "τ does not expose a prefix proof/hash; the prefix guard is on one adapter path only and a sibling method bypasses it."
		},
		{
			t: "Fingerprint ≠ commitment",
			d: "WeightSnapshotId is a 64-bit FNV hash. Certificates must be checked with verify_quorum_against; ::new does not dedup."
		},
		{
			t: "Snapshot is groundwork",
			d: "Runtime weights do not change yet (set_bonds has no callers); dissemination and the adapter still take &HashMap."
		},
		{
			t: "KR5 gaps",
			d: "05b has no rows for OrderingProofs, OrderingEquivocation, CMRef; line anchors are hand-maintained."
		},
		{
			t: "Replay scale",
			d: "48-event replay: 12.56 s, ~1.1 GiB. A 15-round trace does not finish in 30 s. Only 3 scenarios."
		},
		{
			t: "Stale docs",
			d: "05a/05b/05c/06 still describe the τ axiom; 02 still calls hashInj an axiom. Refresh before quoting externally."
		}
	];

	const nextSteps = [
		{
			h: "Close this quarter's gaps",
			items: [
				"Refresh stale docs (τ axiom, hashInj)",
				"Map OrderingProofs / OrderingEquivocation / CMRef in 05b; build the mapping-link checker",
				"Issue 06 gaps 3–4: prefix proof from τ, guard every emission point (ValidAppend shape)",
				"Decide the equivocation-depth question"
			]
		},
		{
			h: "Phases 2 – 4",
			items: [
				"Phase 2: fold Rust findings back into the spec",
				"Phase 3: formalize dissemination, scheduler, CMIR",
				"Phase 4: trace checking → conformance → verified kernels in Rust",
				"Faster replay and more trace scenarios"
			]
		},
		{
			h: "Deferred & research",
			items: [
				"Option 2 (Rholang / MeTTa-IL generation) stays deferred — only after Option 1 KR1–KR5",
				"KR6–KR9: fine semantics + CMIR, scheduler, codegen, simulation",
				"Research paper: this quarter covers Steps 1–2 (quorum lemmas, Agreement)"
			]
		}
	];
</script>

<svelte:head>
	<title>Lean Formal Verification — Quarter Two Report | {profile.name}</title>
	<meta
		name="description"
		content="Quarter Two report on the Lean 4 formal verification of Cordial Miners consensus: weighted quorums, finalized-leader safety, and the Rust refactor that followed."
	/>
</svelte:head>

{#snippet ownerChip(owner: Owner, credit: string)}
	<div class={`owner-chip owner-${owner}`}>
		<span class="owner-dot"></span>
		<strong>
			{owner === "mine" ? "My work" : owner === "shared" ? "Co-authored" : "Team context"}
		</strong>
		<small>{credit}</small>
	</div>
{/snippet}

{#snippet codeCard(block: CodeBlock, fallback: Lang)}
	{@const lang = block.lang ?? fallback}
	<figure class={`code-card code-${lang}`}>
		<figcaption>
			<span class="code-lang">
				{#if lang === "lean"}
					<Icon icon="iconoir:check-circle" width="14" /> Lean · kernel-checked
				{:else if lang === "rust"}
					<Icon icon="simple-icons:rust" width="13" /> Rust
				{:else}
					<Icon icon="iconoir:settings" width="13" /> Config · data
				{/if}
			</span>
			<strong>{block.label}</strong>
			<small>{block.file}</small>
		</figcaption>
		<pre><code>{block.code}</code></pre>
		<p class="code-gloss">{block.gloss}</p>
	</figure>
{/snippet}

{#snippet heading(kicker: string, title: string, em: string)}
	<p class="deck-kicker"><span></span> {kicker}</p>
	<h2 class="slide-title">{title} <em>{em}</em></h2>
{/snippet}

<section class="presentation-shell mx-auto max-w-[96rem] px-3 py-8 md:px-6 md:py-12">
	<div class="mb-4 flex flex-wrap items-center justify-between gap-3 px-2">
		<a
			href={`${base}/presentations`}
			class="inline-flex items-center gap-2 text-xs font-black tracking-[0.16em] text-muted-foreground uppercase transition hover:text-foreground"
		>
			<Icon icon="iconoir:arrow-left" width="16" />
			All presentations
		</a>
		<div class="flex items-center gap-2">
			<span class="hidden text-xs font-bold text-muted-foreground sm:inline">
				Use ← → or space
			</span>
			<button
				type="button"
				class="deck-icon-button"
				onclick={toggleFullscreen}
				aria-label="Toggle fullscreen"
			>
				<Icon icon="iconoir:expand" width="17" />
			</button>
		</div>
	</div>

	<div class="deck" bind:this={deckElement}>
		<div class="deck-progress" aria-hidden="true">
			<span style={`width:${((activeSlide + 1) / slideCount) * 100}%`}></span>
		</div>

		<div class="deck-track" style={`transform:translateX(-${activeSlide * 100}%)`}>
			{#each slides as slide, i (slide.id)}
				<section
					class={`slide slide-${slide.id}`}
					aria-hidden={activeSlide !== i}
					inert={activeSlide !== i}
					aria-label={`Slide ${i + 1}: ${slide.short}`}
				>
					{#if slide.theorem}
						{@const t = slide.theorem}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(t.kicker, t.title, t.em)}
								</div>
								{@render ownerChip(t.owner, t.credit)}
							</header>
							<div class="thm-layout">
								<ol class="thm-points">
									{#each t.points as point, index (index)}
										<li>
											<span>{String(index + 1).padStart(2, "0")}</span>
											<p>{point}</p>
										</li>
									{/each}
									{#if t.note}
										<li class="thm-note">
											<Icon icon="iconoir:light-bulb" width="18" />
											<p>{t.note}</p>
										</li>
									{/if}
								</ol>
								<div class="thm-code">
									{#if t.rust && t.rustFirst}
										{@render codeCard(t.rust, "rust")}
									{/if}
									{#if t.lean}
										{@render codeCard(t.lean, "lean")}
									{/if}
									{#if t.rust && !t.rustFirst}
										{@render codeCard(t.rust, "rust")}
									{/if}
								</div>
							</div>
						</div>
					{:else if slide.id === "cover"}
						<div class="cover-grid" aria-hidden="true"></div>
						<div class="cover-turnstile" aria-hidden="true">⊢</div>
						<div class="cover-copy">
							<div class="deck-kicker">
								<span></span>
								Cordial Miners · Quarter Two · Engineering Report
							</div>
							<h1>
								Lean Formal Verification
								<strong>Quarter Two Report</strong>
							</h1>
							<p>
								Machine-checked safety for the Cordial Miners consensus core — and how each proof
								maps back to the Rust implementation.
							</p>
						</div>
						<div class="cover-footer">
							<div>
								<span>Presented by</span>
								<strong>{profile.name}</strong>
								<small>{profile.role} · {profile.location}</small>
							</div>
							<div class="cover-mark" aria-hidden="true">
								<span class="kernel-badge"
									><Icon icon="iconoir:check" width="16" /> kernel-checked</span
								>
								<small>0 sorry · 0 axiom</small>
							</div>
						</div>
					{:else if slide.id === "agenda"}
						<div class="slide-inner">
							{@render heading("Agenda", "What this report", "covers.")}
							<p class="slide-lead">
								Intuition first, then the theorem, then the Rust it protects. Green chips mark my
								own work; team work is credited where it appears.
							</p>
							<div class="agenda-grid">
								{#each agendaParts as part, index (part.part)}
									<button
										type="button"
										class="agenda-card"
										class:agenda-mine={["Issue 00", "KR3", "KR2", "KR4", "Issue 06"].includes(
											part.part
										)}
										onclick={() => goToSlide(part.start)}
									>
										<span class="agenda-num">{String(index + 1).padStart(2, "0")}</span>
										<strong>{part.part}</strong>
										<small>{part.items.join(" · ")}</small>
										<em>slide {part.start + 1}</em>
									</button>
								{/each}
							</div>
						</div>
					{:else if slide.id === "why"}
						<div class="slide-inner">
							{@render heading(
								"Why formal verification",
								"Tests check examples.",
								"Proofs check all of them."
							)}
							<div class="why-grid">
								<article class="why-card">
									<Icon icon="iconoir:test-tube" width="28" />
									<h3>A test</h3>
									<p>Runs one concrete scenario and checks the answer.</p>
									<div class="why-sample">
										<span>normal · 48 events</span>
										<span>equivocation · 43 events</span>
										<span>low_stake · 29 events</span>
									</div>
									<small>Our canonical trace fixtures: three scenarios.</small>
								</article>
								<article class="why-card why-proof">
									<Icon icon="iconoir:check-circle" width="28" />
									<h3>A proof</h3>
									<p>States a property for every input and has the kernel check each step.</p>
									<div class="why-forall">∀ B : Blocklace, …</div>
									<small>Every valid blocklace, every weight assignment.</small>
								</article>
								<article class="why-card why-risk">
									<Icon icon="iconoir:git-fork" width="28" />
									<h3>The failure we rule out</h3>
									<p>
										Two nodes finalize <b>different</b> leaders for the same wave. Their histories diverge
										and can never be reconciled.
									</p>
									<div class="fork-mini" aria-hidden="true">
										<span class="fork-a">leader b₁ ✓ final</span>
										<span class="fork-b">leader b₂ ✓ final</span>
									</div>
									<small>KR4 proves this cannot happen under stated assumptions.</small>
								</article>
							</div>
						</div>
					{:else if slide.id === "lean60"}
						<div class="slide-inner">
							{@render heading("Lean in 60 seconds", "A small kernel checks", "every single step.")}
							<div class="lean60-grid">
								<ol class="lean60-steps">
									<li>
										<span>1</span>
										<div>
											<strong>Write definitions</strong>
											<p>Blocks, weights, quorums — as precise mathematical objects.</p>
										</div>
									</li>
									<li>
										<span>2</span>
										<div>
											<strong>State a theorem</strong>
											<p>A claim with every assumption written as an argument.</p>
										</div>
									</li>
									<li>
										<span>3</span>
										<div>
											<strong>Prove it</strong>
											<p>If it compiles, the kernel accepted every step. No “looks right”.</p>
										</div>
									</li>
								</ol>
								<div class="lean60-holes">
									<div class="hole-card">
										<code>sorry</code>
										<p>
											“Trust me” placeholder. Compiles with only a warning — so CI must grep for it.
										</p>
									</div>
									<div class="hole-card">
										<code>axiom</code>
										<p>
											An assumption accepted without proof. Each one is a stated trust boundary.
										</p>
									</div>
									{@render codeCard(
										{
											label: "the audit command",
											file: "run on the headline theorems",
											code: `#print axioms no_conflicting_finals
-- depends on axioms:
-- [propext, Classical.choice, Quot.sound]`,
											gloss:
												"Only Lean's three standard logical axioms — no project-specific trust."
										},
										"lean"
									)}
								</div>
							</div>
						</div>
					{:else if slide.id === "plan"}
						<div class="slide-inner">
							{@render heading(
								"The quarter plan · Objective.md",
								"Build a proof-oriented model",
								"of Cordial Miners."
							)}
							<p class="slide-lead">
								“…that can justify the safety-critical parts of the implementation.” Five KRs, five
								deliverables, plus D6–D8 from the Option 1 plan.
							</p>
							<div class="plan-grid">
								<div class="kr-list">
									{#each krPlan as kr (kr.kr)}
										<article class="kr-row">
											<span class="kr-tag">{kr.kr}</span>
											<div>
												<strong>{kr.name}</strong>
												<p>{kr.text}</p>
												<small><Icon icon="iconoir:flag" width="12" /> Done = {kr.done}</small>
											</div>
										</article>
									{/each}
								</div>
								<div class="deliv-list">
									<h3>Deliverable → where it landed</h3>
									{#each deliverables as item (item.d)}
										<div class="deliv-row" class:deliv-mine={item.mine}>
											<Icon icon="iconoir:check" width="15" />
											<span>{item.d}</span>
											<small>{item.where}</small>
										</div>
									{/each}
								</div>
							</div>
						</div>
					{:else if slide.id === "deps"}
						<div class="slide-inner">
							{@render heading(
								"Issue dependency graph",
								"Parallel where possible,",
								"strict where it matters."
							)}
							<div class="deps-wrap">
								<svg class="deps-svg" viewBox="0 0 900 360" role="img" aria-labelledby="deps-title">
									<title id="deps-title">Issue dependency graph for issues 00 to 06</title>
									<defs>
										<marker
											id="arrow-hard"
											viewBox="0 0 10 10"
											refX="9"
											refY="5"
											markerWidth="7"
											markerHeight="7"
											orient="auto-start-reverse"
										>
											<path d="M0 0 L10 5 L0 10 z" fill="#8ff0c4" />
										</marker>
										<marker
											id="arrow-soft"
											viewBox="0 0 10 10"
											refX="9"
											refY="5"
											markerWidth="7"
											markerHeight="7"
											orient="auto-start-reverse"
										>
											<path d="M0 0 L10 5 L0 10 z" fill="#f6c96b" />
										</marker>
									</defs>
									<g class="dep-edges">
										<path class="hard" d="M150 160 L188 92" marker-end="url(#arrow-hard)" />
										<path class="hard" d="M150 172 L188 172" marker-end="url(#arrow-hard)" />
										<path class="soft" d="M318 172 L368 172" marker-end="url(#arrow-soft)" />
										<path class="hard" d="M318 72 L548 112" marker-end="url(#arrow-hard)" />
										<path class="hard" d="M318 166 L548 126" marker-end="url(#arrow-hard)" />
										<path class="hard" d="M498 160 L548 136" marker-end="url(#arrow-hard)" />
										<path class="hard" d="M678 120 L718 120" marker-end="url(#arrow-hard)" />
										<path class="soft" d="M318 300 L548 300" marker-end="url(#arrow-soft)" />
										<path class="soft" d="M790 152 L672 268" marker-end="url(#arrow-soft)" />
										<path class="soft" d="M614 148 L614 270" marker-end="url(#arrow-soft)" />
										<path class="same" d="M318 290 C 520 250, 700 220, 770 150" />
									</g>
									<g class="dep-nodes">
										<g class="dep-node mine"
											><rect x="20" y="138" width="130" height="64" rx="16" /><text x="85" y="166"
												>00</text
											><text class="sub" x="85" y="186">Bootstrap</text></g
										>
										<g class="dep-node mine"
											><rect x="190" y="40" width="128" height="64" rx="16" /><text x="254" y="68"
												>01 · KR3</text
											><text class="sub" x="254" y="88">Weighted quorum</text></g
										>
										<g class="dep-node"
											><rect x="190" y="140" width="128" height="64" rx="16" /><text x="254" y="168"
												>02 · KR1</text
											><text class="sub" x="254" y="188">Blocklace core</text></g
										>
										<g class="dep-node"
											><rect x="370" y="140" width="128" height="64" rx="16" /><text x="434" y="168"
												>03 · KR2</text
											><text class="sub" x="434" y="188">Equivocation</text></g
										>
										<g class="dep-node mine"
											><rect x="550" y="88" width="128" height="64" rx="16" /><text x="614" y="116"
												>04 · KR4</text
											><text class="sub" x="614" y="136">Final-leader safety</text></g
										>
										<g class="dep-node"
											><rect x="720" y="88" width="160" height="64" rx="16" /><text x="800" y="116"
												>05 · KR5 Lean</text
											><text class="sub" x="800" y="136">replay · CI</text></g
										>
										<g class="dep-node"
											><rect x="190" y="268" width="128" height="64" rx="16" /><text x="254" y="296"
												>05 · Rust</text
											><text class="sub" x="254" y="316">trace · day one</text></g
										>
										<g class="dep-node mine"
											><rect x="550" y="270" width="128" height="64" rx="16" /><text x="614" y="298"
												>06</text
											><text class="sub" x="614" y="318">Rust refactor</text></g
										>
									</g>
								</svg>
								<ul class="deps-list">
									<li class="mine"><b>00</b> Bootstrap — everything else builds on it</li>
									<li class="mine"><b>01 · KR3</b> independent of 02, 03, 04</li>
									<li><b>02 · KR1</b> independent of 01, 03, 04</li>
									<li><b>03 · KR2</b> soft dependency on 02's type signatures</li>
									<li class="mine"><b>04 · KR4</b> hard dependency on 01, 02 and 03</li>
									<li><b>05 · Rust trace track</b> depends on nothing — starts day one</li>
									<li><b>05 · Lean track</b> needs the Prop definitions from 02–04</li>
									<li class="mine"><b>06</b> soft dependency on interface shapes from 02–05</li>
								</ul>
								<p class="deps-note">
									Simplified: the 05 Lean track also needs the Prop definitions from 02 and 03, and
									06 soft-depends on interface shapes from 02–05.
								</p>
								<div class="deps-legend">
									<span><i class="lg-hard"></i> hard dependency</span>
									<span><i class="lg-soft"></i> soft dependency</span>
									<span><i class="lg-same"></i> same issue (05)</span>
									<span><i class="lg-mine"></i> my issues</span>
								</div>
							</div>
						</div>
					{:else if slide.id === "status"}
						<div class="slide-inner">
							{@render heading("Scoreboard", "Every KR is done —", "with honest footnotes.")}
							<div class="status-board">
								{#each statusRows as row (row.item)}
									<article class="status-row" class:status-mine={row.mine}>
										<span class="status-item">{row.item}</span>
										<div class="status-main">
											<strong>{row.name}</strong>
											<small>{row.who}</small>
										</div>
										<span class="status-pr">{row.pr}</span>
										<span class="status-pill" class:status-partial={row.status !== "Done"}>
											<Icon icon="iconoir:check" width="13" />
											{row.status}
										</span>
									</article>
								{/each}
							</div>
						</div>
					{:else if slide.id === "stats"}
						<div class="slide-inner">
							{@render heading(
								"Headline numbers · dev @ 146dbdc0",
								"The whole project,",
								"measured."
							)}
							<div class="stats-grid">
								{#each stats as stat (stat.label)}
									<article class="stat-tile" class:stat-proof={stat.proof}>
										<strong>{stat.value}</strong>
										<span>{stat.label}</span>
										<small>{stat.sub}</small>
									</article>
								{/each}
							</div>
							<p class="slide-foot">
								Toolchain pinned: Lean v4.33.0 · Mathlib v4.33.0. 14 docs in docs/lean (3,076
								lines).
							</p>
						</div>
					{:else if slide.id === "timeline"}
						<div class="slide-inner">
							{@render heading("Timeline · merge dates", "August to November", "2026.")}
							<div class="timeline-grid">
								{#each timeline as month (month.month)}
									<div class="tl-month">
										<h3>{month.month}</h3>
										<ol>
											{#each month.events as ev (ev.pr + ev.date)}
												<li class:tl-mine={ev.mine}>
													<span class="tl-date">{ev.date}</span>
													<div>
														<strong>{ev.text}</strong>
														<small>{ev.pr} · {ev.who}</small>
													</div>
												</li>
											{/each}
										</ol>
									</div>
								{/each}
							</div>
						</div>
					{:else if slide.id === "mymap"}
						<div class="slide-inner">
							{@render heading("My contribution map", "Where my lines", "live today.")}
							<p class="slide-lead">
								Surviving lines by git blame at HEAD. About 1,305 of 8,515 Lean lines (≈15%) — the
								weighted-quorum and finality core.
							</p>
							<div class="contrib-layout">
								<div class="contrib-bars">
									{#each contribution as row (row.file)}
										<div class="contrib-row">
											<span class="contrib-file">{row.file} <small>{row.kr}</small></span>
											<div class="contrib-track" style={`width:${(row.total / maxLines) * 100}%`}>
												<div
													class="contrib-fill"
													style={`width:${(row.mine / row.total) * 100}%`}
												></div>
											</div>
											<strong>{row.mine}/{row.total}</strong>
										</div>
									{/each}
									<div class="contrib-legend">
										<span><i class="cl-mine"></i> my lines</span>
										<span><i class="cl-other"></i> teammates' lines (Simon, ermijeremy)</span>
									</div>
								</div>
								<div class="contrib-rust">
									<h3><Icon icon="simple-icons:rust" width="15" /> Rust (Issue 06)</h3>
									<div class="rust-stat">
										<strong>336</strong><span>certificate.rs · 10 tests</span>
									</div>
									<div class="rust-stat">
										<strong>275</strong><span>weight_snapshot.rs · 10 tests</span>
									</div>
									<div class="rust-stat">
										<strong>+1137 / −284</strong><span>Issue 06 diff in crates/</span>
									</div>
									<h3><Icon icon="iconoir:git-merge" width="15" /> PRs</h3>
									<p>#203 · #204 · #217 · #229 · #249 · #252</p>
								</div>
							</div>
						</div>
					{:else if slide.id === "boot-pin"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Issue 00 · Bootstrap",
										"One pinned toolchain,",
										"one module per KR."
									)}
								</div>
								{@render ownerChip("mine", "PR #203 · 2026-08-14 → 08-17")}
							</header>
							<div class="boot-layout">
								<div>
									<ul class="plain-list">
										<li>
											Pinned Lean and Mathlib to <b>v4.33.0</b>, so every laptop and CI builds the
											identical thing.
										</li>
										<li>
											Scaffolded an empty module for each KR, so teammates could work in parallel
											without merge collisions.
										</li>
										<li>
											Wrote the contributor docs: lean/README.md and
											docs/lean/00-project-bootstrap.md.
										</li>
									</ul>
									{@render codeCard(
										{
											label: "lean-toolchain · lakefile.toml",
											file: "lean/ · commit 12f8f352",
											code: `# lean-toolchain
leanprover/lean4:v4.33.0

# lakefile.toml
[[require]]
name = "mathlib"
git = "https://github.com/leanprover-community/mathlib4"
rev = "v4.33.0"`,
											gloss:
												"Toolchain and library version are fixed; lake-manifest.json locks the rest."
										},
										"config"
									)}
								</div>
								<div class="scaffold">
									<h3>Scaffold · commit 05b2218c</h3>
									<div class="scaffold-root">LeanVerification.lean</div>
									<div class="scaffold-grid">
										{#each scaffoldModules as mod (mod)}
											<span>{mod}</span>
										{/each}
									</div>
									<p>
										12 placeholder modules, all imported from the root. Today the root imports 24.
									</p>
								</div>
							</div>
						</div>
					{:else if slide.id === "boot-ci"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading("Issue 00 · CI gate", "Unfinished proofs", "cannot merge.")}
								</div>
								{@render ownerChip("mine", "commits 047465b0 · 46bc9493")}
							</header>
							<div class="thm-layout">
								<ol class="thm-points">
									<li>
										<span>01</span>
										<p>
											lake build treats sorry as a <b>warning</b>, not an error. A build can be
											green while a proof is missing.
										</p>
									</li>
									<li>
										<span>02</span>
										<p>
											So the recipe tees the build log and fails if Lean ever says “declaration uses
											'sorry'”.
										</p>
									</li>
									<li>
										<span>03</span>
										<p>
											CI (.github/workflows/lean.yml) runs it with cached ~/.elan and lean/.lake.
											Later widened to Rust crates and docs (commit 2eff9d52).
										</p>
									</li>
								</ol>
								<div class="thm-code">
									{@render codeCard(
										{
											label: "just lean-check-sorry",
											file: "Justfile:59-64",
											code: `lean-build:
    cd lean && lake build

lean-check-sorry:
    cd lean && lake build 2>&1 | tee /tmp/lean-build.log
    ! grep -q "declaration uses 'sorry'" /tmp/lean-build.log`,
											gloss: "Build, keep the log, and fail if any declaration still uses sorry."
										},
										"config"
									)}
									<div class="ci-badges">
										<span><Icon icon="iconoir:check" width="14" /> clean lake build</span>
										<span><Icon icon="iconoir:check" width="14" /> all modules imported</span>
										<span><Icon icon="iconoir:check" width="14" /> zero sorry</span>
										<span><Icon icon="iconoir:check" width="14" /> CI on lean/**</span>
										<span><Icon icon="iconoir:check" width="14" /> contributor doc</span>
									</div>
								</div>
							</div>
						</div>
					{:else if slide.id === "boot-branch"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Issue 00 · Ways of working",
										"One integration branch,",
										"one reviewed merge."
									)}
								</div>
								{@render ownerChip("mine", "lean/README.md · commit e63ed3d2")}
							</header>
							<div class="branch-layout">
								<div class="branch-flow">
									<div class="branch-col">
										{#each ["lean-q1-bootstrap", "lean-q1-kr3-wcert", "lean-q1-kr4-finality", "lean-q1-kr6-module-boundaries", "teammates' KR branches"] as b (b)}
											<span class="branch-pill">{b}</span>
										{/each}
									</div>
									<Icon class="branch-arrow" icon="iconoir:arrow-right" width="26" />
									<div class="branch-hub">lean-q1</div>
									<Icon class="branch-arrow" icon="iconoir:arrow-right" width="26" />
									<div class="branch-hub branch-dev">dev <small>PR #252</small></div>
								</div>
								<blockquote>
									“All work … targets lean-q1 — never dev… lean-q1 gets merged into dev as a single
									reviewed unit.”
								</blockquote>
								<div class="checklist">
									<h3>Per-PR checklist</h3>
									<span><Icon icon="iconoir:check" width="14" /> zero sorry</span>
									<span
										><Icon icon="iconoir:check" width="14" /> docs/lean/NN-*.md write-up with a Rust mapping
										table</span
									>
									<span><Icon icon="iconoir:check" width="14" /> green CI</span>
									<span><Icon icon="iconoir:check" width="14" /> atomic commits</span>
								</div>
							</div>
						</div>
					{:else if slide.id === "kr3-quorum"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading("KR3 · Try it", "Build two quorums.", "Watch them overlap.")}
								</div>
								<div class="preset-row">
									<button type="button" onclick={() => preset("paper")}>Worked example</button>
									<button type="button" onclick={() => preset("majority")}>Majority trap</button>
									<button type="button" onclick={() => preset("broken")}>Faulty ≥ 1/3</button>
								</div>
							</header>
							<div class="quorum-layout">
								<div class="quorum-panel">
									<div class="rule-toggle" role="group" aria-label="Quorum rule">
										<button
											type="button"
											class:active={rule === "two-thirds"}
											aria-pressed={rule === "two-thirds"}
											onclick={() => (rule = "two-thirds")}>Strict 2/3 · 3w &gt; 2W</button
										>
										<button
											type="button"
											class:active={rule === "majority"}
											aria-pressed={rule === "majority"}
											onclick={() => (rule = "majority")}>Simple majority · 2w &gt; W</button
										>
									</div>
									<div class="matrix">
										<span class="matrix-corner">W = 100</span>
										{#each validators as v (v.id)}
											<div class="matrix-head" class:in-overlap={overlap.includes(v.id)}>
												<span class="v-dot" style={`--v-size:${1.4 + v.w / 25}rem`}>{v.id}</span>
												<small>{v.w}</small>
											</div>
										{/each}
										{#each [{ row: "q1", label: "Q1" }, { row: "q2", label: "Q2" }, { row: "faulty", label: "Faulty" }] as r (r.row)}
											<span class={`matrix-label label-${r.row}`}>{r.label}</span>
											{#each validators as v (v.id)}
												<button
													type="button"
													class={`cell cell-${r.row}`}
													class:on={rowHas(r.row as Row, v.id)}
													aria-pressed={rowHas(r.row as Row, v.id)}
													aria-label={`${r.label}: toggle ${v.id}`}
													onclick={() => toggleMember(r.row as Row, v.id)}
												>
													{rowHas(r.row as Row, v.id) ? (r.row === "faulty" ? "✗" : "✓") : "+"}
												</button>
											{/each}
										{/each}
									</div>
									<p class="matrix-hint">Click cells to add or remove validators.</p>
								</div>
								<div class="quorum-result">
									{#each [{ label: "Q1", ids: q1, w: w1, ok: ok1, cls: "q1" }, { label: "Q2", ids: q2, w: w2, ok: ok2, cls: "q2" }] as q (q.label)}
										<div class="q-bar-block">
											<div class="q-bar-head">
												<strong class={`q-name q-${q.cls}`}
													>{q.label} = &#123;{q.ids.join(", ")}&#125;</strong
												>
												<span class:q-ok={q.ok} class:q-bad={!q.ok}
													>{inequality(q.w)} {q.ok ? "✓ quorum" : "✗ not a quorum"}</span
												>
											</div>
											<div class="q-bar">
												{#each validators.filter((v) => q.ids.includes(v.id)) as v (v.id)}
													<span
														class={`q-seg q-seg-${q.cls}`}
														class:q-seg-faulty={faulty.includes(v.id)}
														style={`width:${v.w}%`}>{v.id}</span
													>
												{/each}
												<i class="q-threshold" style={`left:${threshold}%`}></i>
											</div>
										</div>
									{/each}
									<div class="overlap-box">
										<span>Q1 ∩ Q2</span>
										<strong>&#123;{overlap.join(", ")}&#125; = {weightOf(overlap)}</strong>
										<small>
											Faulty weight {faultyWeight} · honest {TOTAL - faultyWeight}
											{#if rule === "two-thirds"}
												· assumption 3·H &gt; 200: {honestAssumption ? "✓ holds" : "✗ broken"}
											{/if}
										</small>
									</div>
									<p class={`verdict verdict-${verdict.tone}`}>{verdict.text}</p>
								</div>
							</div>
						</div>
					{:else if slide.id === "kr3-boundary"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading("KR3 · Edge cases", "Exactly two-thirds", "does not count.")}
								</div>
								{@render ownerChip("mine", "boundary test: certificate.rs:272 (Issue 06)")}
							</header>
							<div class="boundary-layout">
								<div class="boundary-visual">
									<p class="boundary-cap">9 validators · weight 100 each · 6 sign</p>
									<div class="nine-grid">
										{#each Array.from({ length: 9 }, (_, k) => k) as k (k)}
											<span class:signed={k < 6}>{k < 6 ? "✓" : ""}</span>
										{/each}
									</div>
									<div class="boundary-eq">
										<span>3 × 600 = 1800</span>
										<b>=</b>
										<span>2 × 900 = 1800</span>
									</div>
									<p class="verdict verdict-danger">Not strictly greater → must fail.</p>
								</div>
								<div class="thm-code">
									{@render codeCard(
										{
											label: "quorum_is_strict_at_the_exact_boundary",
											file: "consensus/certificate.rs:272",
											code: `// 6 of 9 equal validators of weight 100:
// 3 × 600 == 2 × 900  →  not a quorum`,
											gloss: "The Rust test pins the same strict inequality Lean reasons about."
										},
										"rust"
									)}
									<div class="mutation-card">
										<h3><Icon icon="iconoir:warning-triangle" width="16" /> Mutation check</h3>
										<p>
											A deliberately weakened strict_two_thirds (simple majority) sits behind
											cfg(cordial_trace_threshold_mutation). The unchanged Lean replay rejects it —
											“its first bad certificate at support 400/700”.
										</p>
										<small>Harness: ermijeremy's KR5 work.</small>
									</div>
								</div>
							</div>
						</div>
					{:else if slide.id === "kr3-wcert"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"KR3 · Incremental evidence",
										"Collect signatures —",
										"never count twice."
									)}
								</div>
								{@render ownerChip("mine", "WCert.lean · 48 lines · commit fa09113b")}
							</header>
							<div class="thm-layout">
								<div class="wcert-play">
									<p class="slide-lead">
										Accept signers one at a time. Try accepting the same one twice.
									</p>
									<div class="wcert-buttons">
										{#each validators as v (v.id)}
											<button type="button" onclick={() => acceptSigner(v.id)}
												>accept {v.id} <small>{v.w}</small></button
											>
										{/each}
										<button type="button" class="wcert-reset" onclick={resetCert}>reset</button>
									</div>
									<div class="wcert-state">
										<div>
											<span>accepted</span><strong>&#123;{certAccepted.join(", ")}&#125;</strong>
										</div>
										<div><span>weight</span><strong>{certWeight}</strong></div>
										<div>
											<span>invariant</span><strong class:q-ok={certInvariant}
												>weight = wt(accepted) {certInvariant ? "✓" : "✗"}</strong
											>
										</div>
										<div>
											<span>3·w &gt; 200</span><strong class:q-ok={3 * certWeight > 200}
												>{3 * certWeight > 200 ? "✓ quorum" : "not yet"}</strong
											>
										</div>
									</div>
									<ol class="wcert-log">
										{#each certLog as entry (entry.key)}
											<li class:dup={entry.dup}>{entry.text}</li>
										{/each}
									</ol>
								</div>
								<div class="thm-code">
									{@render codeCard(
										{
											label: "WCert.accept_invariant",
											file: "lean/LeanVerification/WCert.lean",
											code: `def WCert.accept (w) (c) (p) :=
  if p ∈ c.accepted then c
  else { accepted := insert p c.accepted,
         weight := c.weight + w p }

theorem WCert.accept_invariant (w) (c) (p)
    (hc : c.Invariant w) : (WCert.accept w c p).Invariant w`,
											gloss:
												"With WCert.empty_invariant as the base case: the running total never drifts."
										},
										"lean"
									)}
								</div>
							</div>
						</div>
					{:else if slide.id === "kr3-rust"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>{@render heading("KR3 · Mapping", "Each lemma has", "a Rust address.")}</div>
								{@render ownerChip(
									"mine",
									"docs/lean/01-kr3-weighted-quorum-reasoning.md · 170 lines"
								)}
							</header>
							<div class="map-table" role="table" aria-label="KR3 Lean to Rust mapping">
								<div class="map-head" role="row">
									<span role="columnheader">Lean</span>
									<span role="columnheader">Rust</span>
									<span role="columnheader">Where</span>
								</div>
								{#each kr3Map as row (row.lean)}
									<div class="map-row" role="row">
										<span role="cell"><code class="map-lean">{row.lean}</code></span>
										<span role="cell"><code class="map-rust">{row.rust}</code></span>
										<span role="cell" class="map-note">{row.where}</span>
									</div>
								{/each}
							</div>
							<div class="acceptance">
								<span
									><Icon icon="iconoir:check" width="14" /> definitions + monotonicity & additivity</span
								>
								<span><Icon icon="iconoir:check" width="14" /> overlap lemma</span>
								<span><Icon icon="iconoir:check" width="14" /> n-twinedness (both families)</span>
								<span><Icon icon="iconoir:check" width="14" /> honest triple intersection</span>
								<span><Icon icon="iconoir:check" width="14" /> WCert + invariant</span>
								<span><Icon icon="iconoir:check" width="14" /> bridge lemma</span>
							</div>
							<p class="slide-foot">
								“Connect to approval/ratification” was completed in KR4 (Approval.lean).
							</p>
						</div>
					{:else if slide.id === "kr4-intuition"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>{@render heading("KR4 · Intuition", "How a leader", "becomes final.")}</div>
								{@render ownerChip("mine", "Issue #187 · PR #229 · 2026-09-01")}
							</header>
							<ol class="ladder">
								{#each ladder as rung, index (rung.step)}
									<li style={`--rung:${index}`}>
										<span class="rung-num">{index + 1}</span>
										<div>
											<strong>{rung.step}</strong>
											<p>{rung.plain}</p>
										</div>
										<code>{rung.lean}</code>
									</li>
								{/each}
							</ol>
							<p class="slide-foot">
								The safety claim: two different blocks can never both be final leaders of the same
								wave. The permanence claim: finality never reverts as the DAG grows.
							</p>
						</div>
					{:else if slide.id === "kr4-proof"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"KR4 · Proof sketch",
										"Two intersections",
										"and one contradiction."
									)}
								</div>
								{@render ownerChip("mine", "Finality.lean · as the code does it")}
							</header>
							<ol class="proof-steps">
								{#each proofSteps as step, index (step.title)}
									<li>
										<span class="proof-num">{index + 1}</span>
										<div>
											<strong>{step.title}</strong>
											<p>{step.text}</p>
										</div>
										<em class="proof-tag">{step.tag}</em>
									</li>
								{/each}
							</ol>
							<p class="slide-foot">
								KR2 supplies “who conflicts”, KR3 supplies “someone honest is in both quorums”. KR4
								is where they meet.
							</p>
						</div>
					{:else if slide.id === "kr4-assume"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"KR4 · Read the fine print",
										"A conditional theorem —",
										"on purpose."
									)}
								</div>
								{@render ownerChip("mine", "docs/lean/04-kr4-finalized-leader-safety.md")}
							</header>
							<div class="assume-grid">
								{#each assumptions as a (a.title)}
									<article class="assume-card">
										<h3>{a.title}</h3>
										<p>{a.text}</p>
										<code>{a.code}</code>
									</article>
								{/each}
							</div>
							<div class="acceptance">
								<span
									><Icon icon="iconoir:check" width="14" /> waves, leaders, Approves, Ratifies, SuperRatifies,
									FinalLeader</span
								>
								<span
									><Icon icon="iconoir:check" width="14" /> no_conflicting_finals, zero sorry, explicit
									hypotheses</span
								>
								<span><Icon icon="iconoir:check" width="14" /> FinalLeader_of_subBlocklace</span>
								<span><Icon icon="iconoir:check" width="14" /> doc + mapping table</span>
								<span class="acc-team"
									><Icon icon="iconoir:user" width="14" /> τ defined & prefix proved — by teammates (#247,
									#269)</span
								>
							</div>
						</div>
					{:else if slide.id === "r06-why"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Issue 06 · GH #189 · Deliverable D8",
										"The proofs told us",
										"what Rust should return."
									)}
								</div>
								{@render ownerChip("mine", "PR #249 · 2026-09-19 → 09-27")}
							</header>
							<div class="before-after">
								<article class="ba-card ba-before">
									<h3>Before</h3>
									<ul>
										<li>Computed exactly who formed a quorum and with how much stake…</li>
										<li>…then returned only true / false.</li>
										<li>Weights read from a live, mutable map.</li>
										<li>Ordering cache keyed by a DefaultHasher fingerprint.</li>
									</ul>
								</article>
								<Icon class="ba-arrow" icon="iconoir:arrow-right" width="30" />
								<article class="ba-card ba-after">
									<h3>After</h3>
									<ul>
										<li>
											Every weighted decision can return a <b>certificate</b> anyone can re-check.
										</li>
										<li>
											Every decision is tied to an <b>immutable, fingerprinted weight table</b>.
										</li>
										<li>Same fingerprint the trace and the Lean replay use.</li>
										<li>Public bool signatures unchanged.</li>
									</ul>
								</article>
							</div>
							<p class="slide-foot strong-foot">
								<Icon icon="iconoir:check-circle" width="18" /> No protocol logic changed — the trace
								fixtures came out byte-identical.
							</p>
						</div>
					{:else if slide.id === "r06-result"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Issue 06 · Result",
										"+1137 / −284 lines,",
										"zero behaviour change."
									)}
								</div>
								{@render ownerChip("mine", "b831765d^..799b5d56 · crates/")}
							</header>
							<div class="r06-layout">
								<ol class="commit-list">
									{#each r06Commits as c (c.c)}
										<li><code>{c.c}</code><span>{c.t}</span></li>
									{/each}
								</ol>
								<div class="r06-side">
									<div class="verify-box">
										<h3>Verification recorded in doc 06</h3>
										<span
											><Icon icon="iconoir:check" width="14" /> cargo test -p cordial-miners-core, ± --features
											trace: 0 failures</span
										>
										<span><Icon icon="iconoir:check" width="14" /> clippy clean</span>
										<span
											><Icon icon="iconoir:check" width="14" /> git diff --exit-code -- lean/traces: byte-identical</span
										>
										<span><Icon icon="iconoir:check" width="14" /> 20 new unit tests (10 + 10)</span
										>
									</div>
									<div class="gap-table">
										{#each r06Gaps as g, index (g.gap)}
											<div class="gap-row" class:gap-done={g.done}>
												<span>{index + 1}</span>
												<p>{g.gap}</p>
												<strong>{g.status}</strong>
											</div>
										{/each}
									</div>
								</div>
							</div>
						</div>
					{:else if slide.id === "integrate"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Integration · 2026-09-27",
										"lean-q1 lands in dev",
										"as one unit."
									)}
								</div>
								{@render ownerChip("mine", "PR #252 · merge e3234a1c → 45de8b8a")}
							</header>
							<div class="integrate-layout">
								<div class="merge-visual" aria-hidden="true">
									<div class="mv-lane mv-lean">
										<span>lean-q1</span>
										{#each ["#203", "#216", "#217", "#222", "#229", "#238", "#247", "#249"] as pr (pr)}
											<i>{pr}</i>
										{/each}
									</div>
									<div class="mv-merge">#252</div>
									<div class="mv-lane mv-dev">
										<span>dev</span><i>benchmarks</i><i>memoization</i>
									</div>
								</div>
								<div>
									<blockquote>
										“Preserve dev benchmark targets and shared approval/finality memoization while
										integrating Lean proofs, trace replay, weight snapshots, and quorum
										certificates.”
									</blockquote>
									<ul class="plain-list">
										<li>
											Brought every team KR into dev in one reviewed merge, as the branching rule
											required.
										</li>
										<li>
											Widened the conformance CI trigger to docs/lean/*.md and added the benchmark
											script (2eff9d52).
										</li>
										<li>
											Same day on dev: a crypto DER test fix (297b84d8) and removal of a redundant
											summary (2ba9a668).
										</li>
									</ul>
								</div>
							</div>
						</div>
					{:else if slide.id === "team-found"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Team context · KR1 & KR2",
										"The foundations",
										"everything stands on."
									)}
								</div>
								{@render ownerChip("team", "ermijeremy · Simon")}
							</header>
							<div class="team-two">
								<article class="team-card">
									<div class="team-who">
										<strong>KR1 · Blocklace core</strong><small
											>ermijeremy · PR #216 · 2026-08-26</small
										>
									</div>
									<p>
										Defined blocks and blocklaces, and when a blocklace is closed (every parent
										present). Proved “observes” is a partial order on a well-founded DAG, with an
										executable observeSet proved sound and complete.
									</p>
									<div class="thm-tags">
										{#each ["insertPreservesClosed", "insertRequiresPredecessors", "directPred_wf_of_valid", "observes_partialOrder", "observeSet_equiv"] as n (n)}
											<code>{n}</code>
										{/each}
									</div>
								</article>
								<article class="team-card">
									<div class="team-who">
										<strong>KR2 · Equivocation</strong><small
											>Simon (simon19f3) · PR #222 · 2026-08-30</small
										>
									</div>
									<p>
										First proofs of equivocation and honest-chain properties, the KR2 doc, then a
										round-free refactor. Also the design-layout doc (PR #191). My follow-up aligned
										it with Rust's depth semantics.
									</p>
									<div class="thm-tags">
										{#each ["honest_chain_linearity", "honest_not_equivocator", "equivocation_exclusion"] as n (n)}
											<code>{n}</code>
										{/each}
									</div>
								</article>
							</div>
						</div>
					{:else if slide.id === "team-pipeline"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading("Team context · KR5", "Replay real Rust runs", "inside Lean.")}
								</div>
								{@render ownerChip("team", "ermijeremy · PR #238 · 2026-09-16")}
							</header>
							<div class="pipeline">
								{#each pipeline as step, index (step.title)}
									<div class="pipe-step" class:pipe-final={index === pipeline.length - 1}>
										<Icon icon={step.icon} width="22" />
										<strong>{step.title}</strong>
										<small>{step.sub}</small>
									</div>
									{#if index < pipeline.length - 1}
										<span class="pipe-arrow" aria-hidden="true"
											><Icon icon="iconoir:arrow-right" width="20" /></span
										>
									{/if}
								{/each}
							</div>
							<div class="ci-band">
								<h3>
									<Icon icon="iconoir:git-pull-request" width="16" /> lean.yml · conformance job, on PRs
									into lean-q1, dev, master
								</h3>
								<ol>
									{#each ciSteps as s, index (s)}
										<li><span>{index + 1}</span>{s}</li>
									{/each}
								</ol>
							</div>
							<p class="slide-foot">
								Option 1 means conformance on exercised behaviour: Lean re-decides every event; it
								does not prove the Rust source.
							</p>
						</div>
					{:else if slide.id === "team-mapping"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Team context · KR5",
										"Break it on purpose,",
										"map every theorem."
									)}
								</div>
								{@render ownerChip("team", "ermijeremy · conformance_tests.lean · docs/lean/05b")}
							</header>
							<div class="mapping-layout">
								<div class="mut-box">
									<h3>11 semantic mutations Lean must reject</h3>
									<div class="mut-grid">
										{#each mutations as m (m)}
											<code>{m}</code>
										{/each}
									</div>
									<small
										>+ 1 parser test (all 15 event kinds and malformed input) · + 1 real-Rust
										threshold mutation gate</small
									>
								</div>
								<div
									class="map-table compact"
									role="table"
									aria-label="Proof-to-test mapping sample"
								>
									<div class="map-head" role="row">
										<span role="columnheader">Lean theorem</span>
										<span role="columnheader">Rust function</span>
										<span role="columnheader">Rust test</span>
									</div>
									{#each mappingSample as row (row.lean)}
										<div class="map-row" role="row">
											<span role="cell"><code class="map-lean">{row.lean}</code></span>
											<span role="cell"><code class="map-rust">{row.rust}</code></span>
											<span role="cell" class="map-note">{row.test}</span>
										</div>
									{/each}
									<p class="map-caveat">
										Sample of 117 rows. 05b's own caveat: a Rust test “exercises a related concrete
										scenario; it does not prove Rust satisfies the theorem universally.”
									</p>
								</div>
							</div>
						</div>
					{:else if slide.id === "team-tau"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>{@render heading("Team context · τ ordering", "From axiom", "to proof.")}</div>
								{@render ownerChip("team", "nursu79 · PR #247 · ermijeremy · PR #247, #269")}
							</header>
							<div class="tau-layout">
								<div class="tau-steps">
									<div class="tau-step tau-old">
										<span>My KR4 version</span>
										<code>opaque tau · axiom tau_prefix_monotone</code>
										<small>documented as a deliberate trusted boundary</small>
									</div>
									<div class="tau-step">
										<span>nursu79 · #247 · 09-21</span>
										<code>tauRef</code>
										<small
											>executable τ mirroring ordering.rs: latest final leader → earlier ratified
											leaders → deterministic sort</small
										>
									</div>
									<div class="tau-step">
										<span>ermijeremy · #247</span>
										<code>tauRef_correct · tauRef_deterministic · tauRef_nodup</code>
										<small>properties of the executable τ</small>
									</div>
									<div class="tau-step tau-new">
										<span>ermijeremy · #269 · 10-14</span>
										<code>tauRef_prefix_of_validBlocklaceGrowth</code>
										<small
											>prefix safety with no axiom — built on my FinalLeader_of_subBlocklace</small
										>
									</div>
								</div>
								<div class="thm-code">
									{@render codeCard(
										{
											label: "tauRef_prefix_of_validBlocklaceGrowth (conclusion)",
											file: "lean/LeanVerification/OrderingProofs.lean",
											code: `(hGrowth : ValidBlocklaceGrowth … B B' …)
(hOld : tauRef … B … = .ok oldOutput) :
∃ suffix,
  tauRef … B' … = .ok (oldOutput ++ suffix)`,
											gloss:
												"When the blocklace grows validly, the old order is a prefix of the new one."
										},
										"lean"
									)}
								</div>
							</div>
						</div>
					{:else if slide.id === "team-equiv"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Team context · τ equivocation safety",
										"Never both branches —",
										"but maybe one."
									)}
								</div>
								{@render ownerChip("team", "ermijeremy · PR #308 · 2026-11-12 (HEAD)")}
							</header>
							<div class="thm-layout">
								<ol class="thm-points">
									<li>
										<span>01</span>
										<p>
											The complete τ output, across all leader epochs, never contains both branches
											of a fork: tauRef_forkFree.
										</p>
									</li>
									<li>
										<span>02</span>
										<p>
											“Neither branch ever appears” is <b>false</b> in general — refuted by a machine-checked
											counterexample.
										</p>
									</li>
									<li>
										<span>03</span>
										<p>
											The stronger property holds only when every emitting leader has acknowledged
											the equivocation. A wavelength-3, two-wave example exercises the realistic
											case.
										</p>
									</li>
								</ol>
								<div class="thm-code">
									{@render codeCard(
										{
											label: "blanket_exclusion_false",
											file: "lean/LeanVerification/OrderingEquivocationExamples.lean",
											code: `theorem blanket_exclusion_false :
    ¬ (∀ output, tauRef … = .ok output →
      ∀ left right, Equivocation B valid left right →
        left ∉ output ∧ right ∉ output)`,
											gloss:
												"A concrete run where τ emits one branch: proving a claim false is also a result."
										},
										"lean"
									)}
									{@render codeCard(
										{
											label: "ForkFree",
											file: "lean/LeanVerification/OrderingEquivocation.lean",
											code: `def ForkFree (B : Blocklace) (output : List BlockId) : Prop :=
  ∀ left ∈ output, ∀ right ∈ output, ¬ Fork B left right`,
											gloss: "What is guaranteed: no two outputs are a fork pair."
										},
										"lean"
									)}
								</div>
							</div>
						</div>
					{:else if slide.id === "team-slash"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Team context · beyond the plan",
										"Proof-of-Reputation",
										"slashing, in Lean."
									)}
								</div>
								{@render ownerChip("team", "ermijeremy · 5 PRs into dev · Oct–Nov 2026")}
							</header>
							<p class="slide-lead">
								Not in Objective.md: how equivocation evidence becomes a reputation penalty.
							</p>
							<ol class="slash-track">
								{#each slashing as s (s.pr)}
									<li>
										<span class="slash-pr">{s.pr}<small>{s.date}</small></span>
										<code>{s.mod}.lean</code>
										<p>{s.what}</p>
									</li>
								{/each}
							</ol>
							<p class="slide-foot">
								Rust-side work by others: binia01 (#228, #259, #289) and eyosi168 (#273, #291).
							</p>
						</div>
					{:else if slide.id === "caveat-proof"}
						<div class="slide-inner">
							{@render heading("Caveats · scope of the proofs", "What the proofs", "do not say.")}
							<div class="caveat-grid">
								{#each proofCaveats as c (c.t)}
									<article class="caveat-card">
										<Icon icon="iconoir:info-circle" width="18" />
										<h3>{c.t}</h3>
										<p>{c.d}</p>
									</article>
								{/each}
							</div>
						</div>
					{:else if slide.id === "caveat-eng"}
						<div class="slide-inner">
							{@render heading("Caveats · engineering", "Gaps we know", "and track.")}
							<div class="caveat-grid">
								{#each engCaveats as c (c.t)}
									<article class="caveat-card caveat-eng">
										<Icon icon="iconoir:warning-circle" width="18" />
										<h3>{c.t}</h3>
										<p>{c.d}</p>
									</article>
								{/each}
							</div>
						</div>
					{:else if slide.id === "next"}
						<div class="slide-inner">
							{@render heading("Next steps", "From proved model", "to verified kernels.")}
							<div class="next-grid">
								{#each nextSteps as col, index (col.h)}
									<article class="next-col" style={`--next:${index}`}>
										<h3>{col.h}</h3>
										<ul>
											{#each col.items as item (item)}
												<li>{item}</li>
											{/each}
										</ul>
									</article>
								{/each}
							</div>
						</div>
					{:else if slide.id === "close"}
						<div class="cover-grid" aria-hidden="true"></div>
						<div class="close-layout">
							<div class="close-mark" aria-hidden="true">∎</div>
							<p class="deck-kicker"><span></span> Thank you</p>
							<h2 class="close-title">Questions?</h2>
							<div class="close-summary">
								<span><b>Issue 00</b> pinned project, CI rejects sorry</span>
								<span><b>KR3</b> two 2/3 quorums share an honest validator</span>
								<span><b>KR4</b> one final leader per wave, finality never reverts</span>
								<span><b>Issue 06</b> checkable certificates on frozen weights</span>
							</div>
							<p class="close-who">{profile.name} · github.com/Nama21yo</p>
						</div>
					{/if}
				</section>
			{/each}
		</div>

		<div class="deck-controls">
			<button
				type="button"
				onclick={() => goToSlide(activeSlide - 1)}
				disabled={activeSlide === 0}
				aria-label="Previous slide"
			>
				<Icon icon="iconoir:arrow-left" width="19" />
			</button>

			<div class="deck-segments" aria-label="Choose slide">
				{#each slides as slide, index (slide.id)}
					<button
						type="button"
						class:active={activeSlide === index}
						class:seen={index < activeSlide}
						onclick={() => goToSlide(index)}
						aria-label={`Go to slide ${index + 1}: ${slide.short}`}
						aria-current={activeSlide === index ? "step" : undefined}
						title={slide.short}
					></button>
				{/each}
			</div>

			<span class="deck-counter">
				<span class="deck-part">{slides[activeSlide].part}</span>
				{String(activeSlide + 1).padStart(2, "0")} / {slideCount}
			</span>

			<button
				type="button"
				onclick={() => goToSlide(activeSlide + 1)}
				disabled={activeSlide === slideCount - 1}
				aria-label="Next slide"
			>
				<Icon icon="iconoir:arrow-right" width="19" />
			</button>
		</div>
	</div>
</section>

<style>
	.presentation-shell {
		--deck-bg: #0e1412;
		--deck-ink: #f2f7f4;
		--deck-muted: rgba(242, 247, 244, 0.64);
		--deck-faint: rgba(242, 247, 244, 0.42);
		--deck-line: rgba(255, 255, 255, 0.12);
		--deck-panel: rgba(255, 255, 255, 0.045);
		--proof: #5ee6a8;
		--proof-deep: #1f9d6a;
		--rust: #f5a56b;
		--deck-cyan: #6fe5ec;
		--deck-amber: #f6c96b;
		--deck-violet: #a594ff;
		--deck-rose: #fb7185;
		--mono: ui-monospace, "JetBrains Mono", "SFMono-Regular", Menlo, Consolas, monospace;
	}

	/* ── deck chrome ─────────────────────────────── */

	.deck {
		position: relative;
		overflow: hidden;
		height: min(88vh, 880px);
		min-height: 40rem;
		border: 1px solid var(--deck-line);
		border-radius: 2rem;
		background: var(--deck-bg);
		color: var(--deck-ink);
		box-shadow: 0 40px 140px rgba(15, 23, 42, 0.28);
		isolation: isolate;
	}

	.deck:fullscreen {
		width: 100vw;
		height: 100vh;
		min-height: 100vh;
		border: 0;
		border-radius: 0;
	}

	.deck-progress {
		position: absolute;
		top: 0;
		right: 0;
		left: 0;
		z-index: 20;
		height: 4px;
		background: rgba(255, 255, 255, 0.08);
	}

	.deck-progress span {
		display: block;
		height: 100%;
		background: linear-gradient(90deg, var(--proof), var(--deck-cyan));
		transition: width 500ms cubic-bezier(0.22, 1, 0.36, 1);
	}

	.deck-track {
		display: flex;
		height: 100%;
		transition: transform 650ms cubic-bezier(0.22, 1, 0.36, 1);
	}

	.slide {
		position: relative;
		flex: 0 0 100%;
		width: 100%;
		height: 100%;
		overflow-x: hidden;
		overflow-y: auto;
		padding: clamp(1.4rem, 3vw, 2.8rem) clamp(1.6rem, 4vw, 3.6rem);
		padding-bottom: 6.5rem;
		background:
			radial-gradient(circle at 88% 8%, rgba(94, 230, 168, 0.1), transparent 32%),
			radial-gradient(circle at 6% 96%, rgba(111, 229, 236, 0.07), transparent 30%), var(--deck-bg);
		scrollbar-width: thin;
		scrollbar-color: rgba(255, 255, 255, 0.18) transparent;
	}

	.slide-inner {
		position: relative;
		z-index: 2;
		display: flex;
		flex-direction: column;
		gap: 1rem;
		max-width: 86rem;
		min-height: 100%;
		margin: 0 auto;
	}

	.slide-inner > *,
	.thm-layout > *,
	.thm-code > * {
		min-width: 0;
	}

	.deck-kicker {
		display: flex;
		align-items: center;
		gap: 0.65rem;
		color: var(--proof);
		font-size: 0.7rem;
		font-weight: 900;
		letter-spacing: 0.2em;
		text-transform: uppercase;
	}

	.deck-kicker span {
		flex: none;
		width: 1.8rem;
		height: 2px;
		background: currentColor;
	}

	.slide-title {
		max-width: 64rem;
		margin-top: 0.6rem;
		font-family: var(--font-display);
		font-size: clamp(1.9rem, 3.5vw, 3.4rem);
		font-weight: 900;
		letter-spacing: -0.045em;
		line-height: 0.98;
	}

	.slide-title em {
		color: var(--proof);
		font-style: normal;
	}

	.slide-lead {
		max-width: 52rem;
		color: var(--deck-muted);
		font-size: clamp(0.95rem, 1.2vw, 1.08rem);
		line-height: 1.65;
	}

	.slide-foot {
		margin-top: auto;
		color: var(--deck-faint);
		font-size: 0.82rem;
		line-height: 1.6;
	}

	.strong-foot {
		display: flex;
		align-items: center;
		gap: 0.6rem;
		color: var(--proof);
		font-size: 1rem;
		font-weight: 800;
	}

	.deck-controls {
		position: absolute;
		right: 1.2rem;
		bottom: 1.2rem;
		left: 1.2rem;
		z-index: 25;
		display: flex;
		align-items: center;
		gap: 0.8rem;
		border: 1px solid var(--deck-line);
		border-radius: 999px;
		background: rgba(14, 20, 18, 0.86);
		padding: 0.45rem;
		backdrop-filter: blur(18px);
	}

	.deck-controls > button,
	.deck-icon-button {
		display: grid;
		flex: none;
		width: 2.35rem;
		height: 2.35rem;
		place-items: center;
		border: 1px solid rgba(255, 255, 255, 0.1);
		border-radius: 50%;
		background: rgba(255, 255, 255, 0.06);
		color: var(--deck-ink);
		transition:
			transform 180ms ease,
			background 180ms ease,
			opacity 180ms ease;
	}

	.deck-icon-button {
		border-color: color-mix(in srgb, var(--foreground) 12%, transparent);
		background: color-mix(in srgb, var(--background) 78%, transparent);
		color: var(--foreground);
	}

	.deck-controls > button:hover:not(:disabled),
	.deck-icon-button:hover {
		transform: translateY(-2px);
		background: var(--proof);
		color: #0e1412;
	}

	.deck-controls > button:disabled {
		cursor: not-allowed;
		opacity: 0.28;
	}

	.deck-segments {
		display: flex;
		flex: 1;
		min-width: 0;
		gap: 3px;
	}

	.deck-segments button {
		flex: 1;
		min-width: 0;
		height: 0.5rem;
		border-radius: 999px;
		background: rgba(255, 255, 255, 0.16);
		transition:
			background 260ms ease,
			transform 200ms ease;
	}

	.deck-segments button.seen {
		background: rgba(94, 230, 168, 0.42);
	}

	.deck-segments button.active {
		background: var(--proof);
		transform: scaleY(1.5);
	}

	.deck-segments button:hover {
		background: var(--deck-cyan);
	}

	.deck-counter {
		display: flex;
		flex: none;
		align-items: center;
		gap: 0.6rem;
		color: var(--deck-muted);
		font-size: 0.65rem;
		font-weight: 900;
		letter-spacing: 0.15em;
		white-space: nowrap;
	}

	.deck-part {
		border: 1px solid rgba(94, 230, 168, 0.3);
		border-radius: 999px;
		padding: 0.2rem 0.55rem;
		color: var(--proof);
		letter-spacing: 0.1em;
		text-transform: uppercase;
	}

	/* ── owner chip ─────────────────────────────── */

	.owner-chip {
		display: inline-flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.35rem 0.6rem;
		max-width: 26rem;
		border: 1px solid var(--deck-line);
		border-radius: 1rem;
		background: var(--deck-panel);
		padding: 0.55rem 0.8rem;
	}

	.owner-chip strong {
		font-size: 0.68rem;
		font-weight: 900;
		letter-spacing: 0.16em;
		text-transform: uppercase;
	}

	.owner-chip small {
		color: var(--deck-muted);
		font-size: 0.74rem;
	}

	.owner-dot {
		width: 0.6rem;
		height: 0.6rem;
		border-radius: 50%;
		background: var(--deck-faint);
	}

	.owner-mine {
		border-color: rgba(94, 230, 168, 0.38);
		background: rgba(94, 230, 168, 0.08);
	}

	.owner-mine strong {
		color: var(--proof);
	}

	.owner-mine .owner-dot {
		background: var(--proof);
		box-shadow: 0 0 14px var(--proof);
	}

	.owner-shared strong {
		color: var(--deck-cyan);
	}

	.owner-shared .owner-dot {
		background: linear-gradient(90deg, var(--proof) 50%, var(--deck-violet) 50%);
	}

	.owner-team strong {
		color: var(--deck-violet);
	}

	.owner-team .owner-dot {
		background: var(--deck-violet);
	}

	/* ── theorem template ─────────────────────────────── */

	.thm-header {
		display: flex;
		flex-wrap: wrap;
		align-items: end;
		justify-content: space-between;
		gap: 1rem 2rem;
	}

	.thm-layout {
		display: grid;
		flex: 1;
		gap: 1.4rem;
		align-items: start;
	}

	.thm-points {
		display: grid;
		gap: 0.9rem;
	}

	.thm-points li {
		display: grid;
		grid-template-columns: 2.4rem 1fr;
		gap: 0.8rem;
		align-items: start;
		border-bottom: 1px solid var(--deck-line);
		padding-bottom: 0.9rem;
	}

	.thm-points li > span {
		color: var(--proof);
		font-family: var(--mono);
		font-size: 0.82rem;
		font-weight: 800;
	}

	.thm-points p {
		font-size: clamp(0.95rem, 1.25vw, 1.1rem);
		line-height: 1.55;
	}

	.thm-points p b {
		color: var(--proof);
	}

	.thm-note {
		border: 0 !important;
		border-radius: 1rem;
		background: rgba(246, 201, 107, 0.08);
		padding: 0.8rem !important;
		color: var(--deck-amber);
	}

	.thm-note p {
		color: var(--deck-ink);
		font-size: 0.92rem !important;
	}

	.thm-code {
		display: grid;
		gap: 1rem;
	}

	.code-card {
		overflow: hidden;
		border: 1px solid var(--deck-line);
		border-left: 3px solid var(--proof);
		border-radius: 1.1rem;
		background: rgba(0, 0, 0, 0.32);
	}

	.code-rust {
		border-left-color: var(--rust);
	}

	.code-config {
		border-left-color: var(--deck-violet);
	}

	.code-config .code-lang {
		color: var(--deck-violet);
	}

	.code-config .code-gloss::before {
		color: var(--deck-violet);
	}

	.code-card figcaption {
		display: flex;
		flex-wrap: wrap;
		align-items: baseline;
		gap: 0.3rem 0.8rem;
		border-bottom: 1px solid var(--deck-line);
		padding: 0.7rem 0.95rem;
	}

	.code-lang {
		display: inline-flex;
		align-items: center;
		gap: 0.35rem;
		color: var(--proof);
		font-size: 0.62rem;
		font-weight: 900;
		letter-spacing: 0.15em;
		text-transform: uppercase;
	}

	.code-rust .code-lang {
		color: var(--rust);
	}

	.code-card figcaption strong {
		font-family: var(--mono);
		font-size: 0.82rem;
		overflow-wrap: anywhere;
	}

	.code-card figcaption small {
		margin-left: auto;
		color: var(--deck-faint);
		font-family: var(--mono);
		font-size: 0.68rem;
		overflow-wrap: anywhere;
	}

	.code-card pre {
		overflow-x: auto;
		margin: 0;
		padding: 0.9rem 1rem;
		color: #e6f4ec;
		font-family: var(--mono);
		font-size: clamp(0.7rem, 0.9vw, 0.78rem);
		line-height: 1.5;
		tab-size: 2;
		scrollbar-width: thin;
	}

	.code-gloss {
		border-top: 1px dashed var(--deck-line);
		padding: 0.65rem 0.95rem 0.8rem;
		color: var(--deck-muted);
		font-size: 0.82rem;
		line-height: 1.5;
	}

	.code-gloss::before {
		content: "→ ";
		color: var(--proof);
		font-weight: 900;
	}

	.code-rust .code-gloss::before {
		color: var(--rust);
	}

	.plain-list {
		display: grid;
		gap: 0.75rem;
		margin-bottom: 1.2rem;
	}

	.plain-list li {
		position: relative;
		padding-left: 1.4rem;
		color: var(--deck-ink);
		font-size: 1rem;
		line-height: 1.55;
	}

	.plain-list li::before {
		content: "✓";
		position: absolute;
		left: 0;
		color: var(--proof);
		font-weight: 900;
	}

	.plain-list b {
		color: var(--proof);
	}

	blockquote {
		border-left: 3px solid var(--deck-cyan);
		padding: 0.4rem 0 0.4rem 1rem;
		color: var(--deck-ink);
		font-family: var(--font-display);
		font-size: clamp(1rem, 1.5vw, 1.25rem);
		font-style: italic;
		line-height: 1.5;
	}

	.acceptance,
	.ci-badges {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
	}

	.acceptance span,
	.ci-badges span {
		display: inline-flex;
		align-items: center;
		gap: 0.35rem;
		border: 1px solid rgba(94, 230, 168, 0.3);
		border-radius: 999px;
		background: rgba(94, 230, 168, 0.07);
		padding: 0.35rem 0.7rem;
		color: var(--proof);
		font-size: 0.76rem;
		font-weight: 700;
	}

	.acceptance .acc-team {
		border-color: rgba(165, 148, 255, 0.35);
		background: rgba(165, 148, 255, 0.08);
		color: var(--deck-violet);
	}

	/* ── cover & close ─────────────────────────────── */

	.slide-cover,
	.slide-close {
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		background:
			radial-gradient(circle at 80% 24%, rgba(94, 230, 168, 0.2), transparent 32%),
			radial-gradient(circle at 10% 90%, rgba(111, 229, 236, 0.14), transparent 34%), #0c1210;
	}

	.cover-grid {
		position: absolute;
		inset: 0;
		opacity: 0.2;
		background-image:
			linear-gradient(rgba(255, 255, 255, 0.12) 1px, transparent 1px),
			linear-gradient(90deg, rgba(255, 255, 255, 0.12) 1px, transparent 1px);
		background-size: 54px 54px;
		mask-image: radial-gradient(circle at 70% 40%, black, transparent 72%);
		pointer-events: none;
	}

	.cover-turnstile {
		position: absolute;
		top: 50%;
		right: 6%;
		color: transparent;
		font-family: var(--font-display);
		font-size: clamp(14rem, 30vw, 30rem);
		font-weight: 900;
		line-height: 1;
		-webkit-text-stroke: 2px rgba(94, 230, 168, 0.28);
		translate: 0 -55%;
		animation: turnstileFloat 7s ease-in-out infinite;
		pointer-events: none;
	}

	.cover-copy,
	.cover-footer {
		position: relative;
		z-index: 3;
	}

	.cover-copy h1 {
		max-width: 60rem;
		margin-top: 1.6rem;
		font-family: var(--font-display);
		font-size: clamp(3rem, 7.4vw, 7.6rem);
		font-weight: 900;
		letter-spacing: -0.065em;
		line-height: 0.86;
	}

	.cover-copy h1 strong {
		display: block;
		color: transparent;
		-webkit-text-stroke: 1.5px rgba(94, 230, 168, 0.85);
	}

	.cover-copy p {
		max-width: 42rem;
		margin-top: 1.8rem;
		color: var(--deck-muted);
		font-size: clamp(1rem, 1.5vw, 1.25rem);
		line-height: 1.7;
	}

	.cover-footer {
		display: flex;
		flex-wrap: wrap;
		align-items: end;
		justify-content: space-between;
		gap: 2rem;
	}

	.cover-footer > div:first-child {
		display: grid;
		gap: 0.2rem;
	}

	.cover-footer span,
	.cover-footer small {
		color: var(--deck-muted);
		font-size: 0.69rem;
		font-weight: 800;
		letter-spacing: 0.16em;
		text-transform: uppercase;
	}

	.cover-footer strong {
		font-size: 1.2rem;
	}

	.cover-mark {
		display: grid;
		gap: 0.5rem;
		justify-items: center;
		border: 1px solid rgba(94, 230, 168, 0.3);
		border-radius: 1.4rem;
		background: rgba(94, 230, 168, 0.07);
		padding: 1rem 1.3rem;
		rotate: -3deg;
	}

	.kernel-badge {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
		border-radius: 999px;
		background: var(--proof);
		padding: 0.35rem 0.8rem;
		color: #06261a !important;
		letter-spacing: 0.12em !important;
	}

	.close-layout {
		position: relative;
		z-index: 2;
		display: grid;
		gap: 1.2rem;
		align-content: center;
		justify-items: start;
		min-height: 100%;
		max-width: 70rem;
		margin: 0 auto;
		width: 100%;
	}

	.close-mark {
		color: var(--proof);
		font-family: var(--font-display);
		font-size: clamp(4rem, 9vw, 7rem);
		line-height: 1;
	}

	.close-title {
		font-family: var(--font-display);
		font-size: clamp(3.2rem, 8vw, 7.5rem);
		font-weight: 900;
		letter-spacing: -0.06em;
		line-height: 0.9;
	}

	.close-summary {
		display: grid;
		gap: 0.6rem;
		width: 100%;
	}

	.close-summary span {
		border-left: 3px solid var(--proof);
		padding-left: 0.8rem;
		color: var(--deck-muted);
		font-size: 1rem;
	}

	.close-summary b {
		margin-right: 0.4rem;
		color: var(--deck-ink);
	}

	.close-who {
		color: var(--deck-faint);
		font-size: 0.8rem;
		font-weight: 800;
		letter-spacing: 0.14em;
		text-transform: uppercase;
	}

	/* ── agenda ─────────────────────────────── */

	.agenda-grid {
		display: grid;
		gap: 0.8rem;
		grid-template-columns: repeat(auto-fit, minmax(min(100%, 15rem), 1fr));
	}

	.agenda-card {
		display: grid;
		gap: 0.35rem;
		align-content: start;
		border: 1px solid var(--deck-line);
		border-radius: 1.2rem;
		background: var(--deck-panel);
		padding: 1rem;
		text-align: left;
		transition:
			transform 200ms ease,
			border-color 200ms ease;
	}

	.agenda-card:hover {
		transform: translateY(-3px);
		border-color: var(--deck-cyan);
	}

	.agenda-mine {
		border-color: rgba(94, 230, 168, 0.35);
		background: rgba(94, 230, 168, 0.06);
	}

	.agenda-num {
		color: var(--proof);
		font-family: var(--mono);
		font-size: 0.78rem;
		font-weight: 800;
	}

	.agenda-card strong {
		font-size: 1.1rem;
	}

	.agenda-card small {
		color: var(--deck-muted);
		font-size: 0.78rem;
		line-height: 1.5;
	}

	.agenda-card em {
		color: var(--deck-faint);
		font-size: 0.68rem;
		font-style: normal;
		font-weight: 800;
		letter-spacing: 0.14em;
		text-transform: uppercase;
	}

	/* ── why ─────────────────────────────── */

	.why-grid,
	.lean60-grid,
	.plan-grid,
	.boot-layout,
	.quorum-layout,
	.boundary-layout,
	.r06-layout,
	.integrate-layout,
	.team-two,
	.mapping-layout,
	.tau-layout,
	.contrib-layout {
		display: grid;
		gap: 1.2rem;
	}

	.why-grid > *,
	.plan-grid > *,
	.boot-layout > *,
	.quorum-layout > *,
	.boundary-layout > *,
	.r06-layout > *,
	.integrate-layout > *,
	.team-two > *,
	.mapping-layout > *,
	.tau-layout > *,
	.contrib-layout > *,
	.lean60-grid > * {
		min-width: 0;
	}

	.why-card {
		display: grid;
		gap: 0.7rem;
		align-content: start;
		border: 1px solid var(--deck-line);
		border-radius: 1.4rem;
		background: var(--deck-panel);
		padding: 1.3rem;
		color: var(--deck-cyan);
	}

	.why-card h3 {
		color: var(--deck-ink);
		font-family: var(--font-display);
		font-size: 1.5rem;
		font-weight: 900;
	}

	.why-card p {
		color: var(--deck-ink);
		font-size: 1rem;
		line-height: 1.55;
	}

	.why-card small {
		color: var(--deck-muted);
		font-size: 0.8rem;
	}

	.why-proof {
		border-color: rgba(94, 230, 168, 0.4);
		color: var(--proof);
	}

	.why-risk {
		color: var(--deck-rose);
	}

	.why-sample {
		display: grid;
		gap: 0.35rem;
	}

	.why-sample span {
		border-radius: 0.6rem;
		background: rgba(111, 229, 236, 0.08);
		padding: 0.4rem 0.6rem;
		color: var(--deck-cyan);
		font-family: var(--mono);
		font-size: 0.78rem;
	}

	.why-forall {
		border-radius: 0.8rem;
		background: rgba(94, 230, 168, 0.1);
		padding: 0.8rem;
		color: var(--proof);
		font-family: var(--mono);
		font-size: 1.3rem;
		text-align: center;
	}

	.fork-mini {
		display: grid;
		gap: 0.4rem;
	}

	.fork-mini span {
		border: 1px dashed rgba(251, 113, 133, 0.5);
		border-radius: 0.6rem;
		padding: 0.4rem 0.6rem;
		color: var(--deck-rose);
		font-family: var(--mono);
		font-size: 0.78rem;
	}

	.fork-b {
		margin-left: 1.4rem;
	}

	/* ── lean in 60 ─────────────────────────────── */

	.lean60-steps {
		display: grid;
		gap: 0.8rem;
		align-content: start;
	}

	.lean60-steps li {
		display: grid;
		grid-template-columns: 2.6rem 1fr;
		gap: 0.9rem;
		align-items: center;
		border: 1px solid var(--deck-line);
		border-radius: 1.2rem;
		background: var(--deck-panel);
		padding: 1rem;
	}

	.lean60-steps li > span {
		display: grid;
		width: 2.6rem;
		height: 2.6rem;
		place-items: center;
		border-radius: 50%;
		background: var(--proof);
		color: #06261a;
		font-weight: 900;
	}

	.lean60-steps strong {
		font-size: 1.05rem;
	}

	.lean60-steps p {
		color: var(--deck-muted);
		font-size: 0.92rem;
		line-height: 1.5;
	}

	.lean60-holes {
		display: grid;
		gap: 0.8rem;
		align-content: start;
	}

	.hole-card {
		display: grid;
		grid-template-columns: 5rem 1fr;
		gap: 0.9rem;
		align-items: center;
		border: 1px dashed rgba(246, 201, 107, 0.45);
		border-radius: 1rem;
		padding: 0.8rem 1rem;
	}

	.hole-card code {
		color: var(--deck-amber);
		font-family: var(--mono);
		font-size: 1.05rem;
		font-weight: 800;
	}

	.hole-card p {
		color: var(--deck-muted);
		font-size: 0.88rem;
		line-height: 1.5;
	}

	/* ── plan ─────────────────────────────── */

	.kr-list {
		display: grid;
		gap: 0.4rem;
	}

	.kr-row {
		display: grid;
		grid-template-columns: 3.4rem 1fr;
		gap: 0.8rem;
		align-items: start;
		border-bottom: 1px solid var(--deck-line);
		padding-bottom: 0.4rem;
	}

	.kr-tag {
		border-radius: 0.6rem;
		background: rgba(94, 230, 168, 0.12);
		padding: 0.3rem 0;
		color: var(--proof);
		font-family: var(--mono);
		font-size: 0.82rem;
		font-weight: 800;
		text-align: center;
	}

	.kr-row strong {
		font-size: 0.98rem;
	}

	.kr-row p {
		color: var(--deck-muted);
		font-size: 0.84rem;
		line-height: 1.45;
	}

	.kr-row small {
		display: inline-flex;
		align-items: center;
		gap: 0.3rem;
		margin-top: 0.2rem;
		color: var(--deck-cyan);
		font-size: 0.74rem;
	}

	.deliv-list {
		display: grid;
		gap: 0.3rem;
		align-content: start;
		border: 1px solid var(--deck-line);
		border-radius: 1.3rem;
		background: var(--deck-panel);
		padding: 1rem;
	}

	.deliv-list h3,
	.scaffold h3,
	.checklist h3,
	.verify-box h3,
	.mut-box h3,
	.contrib-rust h3,
	.ci-band h3,
	.mutation-card h3 {
		display: flex;
		align-items: center;
		gap: 0.4rem;
		margin-bottom: 0.3rem;
		color: var(--deck-muted);
		font-size: 0.68rem;
		font-weight: 900;
		letter-spacing: 0.16em;
		text-transform: uppercase;
	}

	.deliv-row {
		display: grid;
		grid-template-columns: 1.2rem 1fr;
		gap: 0.1rem 0.5rem;
		align-items: start;
		border-radius: 0.8rem;
		padding: 0.45rem 0.55rem;
		color: var(--deck-violet);
	}

	.deliv-row span {
		color: var(--deck-ink);
		font-size: 0.9rem;
		font-weight: 700;
	}

	.deliv-row small {
		grid-column: 2;
		color: var(--deck-muted);
		font-family: var(--mono);
		font-size: 0.72rem;
	}

	.deliv-mine {
		background: rgba(94, 230, 168, 0.08);
		color: var(--proof);
	}

	/* ── dependency graph ─────────────────────────────── */

	.deps-wrap {
		display: grid;
		gap: 1rem;
	}

	.deps-svg {
		width: 100%;
		height: auto;
		max-height: 25rem;
	}

	.dep-edges path {
		fill: none;
		stroke-width: 2.4;
	}

	.dep-edges .hard {
		stroke: #8ff0c4;
	}

	.dep-edges .soft {
		stroke: #f6c96b;
		stroke-dasharray: 7 6;
	}

	.dep-edges .same {
		stroke: rgba(255, 255, 255, 0.35);
		stroke-dasharray: 2 6;
	}

	.dep-node rect {
		fill: rgba(255, 255, 255, 0.05);
		stroke: rgba(255, 255, 255, 0.28);
		stroke-width: 1.5;
	}

	.dep-node.mine rect {
		fill: rgba(94, 230, 168, 0.14);
		stroke: #5ee6a8;
	}

	.dep-node text {
		fill: #f2f7f4;
		font-family: var(--mono);
		font-size: 17px;
		font-weight: 800;
		text-anchor: middle;
	}

	.dep-node text.sub {
		fill: rgba(242, 247, 244, 0.66);
		font-family: var(--font-sans);
		font-size: 13px;
		font-weight: 600;
	}

	.deps-list {
		display: none;
		gap: 0.45rem;
	}

	.deps-list li {
		border-left: 3px solid rgba(255, 255, 255, 0.25);
		padding-left: 0.7rem;
		color: var(--deck-muted);
		font-size: 0.9rem;
	}

	.deps-list li.mine {
		border-color: var(--proof);
	}

	.deps-list b {
		color: var(--deck-ink);
	}

	.deps-note {
		color: var(--deck-faint);
		font-size: 0.78rem;
	}

	.deps-legend {
		display: flex;
		flex-wrap: wrap;
		gap: 0.6rem 1.4rem;
		color: var(--deck-muted);
		font-size: 0.78rem;
	}

	.deps-legend span {
		display: inline-flex;
		align-items: center;
		gap: 0.45rem;
	}

	.deps-legend i {
		display: inline-block;
		width: 1.6rem;
		height: 0;
		border-top: 2.5px solid #8ff0c4;
	}

	.deps-legend .lg-soft {
		border-top: 2.5px dashed #f6c96b;
	}

	.deps-legend .lg-same {
		border-top: 2.5px dotted rgba(255, 255, 255, 0.5);
	}

	.deps-legend .lg-mine {
		width: 1rem;
		height: 1rem;
		border: 1.5px solid var(--proof);
		border-radius: 0.3rem;
		background: rgba(94, 230, 168, 0.18);
	}

	/* ── status board ─────────────────────────────── */

	.status-board {
		display: grid;
		gap: 0.5rem;
	}

	.status-row {
		display: grid;
		grid-template-columns: 5.4rem minmax(0, 1fr) auto auto;
		gap: 0.9rem;
		align-items: center;
		border: 1px solid var(--deck-line);
		border-radius: 1rem;
		background: var(--deck-panel);
		padding: 0.45rem 0.9rem;
	}

	.status-mine {
		border-color: rgba(94, 230, 168, 0.4);
		background: rgba(94, 230, 168, 0.07);
	}

	.status-item {
		color: var(--deck-cyan);
		font-family: var(--mono);
		font-size: 0.82rem;
		font-weight: 800;
	}

	.status-mine .status-item {
		color: var(--proof);
	}

	.status-main {
		display: grid;
		min-width: 0;
	}

	.status-main strong {
		font-size: 0.98rem;
	}

	.status-main small {
		color: var(--deck-muted);
		font-size: 0.78rem;
	}

	.status-pr {
		color: var(--deck-muted);
		font-family: var(--mono);
		font-size: 0.78rem;
		white-space: nowrap;
	}

	.status-pill {
		display: inline-flex;
		align-items: center;
		gap: 0.3rem;
		border-radius: 999px;
		background: rgba(94, 230, 168, 0.16);
		padding: 0.28rem 0.65rem;
		color: var(--proof);
		font-size: 0.74rem;
		font-weight: 800;
		white-space: nowrap;
	}

	.status-partial {
		background: rgba(246, 201, 107, 0.14);
		color: var(--deck-amber);
	}

	/* ── stats ─────────────────────────────── */

	.stats-grid {
		display: grid;
		gap: 0.8rem;
		grid-template-columns: repeat(auto-fit, minmax(min(100%, 13rem), 1fr));
	}

	.stat-tile {
		display: grid;
		gap: 0.25rem;
		border: 1px solid var(--deck-line);
		border-radius: 1.3rem;
		background: var(--deck-panel);
		padding: 1.1rem;
	}

	.stat-tile strong {
		font-family: var(--font-display);
		font-size: clamp(2.2rem, 3.6vw, 3.2rem);
		font-weight: 900;
		letter-spacing: -0.04em;
		line-height: 1;
	}

	.stat-tile span {
		font-size: 0.92rem;
		font-weight: 700;
	}

	.stat-tile small {
		color: var(--deck-muted);
		font-size: 0.76rem;
	}

	.stat-proof {
		border-color: rgba(94, 230, 168, 0.4);
		background: rgba(94, 230, 168, 0.07);
	}

	.stat-proof strong {
		color: var(--proof);
	}

	/* ── timeline ─────────────────────────────── */

	.timeline-grid {
		display: grid;
		gap: 1rem;
		grid-template-columns: repeat(auto-fit, minmax(min(100%, 14rem), 1fr));
	}

	.tl-month h3 {
		border-bottom: 2px solid var(--deck-line);
		padding-bottom: 0.5rem;
		color: var(--deck-cyan);
		font-family: var(--font-display);
		font-size: 1.3rem;
		font-weight: 900;
	}

	.tl-month ol {
		display: grid;
		gap: 0.5rem;
		margin-top: 0.7rem;
	}

	.tl-month li {
		display: grid;
		grid-template-columns: 3rem 1fr;
		gap: 0.5rem;
		border-left: 3px solid var(--deck-violet);
		border-radius: 0 0.7rem 0.7rem 0;
		background: rgba(165, 148, 255, 0.06);
		padding: 0.45rem 0.6rem;
	}

	.tl-month li.tl-mine {
		border-left-color: var(--proof);
		background: rgba(94, 230, 168, 0.08);
	}

	.tl-date {
		color: var(--deck-muted);
		font-family: var(--mono);
		font-size: 0.72rem;
		font-weight: 800;
	}

	.tl-month strong {
		display: block;
		font-size: 0.84rem;
		line-height: 1.35;
	}

	.tl-month small {
		color: var(--deck-muted);
		font-family: var(--mono);
		font-size: 0.7rem;
	}

	/* ── contribution ─────────────────────────────── */

	.contrib-bars {
		display: grid;
		gap: 0.75rem;
		align-content: start;
	}

	.contrib-row {
		display: grid;
		grid-template-columns: 9.5rem 1fr 4.6rem;
		gap: 0.8rem;
		align-items: center;
	}

	.contrib-file {
		font-family: var(--mono);
		font-size: 0.8rem;
		font-weight: 700;
	}

	.contrib-file small {
		color: var(--deck-muted);
	}

	.contrib-track {
		overflow: hidden;
		height: 1.4rem;
		border-radius: 0.5rem;
		background: rgba(165, 148, 255, 0.28);
	}

	.contrib-fill {
		height: 100%;
		background: linear-gradient(90deg, var(--proof-deep), var(--proof));
	}

	.contrib-row strong {
		font-family: var(--mono);
		font-size: 0.78rem;
		text-align: right;
	}

	.contrib-legend {
		display: flex;
		flex-wrap: wrap;
		gap: 1rem;
		color: var(--deck-muted);
		font-size: 0.76rem;
	}

	.contrib-legend span {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
	}

	.contrib-legend i {
		width: 0.9rem;
		height: 0.9rem;
		border-radius: 0.25rem;
	}

	.cl-mine {
		background: var(--proof);
	}

	.cl-other {
		background: rgba(165, 148, 255, 0.45);
	}

	.contrib-rust {
		display: grid;
		gap: 0.6rem;
		align-content: start;
		border: 1px solid rgba(245, 165, 107, 0.3);
		border-radius: 1.3rem;
		background: rgba(245, 165, 107, 0.05);
		padding: 1.1rem;
	}

	.rust-stat {
		display: grid;
	}

	.rust-stat strong {
		color: var(--rust);
		font-family: var(--font-display);
		font-size: 1.7rem;
		font-weight: 900;
	}

	.rust-stat span,
	.contrib-rust p {
		color: var(--deck-muted);
		font-family: var(--mono);
		font-size: 0.76rem;
	}

	/* ── bootstrap ─────────────────────────────── */

	.scaffold {
		display: grid;
		gap: 0.7rem;
		align-content: start;
		border: 1px solid var(--deck-line);
		border-radius: 1.3rem;
		background: var(--deck-panel);
		padding: 1.1rem;
	}

	.scaffold-root {
		justify-self: center;
		border-radius: 0.8rem;
		background: var(--proof);
		padding: 0.45rem 0.9rem;
		color: #06261a;
		font-family: var(--mono);
		font-size: 0.82rem;
		font-weight: 800;
	}

	.scaffold-grid {
		display: grid;
		gap: 0.45rem;
		grid-template-columns: repeat(3, minmax(0, 1fr));
	}

	.scaffold-grid span {
		overflow: hidden;
		border: 1px solid rgba(94, 230, 168, 0.3);
		border-radius: 0.6rem;
		padding: 0.45rem 0.3rem;
		font-family: var(--mono);
		font-size: 0.72rem;
		text-align: center;
		text-overflow: ellipsis;
		white-space: nowrap;
	}

	.scaffold p {
		color: var(--deck-muted);
		font-size: 0.82rem;
	}

	.branch-layout {
		display: grid;
		gap: 1.2rem;
	}

	.branch-flow {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 1rem;
		border: 1px solid var(--deck-line);
		border-radius: 1.4rem;
		background: var(--deck-panel);
		padding: 1.2rem;
	}

	.branch-col {
		display: grid;
		gap: 0.4rem;
	}

	.branch-pill {
		border: 1px solid rgba(94, 230, 168, 0.35);
		border-radius: 999px;
		padding: 0.3rem 0.8rem;
		font-family: var(--mono);
		font-size: 0.76rem;
	}

	.branch-pill:last-child {
		border-color: rgba(165, 148, 255, 0.35);
		color: var(--deck-violet);
	}

	:global(.branch-arrow) {
		color: var(--deck-muted);
	}

	.branch-hub {
		display: grid;
		border-radius: 1rem;
		background: rgba(94, 230, 168, 0.16);
		padding: 0.9rem 1.2rem;
		color: var(--proof);
		font-family: var(--mono);
		font-size: 1.1rem;
		font-weight: 800;
	}

	.branch-dev {
		background: rgba(111, 229, 236, 0.16);
		color: var(--deck-cyan);
	}

	.branch-dev small {
		font-size: 0.7rem;
	}

	.checklist {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.5rem;
	}

	.checklist h3 {
		width: 100%;
	}

	.checklist span {
		display: inline-flex;
		align-items: center;
		gap: 0.35rem;
		border-radius: 999px;
		background: rgba(94, 230, 168, 0.1);
		padding: 0.4rem 0.8rem;
		color: var(--proof);
		font-size: 0.84rem;
		font-weight: 700;
	}

	/* ── quorum playground ─────────────────────────────── */

	.preset-row {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
	}

	.preset-row button,
	.rule-toggle button,
	.wcert-buttons button {
		border: 1px solid var(--deck-line);
		border-radius: 999px;
		background: rgba(255, 255, 255, 0.05);
		padding: 0.45rem 0.85rem;
		color: var(--deck-ink);
		font-size: 0.8rem;
		font-weight: 700;
		transition:
			background 180ms ease,
			border-color 180ms ease;
	}

	.preset-row button:hover,
	.wcert-buttons button:hover {
		border-color: var(--proof);
		background: rgba(94, 230, 168, 0.12);
	}

	.quorum-panel,
	.quorum-result {
		display: grid;
		gap: 0.9rem;
		align-content: start;
		border: 1px solid var(--deck-line);
		border-radius: 1.4rem;
		background: var(--deck-panel);
		padding: 1.1rem;
	}

	.rule-toggle {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
	}

	.rule-toggle button.active {
		border-color: var(--proof);
		background: var(--proof);
		color: #06261a;
	}

	.matrix {
		display: grid;
		grid-template-columns: 4.2rem repeat(4, minmax(0, 1fr));
		gap: 0.45rem;
		align-items: center;
	}

	.matrix-corner {
		color: var(--deck-muted);
		font-family: var(--mono);
		font-size: 0.72rem;
	}

	.matrix-head {
		display: grid;
		justify-items: center;
		gap: 0.2rem;
		border-radius: 0.8rem;
		padding: 0.35rem 0;
		transition: background 200ms ease;
	}

	.matrix-head.in-overlap {
		background: rgba(94, 230, 168, 0.14);
	}

	.v-dot {
		display: grid;
		width: var(--v-size);
		height: var(--v-size);
		place-items: center;
		border-radius: 50%;
		background: linear-gradient(135deg, #e8f7ef, #b8d8c8);
		color: #0e1412;
		font-weight: 900;
	}

	.matrix-head small {
		color: var(--deck-muted);
		font-family: var(--mono);
		font-size: 0.74rem;
		font-weight: 800;
	}

	.matrix-label {
		font-family: var(--mono);
		font-size: 0.82rem;
		font-weight: 800;
	}

	.label-q1 {
		color: var(--deck-cyan);
	}

	.label-q2 {
		color: var(--deck-violet);
	}

	.label-faulty {
		color: var(--deck-rose);
	}

	.cell {
		height: 2.4rem;
		border: 1px dashed rgba(255, 255, 255, 0.2);
		border-radius: 0.7rem;
		color: var(--deck-faint);
		font-weight: 900;
		transition:
			background 160ms ease,
			transform 160ms ease;
	}

	.cell:hover {
		transform: translateY(-1px);
		border-color: rgba(255, 255, 255, 0.45);
	}

	.cell-q1.on {
		border: 1px solid var(--deck-cyan);
		background: rgba(111, 229, 236, 0.22);
		color: var(--deck-cyan);
	}

	.cell-q2.on {
		border: 1px solid var(--deck-violet);
		background: rgba(165, 148, 255, 0.22);
		color: var(--deck-violet);
	}

	.cell-faulty.on {
		border: 1px solid var(--deck-rose);
		background: rgba(251, 113, 133, 0.22);
		color: var(--deck-rose);
	}

	.matrix-hint {
		color: var(--deck-faint);
		font-size: 0.76rem;
	}

	.q-bar-block {
		display: grid;
		gap: 0.4rem;
	}

	.q-bar-head {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
		gap: 0.3rem 0.8rem;
		font-family: var(--mono);
		font-size: 0.8rem;
	}

	.q-q1 {
		color: var(--deck-cyan);
	}

	.q-q2 {
		color: var(--deck-violet);
	}

	.q-ok {
		color: var(--proof);
	}

	.q-bad {
		color: var(--deck-rose);
	}

	.q-bar {
		position: relative;
		display: flex;
		height: 1.9rem;
		border-radius: 0.6rem;
		background: rgba(255, 255, 255, 0.06);
	}

	.q-seg {
		display: grid;
		place-items: center;
		border-right: 2px solid var(--deck-bg);
		color: #0e1412;
		font-size: 0.75rem;
		font-weight: 900;
		transition: width 300ms ease;
	}

	.q-seg:first-child {
		border-radius: 0.6rem 0 0 0.6rem;
	}

	.q-seg-q1 {
		background: var(--deck-cyan);
	}

	.q-seg-q2 {
		background: var(--deck-violet);
	}

	.q-seg-faulty {
		background: repeating-linear-gradient(
			45deg,
			var(--deck-rose),
			var(--deck-rose) 6px,
			#c2415a 6px,
			#c2415a 12px
		);
	}

	.q-threshold {
		position: absolute;
		top: -0.3rem;
		bottom: -0.3rem;
		width: 2px;
		background: var(--deck-amber);
		transition: left 300ms ease;
	}

	.overlap-box {
		display: grid;
		gap: 0.2rem;
		border: 1px solid rgba(94, 230, 168, 0.35);
		border-radius: 1rem;
		background: rgba(94, 230, 168, 0.07);
		padding: 0.8rem 1rem;
	}

	.overlap-box span {
		color: var(--deck-muted);
		font-size: 0.68rem;
		font-weight: 900;
		letter-spacing: 0.16em;
		text-transform: uppercase;
	}

	.overlap-box strong {
		color: var(--proof);
		font-family: var(--mono);
		font-size: 1.4rem;
	}

	.overlap-box small {
		color: var(--deck-muted);
		font-size: 0.78rem;
	}

	.verdict {
		border-radius: 1rem;
		padding: 0.8rem 1rem;
		font-size: 0.92rem;
		font-weight: 700;
		line-height: 1.45;
	}

	.verdict-safe {
		background: rgba(94, 230, 168, 0.16);
		color: var(--proof);
	}

	.verdict-danger {
		background: rgba(251, 113, 133, 0.14);
		color: var(--deck-rose);
	}

	.verdict-neutral {
		background: rgba(255, 255, 255, 0.06);
		color: var(--deck-muted);
	}

	/* ── boundary ─────────────────────────────── */

	.boundary-visual {
		display: grid;
		gap: 1rem;
		justify-items: center;
		align-content: start;
		border: 1px solid var(--deck-line);
		border-radius: 1.4rem;
		background: var(--deck-panel);
		padding: 1.3rem;
	}

	.boundary-cap {
		color: var(--deck-muted);
		font-size: 0.86rem;
	}

	.nine-grid {
		display: grid;
		grid-template-columns: repeat(3, 3.2rem);
		gap: 0.5rem;
	}

	.nine-grid span {
		display: grid;
		height: 3.2rem;
		place-items: center;
		border: 1px dashed rgba(255, 255, 255, 0.25);
		border-radius: 50%;
		font-weight: 900;
	}

	.nine-grid span.signed {
		border: 0;
		background: var(--deck-cyan);
		color: #0e1412;
	}

	.boundary-eq {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: center;
		gap: 0.6rem;
		font-family: var(--mono);
		font-size: clamp(0.95rem, 1.6vw, 1.25rem);
		font-weight: 800;
	}

	.boundary-eq b {
		color: var(--deck-amber);
		font-size: 1.6rem;
	}

	.mutation-card {
		border: 1px solid rgba(246, 201, 107, 0.35);
		border-radius: 1.1rem;
		background: rgba(246, 201, 107, 0.06);
		padding: 1rem;
	}

	.mutation-card h3 {
		color: var(--deck-amber);
	}

	.mutation-card p {
		font-size: 0.9rem;
		line-height: 1.55;
	}

	.mutation-card small {
		color: var(--deck-violet);
		font-size: 0.76rem;
	}

	/* ── WCert ─────────────────────────────── */

	.wcert-play {
		display: grid;
		gap: 0.9rem;
		align-content: start;
	}

	.wcert-buttons {
		display: flex;
		flex-wrap: wrap;
		gap: 0.45rem;
	}

	.wcert-buttons button {
		font-family: var(--mono);
	}

	.wcert-buttons small {
		color: var(--deck-muted);
	}

	.wcert-buttons .wcert-reset {
		border-color: rgba(251, 113, 133, 0.4);
		color: var(--deck-rose);
	}

	.wcert-state {
		display: grid;
		gap: 0.4rem;
		border: 1px solid rgba(94, 230, 168, 0.3);
		border-radius: 1.1rem;
		background: rgba(0, 0, 0, 0.25);
		padding: 0.9rem 1rem;
	}

	.wcert-state div {
		display: grid;
		grid-template-columns: 6.5rem 1fr;
		gap: 0.6rem;
		font-family: var(--mono);
		font-size: 0.84rem;
	}

	.wcert-state span {
		color: var(--deck-muted);
	}

	.wcert-log {
		display: grid;
		gap: 0.3rem;
		min-height: 6rem;
	}

	.wcert-log li {
		border-left: 3px solid var(--proof);
		padding-left: 0.6rem;
		font-family: var(--mono);
		font-size: 0.78rem;
		animation: logIn 300ms ease both;
	}

	.wcert-log li.dup {
		border-color: var(--deck-amber);
		color: var(--deck-amber);
	}

	/* ── mapping tables ─────────────────────────────── */

	.map-table {
		display: grid;
		overflow: hidden;
		border: 1px solid var(--deck-line);
		border-radius: 1.2rem;
	}

	.map-head,
	.map-row {
		display: grid;
		grid-template-columns: 1.2fr 1fr 0.9fr;
		gap: 0.8rem;
		align-items: center;
		padding: 0.65rem 1rem;
	}

	.map-head {
		background: rgba(255, 255, 255, 0.06);
		color: var(--deck-muted);
		font-size: 0.66rem;
		font-weight: 900;
		letter-spacing: 0.16em;
		text-transform: uppercase;
	}

	.map-row {
		border-top: 1px solid var(--deck-line);
		font-size: 0.84rem;
	}

	.map-row > * {
		min-width: 0;
		overflow-wrap: anywhere;
	}

	.map-lean {
		color: var(--proof);
		font-family: var(--mono);
	}

	.map-rust {
		color: var(--rust);
		font-family: var(--mono);
	}

	.map-row .map-note {
		color: var(--deck-muted);
		font-family: var(--mono);
		font-size: 0.76rem;
	}

	.map-table.compact .map-row {
		font-size: 0.76rem;
	}

	.map-caveat {
		border-top: 1px solid var(--deck-line);
		padding: 0.7rem 1rem;
		color: var(--deck-amber);
		font-size: 0.78rem;
		line-height: 1.5;
	}

	/* ── KR4 ladder & proof ─────────────────────────────── */

	.ladder {
		display: grid;
		gap: 0.55rem;
	}

	.ladder li {
		display: grid;
		grid-template-columns: 2.4rem 1fr auto;
		gap: 0.9rem;
		align-items: center;
		margin-left: calc(var(--rung) * 1.6rem);
		border: 1px solid var(--deck-line);
		border-radius: 1rem;
		background: linear-gradient(
			90deg,
			rgba(94, 230, 168, calc(0.04 + var(--rung) * 0.035)),
			rgba(255, 255, 255, 0.02)
		);
		padding: 0.7rem 0.9rem;
	}

	.rung-num {
		display: grid;
		width: 2.2rem;
		height: 2.2rem;
		place-items: center;
		border-radius: 50%;
		background: rgba(94, 230, 168, 0.2);
		color: var(--proof);
		font-weight: 900;
	}

	.ladder strong {
		font-size: 1rem;
	}

	.ladder p {
		color: var(--deck-muted);
		font-size: 0.88rem;
		line-height: 1.45;
	}

	.ladder code {
		color: var(--proof);
		font-family: var(--mono);
		font-size: 0.78rem;
	}

	.proof-steps {
		display: grid;
		gap: 0.6rem;
		counter-reset: step;
	}

	.proof-steps li {
		position: relative;
		display: grid;
		grid-template-columns: 2.6rem 1fr auto;
		gap: 0.9rem;
		align-items: center;
		border: 1px solid var(--deck-line);
		border-radius: 1.1rem;
		background: var(--deck-panel);
		padding: 0.8rem 1rem;
	}

	.proof-steps li:last-child {
		border-color: rgba(94, 230, 168, 0.5);
		background: rgba(94, 230, 168, 0.1);
	}

	.proof-num {
		display: grid;
		width: 2.4rem;
		height: 2.4rem;
		place-items: center;
		border-radius: 0.8rem;
		background: var(--proof);
		color: #06261a;
		font-weight: 900;
	}

	.proof-steps strong {
		font-size: 1rem;
	}

	.proof-steps p {
		color: var(--deck-muted);
		font-size: 0.9rem;
		line-height: 1.5;
	}

	.proof-tag {
		border-radius: 999px;
		background: rgba(111, 229, 236, 0.12);
		padding: 0.25rem 0.6rem;
		color: var(--deck-cyan);
		font-family: var(--mono);
		font-size: 0.74rem;
		font-style: normal;
		font-weight: 800;
	}

	.assume-grid,
	.caveat-grid {
		display: grid;
		gap: 0.8rem;
		grid-template-columns: repeat(auto-fit, minmax(min(100%, 17rem), 1fr));
	}

	.assume-card,
	.caveat-card {
		display: grid;
		gap: 0.5rem;
		align-content: start;
		border: 1px solid var(--deck-line);
		border-radius: 1.2rem;
		background: var(--deck-panel);
		padding: 1rem;
	}

	.assume-card h3,
	.caveat-card h3 {
		font-size: 1.02rem;
		font-weight: 800;
	}

	.assume-card p,
	.caveat-card p {
		color: var(--deck-muted);
		font-size: 0.88rem;
		line-height: 1.5;
	}

	.assume-card code {
		overflow-wrap: anywhere;
		border-radius: 0.6rem;
		background: rgba(0, 0, 0, 0.3);
		padding: 0.45rem 0.6rem;
		color: var(--proof);
		font-family: var(--mono);
		font-size: 0.74rem;
	}

	.caveat-card {
		color: var(--deck-cyan);
	}

	.caveat-card h3 {
		color: var(--deck-ink);
	}

	.caveat-eng {
		color: var(--deck-amber);
	}

	/* ── Issue 06 ─────────────────────────────── */

	.before-after {
		display: grid;
		gap: 1rem;
		align-items: center;
	}

	.ba-card {
		border: 1px solid var(--deck-line);
		border-radius: 1.4rem;
		padding: 1.2rem;
	}

	.ba-card h3 {
		margin-bottom: 0.7rem;
		font-family: var(--font-display);
		font-size: 1.5rem;
		font-weight: 900;
	}

	.ba-card ul {
		display: grid;
		gap: 0.55rem;
	}

	.ba-card li {
		font-size: 0.96rem;
		line-height: 1.5;
	}

	.ba-before {
		background: rgba(251, 113, 133, 0.06);
	}

	.ba-before h3 {
		color: var(--deck-rose);
	}

	.ba-after {
		border-color: rgba(94, 230, 168, 0.4);
		background: rgba(94, 230, 168, 0.07);
	}

	.ba-after h3,
	.ba-after b {
		color: var(--proof);
	}

	:global(.ba-arrow) {
		justify-self: center;
		color: var(--proof);
	}

	.commit-list {
		display: grid;
		gap: 0.4rem;
		align-content: start;
	}

	.commit-list li {
		display: grid;
		grid-template-columns: 5.6rem 1fr;
		gap: 0.6rem;
		border-bottom: 1px solid var(--deck-line);
		padding-bottom: 0.4rem;
		font-size: 0.86rem;
	}

	.commit-list code {
		color: var(--rust);
		font-family: var(--mono);
		font-size: 0.78rem;
	}

	.r06-side {
		display: grid;
		gap: 0.9rem;
		align-content: start;
	}

	.verify-box {
		display: grid;
		gap: 0.4rem;
		border: 1px solid rgba(94, 230, 168, 0.35);
		border-radius: 1.2rem;
		background: rgba(94, 230, 168, 0.06);
		padding: 1rem;
	}

	.verify-box span {
		display: flex;
		align-items: start;
		gap: 0.4rem;
		color: var(--proof);
		font-size: 0.82rem;
	}

	.gap-table {
		display: grid;
		gap: 0.4rem;
	}

	.gap-row {
		display: grid;
		grid-template-columns: 1.6rem 1fr auto;
		gap: 0.6rem;
		align-items: center;
		border: 1px solid rgba(246, 201, 107, 0.35);
		border-radius: 0.9rem;
		padding: 0.55rem 0.75rem;
	}

	.gap-row span {
		color: var(--deck-muted);
		font-family: var(--mono);
		font-size: 0.78rem;
	}

	.gap-row p {
		font-size: 0.84rem;
	}

	.gap-row strong {
		color: var(--deck-amber);
		font-size: 0.74rem;
		text-align: right;
	}

	.gap-row.gap-done {
		border-color: rgba(94, 230, 168, 0.35);
	}

	.gap-row.gap-done strong {
		color: var(--proof);
	}

	/* ── integration ─────────────────────────────── */

	.merge-visual {
		display: grid;
		gap: 0.8rem;
		border: 1px solid var(--deck-line);
		border-radius: 1.4rem;
		background: var(--deck-panel);
		padding: 1.2rem;
	}

	.mv-lane {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.35rem;
	}

	.mv-lane span {
		min-width: 4.5rem;
		font-family: var(--mono);
		font-size: 0.9rem;
		font-weight: 800;
	}

	.mv-lane i {
		border-radius: 999px;
		background: rgba(94, 230, 168, 0.16);
		padding: 0.2rem 0.5rem;
		color: var(--proof);
		font-family: var(--mono);
		font-size: 0.72rem;
		font-style: normal;
	}

	.mv-lean span {
		color: var(--proof);
	}

	.mv-dev span {
		color: var(--deck-cyan);
	}

	.mv-dev i {
		background: rgba(111, 229, 236, 0.14);
		color: var(--deck-cyan);
	}

	.mv-merge {
		justify-self: center;
		border-radius: 1rem;
		background: linear-gradient(135deg, var(--proof), var(--deck-cyan));
		padding: 0.6rem 1.4rem;
		color: #06261a;
		font-family: var(--mono);
		font-size: 1.2rem;
		font-weight: 900;
	}

	/* ── team ─────────────────────────────── */

	.team-card {
		display: grid;
		gap: 0.8rem;
		align-content: start;
		border: 1px solid rgba(165, 148, 255, 0.3);
		border-radius: 1.4rem;
		background: rgba(165, 148, 255, 0.05);
		padding: 1.2rem;
	}

	.team-who {
		display: grid;
	}

	.team-who strong {
		font-family: var(--font-display);
		font-size: 1.35rem;
		font-weight: 900;
	}

	.team-who small {
		color: var(--deck-violet);
		font-size: 0.8rem;
		font-weight: 700;
	}

	.team-card p {
		color: var(--deck-muted);
		font-size: 0.94rem;
		line-height: 1.55;
	}

	.thm-tags,
	.mut-grid {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
	}

	.thm-tags code,
	.mut-grid code {
		border-radius: 0.5rem;
		background: rgba(0, 0, 0, 0.3);
		padding: 0.25rem 0.5rem;
		color: var(--proof);
		font-family: var(--mono);
		font-size: 0.74rem;
	}

	.mut-grid code {
		color: var(--deck-rose);
	}

	.mut-box {
		display: grid;
		gap: 0.7rem;
		align-content: start;
		border: 1px solid var(--deck-line);
		border-radius: 1.3rem;
		background: var(--deck-panel);
		padding: 1rem;
	}

	.mut-box small {
		color: var(--deck-muted);
		font-size: 0.78rem;
	}

	.pipeline {
		display: grid;
		gap: 0.5rem;
		align-items: stretch;
	}

	.pipe-step {
		display: grid;
		gap: 0.3rem;
		justify-items: start;
		border: 1px solid rgba(165, 148, 255, 0.3);
		border-radius: 1.1rem;
		background: rgba(165, 148, 255, 0.06);
		padding: 0.9rem;
		color: var(--deck-violet);
	}

	.pipe-step strong {
		color: var(--deck-ink);
		font-size: 0.98rem;
	}

	.pipe-step small {
		color: var(--deck-muted);
		font-size: 0.78rem;
		line-height: 1.4;
	}

	.pipe-final {
		border-color: rgba(94, 230, 168, 0.5);
		background: rgba(94, 230, 168, 0.1);
		color: var(--proof);
	}

	.pipe-final strong {
		color: var(--proof);
	}

	.pipe-arrow {
		display: grid;
		place-items: center;
		color: var(--deck-muted);
		rotate: 90deg;
	}

	.ci-band {
		border: 1px solid var(--deck-line);
		border-radius: 1.2rem;
		background: rgba(0, 0, 0, 0.22);
		padding: 0.9rem 1rem;
	}

	.ci-band ol {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
	}

	.ci-band li {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
		border-radius: 999px;
		background: rgba(255, 255, 255, 0.05);
		padding: 0.3rem 0.7rem 0.3rem 0.3rem;
		font-family: var(--mono);
		font-size: 0.74rem;
	}

	.ci-band li span {
		display: grid;
		width: 1.3rem;
		height: 1.3rem;
		place-items: center;
		border-radius: 50%;
		background: var(--proof);
		color: #06261a;
		font-size: 0.66rem;
		font-weight: 900;
	}

	.tau-steps {
		display: grid;
		gap: 0.55rem;
		align-content: start;
	}

	.tau-step {
		display: grid;
		gap: 0.25rem;
		border-left: 3px solid var(--deck-violet);
		border-radius: 0 1rem 1rem 0;
		background: rgba(165, 148, 255, 0.06);
		padding: 0.7rem 0.9rem;
	}

	.tau-step span {
		color: var(--deck-violet);
		font-size: 0.7rem;
		font-weight: 900;
		letter-spacing: 0.14em;
		text-transform: uppercase;
	}

	.tau-step code {
		overflow-wrap: anywhere;
		font-family: var(--mono);
		font-size: 0.84rem;
	}

	.tau-step small {
		color: var(--deck-muted);
		font-size: 0.8rem;
	}

	.tau-old {
		border-left-color: var(--deck-amber);
		background: rgba(246, 201, 107, 0.06);
	}

	.tau-old span {
		color: var(--deck-amber);
	}

	.tau-new {
		border-left-color: var(--proof);
		background: rgba(94, 230, 168, 0.08);
	}

	.slash-track {
		display: grid;
		gap: 0.55rem;
	}

	.slash-track li {
		display: grid;
		grid-template-columns: 4.6rem 11rem 1fr;
		gap: 0.9rem;
		align-items: center;
		border: 1px solid rgba(165, 148, 255, 0.28);
		border-radius: 1rem;
		background: rgba(165, 148, 255, 0.05);
		padding: 0.7rem 0.9rem;
	}

	.slash-pr {
		display: grid;
		color: var(--deck-violet);
		font-family: var(--mono);
		font-size: 0.95rem;
		font-weight: 800;
	}

	.slash-pr small {
		color: var(--deck-muted);
		font-size: 0.7rem;
	}

	.slash-track code {
		overflow-wrap: anywhere;
		color: var(--proof);
		font-family: var(--mono);
		font-size: 0.8rem;
	}

	.slash-track p {
		font-size: 0.9rem;
		line-height: 1.45;
	}

	/* ── next ─────────────────────────────── */

	.next-grid {
		display: grid;
		gap: 1rem;
		grid-template-columns: repeat(auto-fit, minmax(min(100%, 17rem), 1fr));
	}

	.next-col {
		border: 1px solid var(--deck-line);
		border-top: 4px solid
			color-mix(in srgb, var(--proof) calc(100% - var(--next) * 35%), var(--deck-violet));
		border-radius: 1.3rem;
		background: var(--deck-panel);
		padding: 1.1rem;
	}

	.next-col h3 {
		margin-bottom: 0.7rem;
		font-family: var(--font-display);
		font-size: 1.3rem;
		font-weight: 900;
	}

	.next-col ul {
		display: grid;
		gap: 0.55rem;
	}

	.next-col li {
		position: relative;
		padding-left: 1.1rem;
		color: var(--deck-muted);
		font-size: 0.9rem;
		line-height: 1.5;
	}

	.next-col li::before {
		content: "›";
		position: absolute;
		left: 0;
		color: var(--proof);
		font-weight: 900;
	}

	/* ── responsive ─────────────────────────────── */

	@media (min-width: 1000px) {
		.thm-layout {
			grid-template-columns: minmax(0, 0.85fr) minmax(0, 1.15fr);
		}

		.why-grid {
			grid-template-columns: repeat(3, minmax(0, 1fr));
		}

		.lean60-grid,
		.boot-layout,
		.quorum-layout,
		.boundary-layout,
		.team-two,
		.tau-layout {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}

		.plan-grid {
			grid-template-columns: minmax(0, 1.15fr) minmax(0, 0.85fr);
		}

		.r06-layout,
		.integrate-layout,
		.mapping-layout {
			grid-template-columns: minmax(0, 1fr) minmax(0, 1.1fr);
		}

		.contrib-layout {
			grid-template-columns: minmax(0, 1.5fr) minmax(0, 0.7fr);
		}

		.before-after {
			grid-template-columns: 1fr auto 1fr;
		}

		.pipeline {
			grid-template-columns: repeat(4, minmax(0, 1fr) auto) minmax(0, 1fr);
		}

		.pipe-arrow {
			rotate: 0deg;
		}
	}

	@media (max-width: 999px) {
		:global(.ba-arrow) {
			rotate: 90deg;
		}
	}

	@media (max-width: 700px) {
		.deck {
			height: 84svh;
			min-height: 34rem;
			border-radius: 1.4rem;
		}

		.slide {
			padding: 1.4rem 1rem 6rem;
		}

		.cover-turnstile {
			right: -2rem;
			opacity: 0.6;
		}

		.cover-mark {
			display: none;
		}

		.deps-svg {
			display: none;
		}

		.deps-list {
			display: grid;
		}

		.status-row {
			grid-template-columns: 1fr auto;
			gap: 0.35rem 0.6rem;
		}

		.status-main {
			grid-column: 1 / -1;
			grid-row: 2;
		}

		.status-pr {
			display: none;
		}

		.contrib-row {
			grid-template-columns: 1fr 4.2rem;
		}

		.contrib-file {
			grid-column: 1 / -1;
		}

		.map-head {
			display: none;
		}

		.map-row {
			grid-template-columns: 1fr;
			gap: 0.2rem;
		}

		.ladder li {
			grid-template-columns: 2.2rem 1fr;
			margin-left: 0;
		}

		.ladder code,
		.proof-tag {
			grid-column: 2;
			justify-self: start;
		}

		.proof-steps li {
			grid-template-columns: 2.4rem 1fr;
		}

		.slash-track li {
			grid-template-columns: 1fr;
			gap: 0.3rem;
		}

		.matrix {
			grid-template-columns: 3.4rem repeat(4, minmax(0, 1fr));
			gap: 0.3rem;
		}

		.deck-controls {
			right: 0.6rem;
			bottom: 0.6rem;
			left: 0.6rem;
			gap: 0.5rem;
		}

		.deck-part {
			display: none;
		}

		.gap-row {
			grid-template-columns: 1.4rem 1fr;
		}

		.gap-row strong {
			grid-column: 2;
			text-align: left;
		}
	}

	@keyframes turnstileFloat {
		50% {
			translate: 0 -50%;
			rotate: -3deg;
		}
	}

	@keyframes logIn {
		from {
			opacity: 0;
			transform: translateX(-8px);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.deck-track,
		.cover-turnstile,
		.wcert-log li,
		.q-seg,
		.q-threshold {
			animation: none;
			transition-duration: 1ms;
		}
	}
</style>
