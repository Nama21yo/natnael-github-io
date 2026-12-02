<script lang="ts">
	import { onMount } from "svelte";
	import { base } from "$app/paths";
	import Icon from "@iconify/svelte";
	import { profile } from "$lib/data/portfolio";

	/* ───────────────────────── types ───────────────────────── */

	type Owner = "mine" | "shared";

	type Lang = "lean" | "rust" | "config";

	type CodeBlock = {
		lang: Lang;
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
		cards: CodeBlock[];
		note?: string;
	};

	type Slide = {
		id: string;
		short: string;
		part: string;
		theorem?: TheoremData;
	};

	/* ───────────── links: [c#N] [ci#N] [f#N] [fi#N] [cc:sha] [fc:sha] ───────────── */

	const CORDIAL = "https://github.com/iCog-Labs-Dev/cordial-f1r3node";
	const NODE = "https://github.com/F1R3FLY-io/f1r3node-rust";

	type Segment = { text: string; href?: string };

	function parseRefs(text: string): Segment[] {
		const out: Segment[] = [];
		const pattern = /\[(c|ci|f|fi)#(\d+)\]|\[(cc|fc):([0-9a-f]+)\]/g;
		let last = 0;
		for (const match of text.matchAll(pattern)) {
			const at = match.index ?? 0;
			if (at > last) out.push({ text: text.slice(last, at) });
			if (match[1]) {
				const repo = match[1].startsWith("c") ? CORDIAL : NODE;
				const kind = match[1].endsWith("i") ? "issues" : "pull";
				out.push({ text: `#${match[2]}`, href: `${repo}/${kind}/${match[2]}` });
			} else {
				const repo = match[3] === "cc" ? CORDIAL : NODE;
				out.push({ text: match[4], href: `${repo}/commit/${match[4]}` });
			}
			last = at + match[0].length;
		}
		if (last < text.length) out.push({ text: text.slice(last) });
		return out;
	}

	/* ───────────────────── sections ───────────────────── */

	const P0 = "What I set out to do";
	const P1 = "Proving the consensus rules in Lean";
	const P2 = "Making the Rust core match the proofs";
	const P3 = "Making the node host any consensus protocol";
	const P4 = "Plugging Cordial in (local prototype)";
	const P5 = "Other node fixes";
	const P6 = "Status and next steps";

	const sectionInfo: Record<string, { why: string; summary: string; state: string }> = {
		[P1]: {
			why: "A test checks a few runs. A Lean proof checks every possible run. So I started by proving the voting rules that the Rust code depends on.",
			summary: "Prove that the voting rules hold in every case, not only in tests.",
			state: "Merged · [c#203] [c#204] [c#229]"
		},
		[P2]: {
			why: "The proofs describe what the Rust checks must do. A map from each lemma to its Rust function showed a problem: Rust computed the quorum evidence and then returned only true or false.",
			summary: "Make each Rust vote decision return the evidence behind it.",
			state: "Merged · [c#249] [c#252]"
		},
		[P3]: {
			why: "After the proofs and the Rust changes, the next problem was the node. f1r3node-rust could run only CBC Casper, so the node had no interface for a second protocol such as Cordial.",
			summary: "Move Casper behind a common adapter interface, so a second protocol can plug in.",
			state: "Open · [f#651]"
		},
		[P4]: {
			why: "The new runtime has an interface for a second protocol. I built a Cordial adapter on my machine to test that interface with a real protocol.",
			summary: "Run Cordial through that interface, executing contracts only after ordering.",
			state: "Local only · issue [fi#625]"
		},
		[P5]: {
			why: "These fixes are not part of the Cordial work, but they change the same node: its memory use, its fork recovery and its continuous integration (CI).",
			summary:
				"Fixes to memory use, fork recovery, continuous integration (CI) and consensus parameters.",
			state: "Merged [f#63] [f#949] [f#1123] [f#1212]"
		},
		[P6]: {
			why: "This section separates what is merged, what is open, and what exists only on my machine. It also states what the proofs do not cover.",
			summary: "What is merged, open and local, the limits of the proofs, and what comes next.",
			state: "As of 2026-12-02"
		}
	};

	/* ───────────────────── Lean: theorem slides ───────────────────── */

	const kr3Threshold: TheoremData = {
		kicker: "Lean · KR3 weighted quorums",
		title: "A quorum needs over 2/3 of the stake,",
		em: "and Lean checks the Rust test.",
		owner: "mine",
		credit: "Weights.lean · [c#204] → [c#217] · merged 08-21",
		points: [
			"Each validator (a node that votes) has a weight: its stake. A quorum is a set of validators whose total weight is more than 2/3 of all weight.",
			"Rust checks this with whole numbers: 3 × support > 2 × total. Example: A = 40, B = 30, C = 20, D = 10, so the total is 100. The set {A, B} has 70, and 3 × 70 = 210 > 200, so {A, B} is a quorum.",
			"The theorem strict_two_thirds_iff_openTheta proves that the Lean definition and this Rust inequality give the same answer."
		],
		cards: [
			{
				lang: "lean",
				label: "strict_two_thirds_iff_openTheta",
				file: "lean/LeanVerification/Weights.lean",
				code: `abbrev wt (w : Validator → ℕ) (S : Finset Validator) : ℕ :=
  ∑ p ∈ S, w p
abbrev OpenTheta w p q S : Prop :=
  q * wt w S > p * totalWeight w        -- wt(S) > (p/q)·W

theorem strict_two_thirds_iff_openTheta (w) (S) :
    wt w S * 3 > totalWeight w * 2 ↔ OpenTheta w 2 3 S`,
				gloss:
					"The general rule “weight above p/q of the total”, with p/q = 2/3, equals the Rust inequality."
			},
			{
				lang: "rust",
				label: "strict_two_thirds",
				file: "crates/cordial-miners-core/src/consensus/cordiality.rs:655",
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
					"The same multiplication. If a multiplication overflows, the function returns false, so an overflow cannot create a quorum."
			}
		]
	};

	const kr3Overlap: TheoremData = {
		kicker: "Lean · KR3 weighted quorums",
		title: "I proved the overlap for any weights,",
		em: "not only for this example.",
		owner: "mine",
		credit: "Weights.lean · [c#204]",
		points: [
			"weighted_overlap: if set A holds more than p₁/q of the weight and set B holds more than p₂/q, then A ∩ B holds more than (p₁ + p₂ − q)/q.",
			"For two 2/3 quorums, the bound is 2/3 + 2/3 − 1 = 1/3. So any two quorums share more than 1/3 of the weight.",
			"honest_triple_intersection: if the honest validators H also hold more than 2/3, then A ∩ B ∩ H is never empty."
		],
		cards: [
			{
				lang: "lean",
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
				gloss: "Both results hold for every assignment of natural-number weights."
			}
		],
		note: "Why it matters: an honest validator never votes for two conflicting blocks. So two conflicting blocks cannot both reach a quorum."
	};

	const kr4Theorem: TheoremData = {
		kicker: "Lean · KR4 final-leader safety",
		title: "No wave can have",
		em: "two different final leaders.",
		owner: "mine",
		credit: "Finality.lean · [c#229] · +1,077 / −5 · merged 09-01",
		points: [
			"Assume honest validators hold more than 2/3 of the stake, and none of them equivocates (creates two conflicting blocks).",
			"Then two blocks that are both final leaders of the same wave are the same block. So two nodes can never finalize different leaders for one wave.",
			"Every assumption is an explicit argument of the theorem. The next slides sketch the proof and list the assumptions."
		],
		cards: [
			{
				lang: "lean",
				label: "no_conflicting_finals",
				file: "lean/LeanVerification/Finality.lean:137",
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
				gloss: "The last three lines say it: two final leaders of one wave are equal."
			}
		]
	};

	const kr4Mono: TheoremData = {
		kicker: "Lean · KR4 finality monotonicity",
		title: "Once a leader is final,",
		em: "it stays final.",
		owner: "mine",
		credit: "Ordering.lean · [c#229]",
		points: [
			"SubBlocklace B B′ means every block of B is also in B′, unchanged. This definition states what “the blocklace grew” means.",
			"I proved that observation, approval, ratification and super-ratification all survive this growth.",
			"So a leader that is final in B is still final in any larger B′. Adding blocks never undoes finality."
		],
		cards: [
			{
				lang: "lean",
				label: "FinalLeader_of_subBlocklace",
				file: "lean/LeanVerification/Ordering.lean:38 · :258",
				code: `def SubBlocklace (B B' : Blocklace) : Prop :=
  ∀ b blk, B.lookup b = some blk → B'.lookup b = some blk

theorem FinalLeader_of_subBlocklace
    (bonds : NodeId → ℕ) (validators : Finset NodeId)
    (B B' : Blocklace) (hV : ValidBlocklace B) (hV' : ValidBlocklace B')
    (wave wavelength : ℕ) (sel : ℕ → Option NodeId)
    (hsub : SubBlocklace B B') (b : BlockId)
    (hfin : FinalLeader bonds validators B hV wave wavelength sel b) :
    FinalLeader bonds validators B' hV' wave wavelength sel b`,
				gloss: "If B grows into B′, a leader that is final in B is still final in B′."
			}
		]
	};

	/* ───────────────────── Rust core ───────────────────── */

	const r06Cert: TheoremData = {
		kicker: "Rust core · Issue 06",
		title: "Each decision",
		em: "now returns its evidence.",
		owner: "mine",
		credit: "[c#249] · +1,421 / −286 · merged 09-27",
		points: [
			"Before: the Rust functions worked out which validators formed a quorum, and with how much stake. Then they returned only a bool.",
			"Now the checks for the two voting rounds (ratification and super-ratification) and for final leaders return a ThresholdCertificate. A caller can re-check it without the blocklace.",
			"Tests check that a certificate with overstated support fails verification. Other tests check that the certificate counts a repeated approver only once."
		],
		cards: [
			{
				lang: "rust",
				label: "ThresholdCertificate (trimmed)",
				file: "crates/cordial-miners-core/src/consensus/certificate.rs",
				code: `pub struct ThresholdCertificate {
    pub kind: CertificateKind,          // Ratification | SuperRatification
    pub leader: BlockIdentity,
    // … ratifier, certificate_id, approver_blocks
    pub approvers: Vec<NodeId>,
    pub approver_weight: u128,
    pub total_weight: u128,
    pub weight_snapshot: WeightSnapshotId,
}`,
				gloss:
					"The certificate records who supported the block, with how much stake, and against which weight table."
			},
			{
				lang: "rust",
				label: "weighted_final_leader_certificate",
				file: "crates/cordial-miners-core/src/consensus/finality.rs:250",
				code: `pub fn weighted_final_leader_certificate<F>(
    blocklace: &Blocklace,
    candidate: &BlockIdentity,
    wavelength: u64,
    bonds: &HashMap<NodeId, u64>,
    leader_selection: F,
) -> Option<ThresholdCertificate>
where
    F: Fn(u64) -> Option<NodeId>,`,
				gloss:
					"This function is the Rust version of the Lean FinalLeader. The function returns None when the block is not a final leader."
			}
		]
	};

	const r06Snapshot: TheoremData = {
		kicker: "Rust core · Issue 06",
		title: "Every decision uses",
		em: "one frozen weight table.",
		owner: "mine",
		credit: "weight_snapshot.rs · ordering.rs · [c#249]",
		points: [
			"Before, weighted decisions read stake from a live map that could change during a decision.",
			"Now each decision reads an immutable WeightSnapshot. The snapshot id does not depend on insertion order. The id matches the weight-table fingerprint in the trace format. The finality code captures the snapshot once per decision.",
			"The caches use the snapshot id as their key. A test forces two different tables to share one id. The test then checks that the two tables keep separate cache entries."
		],
		cards: [
			{
				lang: "rust",
				label: "WeightSnapshot (trimmed)",
				file: "crates/cordial-miners-core/src/consensus/weight_snapshot.rs:54",
				code: `pub struct WeightSnapshot {
    id: WeightSnapshotId,
    bonds: Arc<BTreeMap<NodeId, u64>>,
}

pub fn total(&self) -> Option<u128> {
    self.bonds.values().try_fold(0u128, |total, weight| {
        total.checked_add(u128::from(*weight))
    })
}`,
				gloss: "Sorted, shared, read-only weights. The total returns None on overflow."
			},
			{
				lang: "rust",
				label: "forced id collision (test)",
				file: "crates/cordial-miners-core/src/consensus/weight_snapshot.rs:265",
				code: `assert_eq!(left.id(), colliding.id(), "collision not forced");
assert_eq!(digest(&left), digest(&colliding), "same id must hash alike");
assert_ne!(left, colliding, "different tables must not compare equal");`,
				gloss: "Same id, different weights: the two tables still compare as different."
			}
		]
	};

	/* ───────────────────── node runtime ───────────────────── */

	const fApi: TheoremData = {
		kicker: "Node runtime · the interface",
		title: "One function",
		em: "plugs in a protocol.",
		owner: "mine",
		credit: "[f#651] · consensus/api · consensus/runtime",
		points: [
			"An adapter implements ConsensusAdapter::run. It receives a queue of commands, a queue of network packets, a control object to report readiness, and a channel to register its cleanup.",
			"Each protocol declares what it supports (Capabilities). The runtime rejects a call that the protocol does not support.",
			"The runtime limits both the number of queued requests and their total bytes. When a limit is full, it returns QueueFull at once. Each request has a deadline, and the adapter drops requests that expired while they waited."
		],
		cards: [
			{
				lang: "rust",
				label: "ConsensusAdapter · AdapterContext",
				file: "consensus/api/src/lib.rs",
				code: `pub struct AdapterContext {
    pub commands: mpsc::Receiver<AdmittedRequest<ConsensusCommand>>,
    pub packets: mpsc::Receiver<AdmittedRequest<PacketRequest>>,
    pub control: RuntimeControl,
    pub cleanup: oneshot::Sender<CleanupTask>,
}

#[async_trait::async_trait]
pub trait ConsensusAdapter: Send + 'static {
    async fn run(self: Box<Self>, context: AdapterContext)
        -> Result<(), ConsensusError>;
}`,
				gloss:
					"This trait is the whole plug-in interface. The crate depends only on async-trait, thiserror and tokio."
			},
			{
				lang: "rust",
				label: "RuntimeConfig::default (fields)",
				file: "consensus/runtime/src/lib.rs:28",
				code: `command_capacity: 128,
packet_capacity: 256,
max_payload_bytes: 16 * 1024 * 1024,
command_byte_capacity: 64 * 1024 * 1024,
packet_byte_capacity: 256 * 1024 * 1024,
request_timeout: Duration::from_secs(300),
drain_timeout: Duration::from_secs(30),
cleanup_timeout: Duration::from_secs(30),`,
				gloss:
					"Commands and packets have separate budgets, so packet traffic cannot use up the command budget."
			}
		]
	};

	const fCasper: TheoremData = {
		kicker: "Node runtime · Casper as the first adapter",
		title: "Casper is now an adapter,",
		em: "and the host does not depend on it.",
		owner: "mine",
		credit: "[f#651] · node/src/rust/consensus/casper/",
		points: [
			"CasperConsensusAdapter now owns Casper's startup, recovery, packet decoding, block workers, existing API services and storage cleanup.",
			"The adapter gives the host its API routes through ApplicationProvider. The host binds those routes to its servers and never checks which protocol is running.",
			"The Cargo (Rust build tool) feature cbc-casper, on by default, compiles Casper in. If a build leaves the feature out and the config asks for Casper, startup fails with an error that names the missing feature."
		],
		cards: [
			{
				lang: "rust",
				label: "ApplicationProvider",
				file: "node/src/rust/runtime/application.rs",
				code: `pub struct ApplicationRoutes {
    pub external: tonic::transport::server::Router,
    pub internal: tonic::transport::server::Router,
    pub public_http: axum::Router,
    pub admin_http: axum::Router,
}

#[async_trait::async_trait]
pub trait ApplicationProvider: Send {
    async fn routes(self: Box<Self>, context: ApplicationContext)
        -> eyre::Result<ApplicationRoutes>;
}`,
				gloss:
					"The adapter supplies all four route sets. The host only binds them to its listeners."
			},
			{
				lang: "rust",
				label: "ensure_available",
				file: "node/src/rust/consensus/factory.rs",
				code: `pub fn ensure_available(protocol: ConsensusProtocol)
    -> Result<(), UnavailableProtocol>
{
    match protocol {
        ConsensusProtocol::CbcCasper if cfg!(feature = "cbc-casper") => Ok(()),
        ConsensusProtocol::CbcCasper => Err(UnavailableProtocol {
            protocol: "cbc-casper",
            feature: "cbc-casper",
        }),
    }
}`,
				gloss:
					"CbcCasper is the only protocol on the PR branch. My local Cordial branch adds cordial-miners."
			}
		]
	};

	/* ───────────────────────── slide list ───────────────────────── */

	const slides: Slide[] = [
		{ id: "cover", short: "Cover", part: P0 },
		{ id: "plan", short: "The plan", part: P0 },
		{ id: "timeline", short: "Timeline", part: P0 },
		{ id: "lean-boot", short: "Lean project setup", part: P1 },
		{ id: "kr3-threshold", short: "The 2/3 rule", part: P1, theorem: kr3Threshold },
		{ id: "kr3-boundary", short: "Exactly 2/3 fails", part: P1 },
		{ id: "kr3-quorum", short: "Quorum playground", part: P1 },
		{ id: "kr3-overlap", short: "Quorum overlap proof", part: P1, theorem: kr3Overlap },
		{ id: "kr3-wcert", short: "Collecting signatures", part: P1 },
		{ id: "kr4-intuition", short: "How a leader becomes final", part: P1 },
		{ id: "kr4-theorem", short: "One final leader per wave", part: P1, theorem: kr4Theorem },
		{ id: "kr4-proof", short: "Proof sketch", part: P1 },
		{ id: "kr4-assume", short: "What KR4 assumes", part: P1 },
		{ id: "kr4-mono", short: "Finality never reverts", part: P1, theorem: kr4Mono },
		{ id: "lean-stats", short: "Lean results", part: P1 },
		{ id: "kr3-map", short: "Lean ↔ Rust map", part: P2 },
		{ id: "r06-cert", short: "Certificates", part: P2, theorem: r06Cert },
		{ id: "r06-snapshot", short: "Frozen weight tables", part: P2, theorem: r06Snapshot },
		{ id: "integrate", short: "Merging into dev", part: P2 },
		{ id: "f-problem", short: "Why the node had to change", part: P3 },
		{ id: "f-arch", short: "Architecture", part: P3 },
		{ id: "f-api", short: "Adapter interface", part: P3, theorem: fApi },
		{ id: "f-lifecycle", short: "Phase stepper", part: P3 },
		{ id: "f-casper", short: "Casper as an adapter", part: P3, theorem: fCasper },
		{ id: "c-flow", short: "Order, then execute", part: P4 },
		{ id: "c-scope", short: "Scope and tests", part: P4 },
		{ id: "o-dag", short: "Bounded DAG memory", part: P5 },
		{ id: "o-misc", short: "Smaller fixes", part: P5 },
		{ id: "status", short: "Status board", part: P6 },
		{ id: "caveats", short: "What the proofs do not say", part: P6 },
		{ id: "next", short: "Next steps", part: P6 },
		{ id: "close", short: "Questions", part: P6 }
	];

	const slideCount = slides.length;
	const slideIndex = (id: string) => slides.findIndex((slide) => slide.id === id);

	const sectionParts = [P1, P2, P3, P4, P5, P6].map((part) => ({
		part,
		start: slideIndex(slides.find((slide) => slide.part === part)?.id ?? ""),
		...sectionInfo[part]
	}));

	const isSectionStart = (i: number) =>
		i > 0 && slides[i].part !== slides[i - 1].part && slides[i].part !== P0;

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
			if (target?.closest("button, a") && (event.key === " " || event.key === "Enter")) return;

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
				text: "At least one set is not a quorum under this rule, so no conflict can occur."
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
				`Danger: the overlap {${overlap.join(", ")}} contains only faulty validators, and faulty validators can vote for both sides.` +
				(rule === "two-thirds" && !honestAssumption
					? " This breaks the theorem's assumption: faulty stake must stay below 1/3."
					: "")
		};
	});

	/* ───────────────────── lifecycle stepper (#651) ───────────────────── */

	type Phase = "Prepared" | "Bootstrapping" | "Ready" | "Draining" | "Stopped" | "Failed";
	type PhaseAction = { label: string; to: Phase; fail?: boolean; code: string };

	const phaseOrder: Phase[] = ["Prepared", "Bootstrapping", "Ready", "Draining"];

	let phase = $state<Phase>("Prepared");
	let failing = $state(false);
	let phaseLog = $state<{ key: number; text: string; code: string; bad: boolean }[]>([]);
	let phaseKey = 0;

	const phaseActions = $derived.by((): PhaseAction[] => {
		const shutdown: PhaseAction = {
			label: "request_shutdown()",
			to: "Draining",
			code: "The supervisor sees the shutdown request, sets Draining, and waits up to drain_timeout."
		};
		const panic: PhaseAction = {
			label: "adapter panics",
			to: "Draining",
			fail: true,
			code: "The supervisor catches the panic and records TaskFailed (adapter panicked)."
		};
		if (phase === "Prepared")
			return [
				{
					label: "start()",
					to: "Bootstrapping",
					code: "PreparedConsensus::start starts the adapter under a supervisor."
				}
			];
		if (phase === "Bootstrapping")
			return [
				{
					label: "control.ready()",
					to: "Ready",
					code: "RuntimeControl::ready changes Bootstrapping to Ready, but not during shutdown."
				},
				shutdown,
				panic
			];
		if (phase === "Ready")
			return [
				shutdown,
				panic,
				{
					label: "adapter returns early",
					to: "Draining",
					fail: true,
					code: "The supervisor records TaskFailed (adapter completed unexpectedly)."
				}
			];
		if (phase === "Draining")
			return [
				{
					label: "cleanup finishes",
					to: failing ? "Failed" : "Stopped",
					code: failing
						? "The cleanup ran, but the adapter had failed, so the phase becomes Failed."
						: "The registered cleanup finished within cleanup_timeout, so the phase becomes Stopped."
				},
				{
					label: "cleanup times out",
					to: "Failed",
					fail: true,
					code: "cleanup_timeout elapsed, so the runtime reports CleanupTimeout."
				}
			];
		return [{ label: "reset", to: "Prepared", code: "" }];
	});

	function runPhaseAction(action: PhaseAction) {
		if (action.to === "Prepared") {
			phase = "Prepared";
			failing = false;
			phaseLog = [];
			return;
		}
		if (action.fail) failing = true;
		phaseKey += 1;
		phaseLog = [
			{
				key: phaseKey,
				text: `${phase} → ${action.to}`,
				code: action.code,
				bad: action.to === "Failed" || !!action.fail
			},
			...phaseLog
		].slice(0, 4);
		phase = action.to;
	}

	const phaseCalls = $derived([
		{
			call: "submit · propose · finalized",
			result:
				phase === "Ready"
					? "queued for the adapter"
					: phase === "Prepared" || phase === "Bootstrapping"
						? "Err(NotReady)"
						: "Err(Stopped)",
			ok: phase === "Ready"
		},
		{
			call: "handle_packet",
			result:
				phase === "Prepared" || phase === "Bootstrapping" || phase === "Ready"
					? "queued (bounded)"
					: "Err(Stopped)",
			ok: phase === "Prepared" || phase === "Bootstrapping" || phase === "Ready"
		},
		{
			call: "wait_ready",
			result:
				phase === "Ready"
					? "Ok(())"
					: phase === "Failed"
						? "Err(stored error)"
						: phase === "Draining" || phase === "Stopped"
							? "Err(Stopped)"
							: "waits…",
			ok: phase === "Ready"
		}
	]);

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

	type TlKind = "mine" | "shared" | "review" | "open" | "local" | "quiet";
	type TlItem = { d?: string; t: string; ref: string; kind: TlKind };

	const months = ["Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"];

	const lanes: { repo: string; sub: string; cells: TlItem[][] }[] = [
		{
			repo: "cordial-f1r3node",
			sub: "Lean proofs + Rust core",
			cells: [
				[{ t: "Quiet", ref: "no authored work", kind: "quiet" }],
				[
					{
						t: "Reviews and merges",
						ref: "[c#135] [c#139] [c#156] [c#158] [c#163]",
						kind: "review"
					}
				],
				[
					{ d: "08-10", t: "Opened 7 Lean issues", ref: "[ci#183]–[ci#189]", kind: "mine" },
					{ d: "08-17", t: "Lean project setup", ref: "[c#203]", kind: "mine" },
					{ d: "08-18", t: "KR3 weighted quorums", ref: "[c#204] → [c#217]", kind: "mine" },
					{ d: "08-20", t: "CI and block-validation commits", ref: "in [c#211]", kind: "shared" },
					{ d: "08-30", t: "KR2 alignment commits", ref: "in [c#222]", kind: "shared" }
				],
				[
					{ d: "09-01", t: "KR4 final-leader safety", ref: "[c#229]", kind: "mine" },
					{ d: "09-27", t: "Issue 06 certificates", ref: "[c#249]", kind: "mine" },
					{ d: "09-27", t: "Lean branch into dev", ref: "[c#252]", kind: "mine" }
				],
				[
					{
						t: "Reviews and merges",
						ref: "[c#259] [c#262] [c#273] [c#288] [c#291] [c#295]",
						kind: "review"
					}
				],
				[
					{ d: "11-05", t: "Review and merge", ref: "[c#302]", kind: "review" },
					{ d: "11-06→", t: "Quiet", ref: "no commits, PRs or reviews", kind: "quiet" }
				],
				[{ t: "Quiet", ref: "no activity", kind: "quiet" }]
			]
		},
		{
			repo: "f1r3node-rust",
			sub: "the blockchain node",
			cells: [
				[{ t: "Quiet", ref: "no activity", kind: "quiet" }],
				[{ d: "07-09", t: "Minority-fork recovery", ref: "[f#63] merged", kind: "mine" }],
				[{ t: "Quiet", ref: "no activity", kind: "quiet" }],
				[{ t: "Quiet", ref: "no activity", kind: "quiet" }],
				[
					{
						d: "10-04",
						t: "Opened runtime + Cordial issues",
						ref: "[fi#624] [fi#625]",
						kind: "mine"
					},
					{ d: "10-04", t: "Cordial adapter prototype", ref: "local only", kind: "local" },
					{ d: "10-06", t: "Opened the runtime PR", ref: "[f#651] · 3 review rounds", kind: "open" }
				],
				[
					{ d: "11-11", t: "Bounded DAG memory", ref: "[f#949] co-authored", kind: "shared" },
					{ d: "11-24", t: "CI fork-trust commits", ref: "in [f#1123] · merged", kind: "shared" },
					{ d: "11-30", t: "Formal-evidence commit", ref: "in [f#1212]", kind: "shared" }
				],
				[{ d: "12-01", t: "Strict parameter decoder", ref: "in [f#1212] · merged 12-02", kind: "shared" }]
			]
		}
	];

	const tlLegend: { kind: TlKind; label: string }[] = [
		{ kind: "mine", label: "my PR or issue" },
		{ kind: "shared", label: "co-authored, or my commits in another PR" },
		{ kind: "open", label: "open, not merged" },
		{ kind: "local", label: "local only" },
		{ kind: "review", label: "reviewing and merging PRs" },
		{ kind: "quiet", label: "no activity" }
	];

	const boundaryTest = `#[test]
fn quorum_is_strict_at_the_exact_boundary() {
    // Six of nine equal validators: 3 * 600 == 2 * 900, so not strictly greater.
    let cert = ThresholdCertificate::new(/* 6 approvers, weights(100, 9) */);
    assert_eq!((cert.approver_weight, cert.total_weight), (600, 900));
    assert!(!cert.satisfies_threshold());
}`;

	const ladder = [
		{
			step: "Wave and leader",
			plain:
				"The protocol splits time into waves. Each wave has a fixed number of rounds (the wavelength) and can have one selected leader.",
			lean: "waveOfRound · leaderRoundOfWave"
		},
		{
			step: "Approval",
			plain:
				"A block approves the leader if the block sees the leader and has not seen a conflicting block from the same creator.",
			lean: "Approves"
		},
		{
			step: "Ratification",
			plain: "A block ratifies the leader if it sees approvals from more than 2/3 of the stake.",
			lean: "Ratifies"
		},
		{
			step: "Super-ratification",
			plain:
				"Validators with more than 2/3 of the stake each have a block that ratifies the leader.",
			lean: "SuperRatifies"
		},
		{
			step: "Final leader",
			plain: "Blocks inside the same wave super-ratify the leader block. The leader is then final.",
			lean: "FinalLeader"
		}
	];

	const proofSteps = [
		{
			title: "Suppose b₁ ≠ b₂",
			text: "Both are leader blocks of the same wave, so they have the same creator and the same depth. same_depth_incomparable then makes them an equivocation.",
			tag: "KR2"
		},
		{
			title: "Overlap the ratifiers",
			text: "Each leader has ratifiers with more than 2/3 of the stake. Both sets overlap the honest set, so one honest validator ratified both leaders.",
			tag: "KR3"
		},
		{
			title: "Overlap the approvers",
			text: "Inside those two ratifications, the approver sets also overlap in an honest validator a*. a* has one block approving b₁ and one approving b₂.",
			tag: "KR3"
		},
		{
			title: "Honest chains are linear",
			text: "a* never forks, so its later block sees both b₁ and b₂. That block has seen the equivocation.",
			tag: "KR2"
		},
		{
			title: "Contradiction",
			text: "approves_exclusion: a block that has seen an equivocation approves neither side. So b₁ = b₂.",
			tag: "∎"
		}
	];

	const assumptions = [
		{
			title: "Honest stake above 2/3",
			text: "The honest validators hold a strict 2/3 majority of the bonded stake. This condition is the usual assumption that faulty stake stays below 1/3. The theorem assumes the condition and does not prove it.",
			code: "hH_maj : StrictTwoThirdsMaj bonds validators honestNodes"
		},
		{
			title: "Honest means no forks at all",
			text: "Each honest validator satisfies HonestIn B: it never creates two incomparable blocks, at any depth.",
			code: "hHonest : ∀ v ∈ honestNodes, HonestIn B v"
		},
		{
			title: "One shared view",
			text: "The theorem is about one blocklace B. It does not model two nodes that see different parts of the DAG (directed acyclic graph).",
			code: "(B : Blocklace) (hV : ValidBlocklace B)"
		},
		{
			title: "A positive wavelength",
			text: "A wave must have at least one round. Lean also uses unbounded natural numbers, while Rust uses checked u128 arithmetic.",
			code: "(_hwl : 0 < wavelength)"
		}
	];

	const leanStats = [
		{
			value: "71",
			label: "proofs",
			sub: "theorems and lemmas (helper theorems) that Lean checked, on the dev branch",
			proof: true
		},
		{ value: "0", label: "sorry left", sub: "no missing proofs in the tree", proof: true },
		{
			value: "0",
			label: "axioms (unproved assumptions)",
			sub: "a later proof ([c#247]) replaced the one axiom from [c#229]",
			proof: true
		},
		{ value: "4", label: "feature PRs merged", sub: "[c#203] [c#204] [c#229] [c#249]" },
		{ value: "7", label: "Lean issues opened", sub: "[ci#183]–[ci#189]" },
		{ value: "19", label: "PRs reviewed", sub: "9 with requested changes" },
		{ value: "13", label: "PRs merged as maintainer", sub: "reviewed, then merged" },
		{ value: "37", label: "commits", sub: "+5,096 / −968 · last one on 09-27" }
	];

	const declFiles = [
		{ file: "Equivocation", n: 42 },
		{ file: "Weights", n: 11 },
		{ file: "Approval", n: 8 },
		{ file: "Finality", n: 4 },
		{ file: "Ordering", n: 4 },
		{ file: "WCert", n: 2 }
	];
	const maxDecls = 42;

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

	const cordialFlow = [
		{
			icon: "iconoir:lock",
			title: "1 · Signed block",
			sub: "Each block signs a fingerprint of the chain, so the node rejects a block from another chain."
		},
		{
			icon: "iconoir:database",
			title: "2 · Stored blocklace",
			sub: "LMDB (Lightning Memory-Mapped Database), an embedded key-value store, saves each accepted block in one transaction."
		},
		{
			icon: "iconoir:sort-down",
			title: "3 · Tau ordering",
			sub: "Tau, Cordial's ordering rule, turns the blocklace into one list. The store accepts new output only if it extends the stored list."
		},
		{
			icon: "iconoir:cpu",
			title: "4 · Rholang execution",
			sub: "Rholang is the node's contract language. The node runs only ordered blocks: up to 64 deploys (signed contract calls) and 10M phlo (gas) per batch."
		},
		{
			icon: "iconoir:page",
			title: "5 · Receipt",
			sub: "The store writes the receipt, its state roots and the execution cursor in one transaction."
		}
	];

	const cordialScope = [
		{
			t: "Fixed validator set",
			d: "The chain file fixes the validators and their weights. Changing them changes the chain fingerprint."
		},
		{
			t: "No Proof-of-Reputation",
			d: "Proof-of-Reputation (PoR) stays out until the upstream project develops and approves PoR."
		},
		{
			t: "Casper stays the default",
			d: 'The node runs Cordial only when the config sets consensus.protocol = "cordial-miners".'
		},
		{
			t: "No speculative execution",
			d: "The node does not run contracts speculatively across several parent blocks before ordering."
		}
	];

	const statusRows: {
		item: string;
		name: string;
		who: string;
		pr: string;
		status: string;
		kind: "merged" | "open" | "local";
		mine: boolean;
	}[] = [
		{
			item: "Lean",
			name: "Lean project setup",
			who: "my PR",
			pr: "[c#203]",
			status: "Merged",
			kind: "merged",
			mine: true
		},
		{
			item: "Lean",
			name: "KR3 weighted quorums",
			who: "my PR",
			pr: "[c#204] · [c#217]",
			status: "Merged",
			kind: "merged",
			mine: true
		},
		{
			item: "Lean",
			name: "KR4 final-leader safety",
			who: "my PR",
			pr: "[c#229]",
			status: "Merged",
			kind: "merged",
			mine: true
		},
		{
			item: "Lean",
			name: "KR2 alignment",
			who: "my co-authored commits",
			pr: "[c#222]",
			status: "Merged",
			kind: "merged",
			mine: false
		},
		{
			item: "Rust",
			name: "Certificates and snapshots",
			who: "my PR",
			pr: "[c#249]",
			status: "Merged",
			kind: "merged",
			mine: true
		},
		{
			item: "Rust",
			name: "Lean branch into dev",
			who: "my merge; most lines are others' work",
			pr: "[c#252]",
			status: "Merged",
			kind: "merged",
			mine: true
		},
		{
			item: "Node",
			name: "Minority-fork recovery",
			who: "my PR",
			pr: "[f#63]",
			status: "Merged",
			kind: "merged",
			mine: true
		},
		{
			item: "Node",
			name: "Bounded DAG memory",
			who: "co-authored · 24 of 37 commits mine",
			pr: "[f#949]",
			status: "Merged",
			kind: "merged",
			mine: false
		},
		{
			item: "Node",
			name: "CI trust for fork PRs",
			who: "my 2 commits",
			pr: "[f#1123]",
			status: "Merged",
			kind: "merged",
			mine: false
		},
		{
			item: "Node",
			name: "Consensus runtime",
			who: "105 of 107 commits mine · 3 review rounds · 229 + 48 tests pass locally",
			pr: "[f#651]",
			status: "Open · changes requested",
			kind: "open",
			mine: true
		},
		{
			item: "Node",
			name: "Quarantine parameter checks",
			who: "my 2 commits",
			pr: "[f#1212]",
			status: "Merged",
			kind: "merged",
			mine: false
		},
		{
			item: "Node",
			name: "Cordial adapter",
			who: "my local branch · issue [fi#625]",
			pr: "no PR",
			status: "Local only",
			kind: "local",
			mine: true
		}
	];

	const caveats = [
		{
			t: "Safety depends on assumptions",
			d: "no_conflicting_finals holds only if honest stake is above 2/3 and honest validators never fork."
		},
		{
			t: "A model, not the source code",
			d: "Lean proves properties of a model of the protocol. It does not prove the Rust source code correct."
		},
		{
			t: "One shared view",
			d: "The proofs use one blocklace. They do not model nodes that see different parts of it."
		},
		{
			t: "Unbounded numbers",
			d: "Lean weights have no upper limit. Rust overflow is outside the model, but the Rust checks return false on overflow."
		},
		{
			t: "Callers must verify certificates",
			d: "A ThresholdCertificate from outside the core is not self-validating. A caller must check it with verify_quorum_against."
		},
		{
			t: "Cordial is a prototype",
			d: "The Cordial adapter runs only on my machine. Its production checks are still open (next slide)."
		}
	];

	const nextSteps = [
		{
			h: "1 · Merge the runtime ([fi#624])",
			items: [
				"Split [f#651] into smaller PRs, as the reviewer asked on 10-18.",
				"Add the “Closes #624” line the reviewer asked for on 11-28.",
				"Keep the branch in sync with dev."
			]
		},
		{
			h: "2 · Then add Cordial ([fi#625])",
			items: [
				"Open the Cordial adapter as its own PR on top of the runtime.",
				"I removed the Cordial code from [f#651] on 10-07 ([fc:cbb058d28]) so that it can merge separately.",
				"Run the network acceptance test on real nodes over TLS (Transport Layer Security)."
			]
		},
		{
			h: "3 · Before production use",
			items: [
				"Test recovery after process kills, disk faults and corrupted journals.",
				"Check that concurrent Rholang runs give the same result on every node.",
				"Check fees and economics, supervise blocking work, and run full network tests.",
				"Run the two memory-heavy Casper tests on a machine with enough memory."
			]
		}
	];
</script>

<svelte:head>
	<title>Quarter Two Report · Consensus Contributions | {profile.name}</title>
	<meta
		name="description"
		content="Quarter Two report: Lean proofs of the Cordial Miners voting rules, Rust vote decisions that return their evidence, a runtime that lets f1r3node-rust host more than one consensus protocol, and a local Cordial adapter prototype."
	/>
</svelte:head>

{#snippet rich(text: string)}{#each parseRefs(text) as seg, k (k)}{#if seg.href}<a
				class="ref"
				href={seg.href}
				target="_blank"
				rel="noopener noreferrer">{seg.text}</a
			>{:else}{seg.text}{/if}{/each}{/snippet}

{#snippet ownerChip(owner: Owner, credit: string)}
	<div class={`owner-chip owner-${owner}`}>
		<span class="owner-dot"></span>
		<strong>{owner === "mine" ? "My work" : "Co-authored"}</strong>
		<small>{@render rich(credit)}</small>
	</div>
{/snippet}

{#snippet codeCard(block: CodeBlock)}
	<figure class={`code-card code-${block.lang}`}>
		<figcaption>
			<span class="code-lang">
				{#if block.lang === "lean"}
					<Icon icon="iconoir:check-circle" width="14" /> Lean · kernel-checked
				{:else if block.lang === "rust"}
					<Icon icon="simple-icons:rust" width="13" /> Rust
				{:else}
					<Icon icon="iconoir:settings" width="13" /> Build recipe
				{/if}
			</span>
			<strong>{block.label}</strong>
			<small>{block.file}</small>
		</figcaption>
		<pre><code>{block.code}</code></pre>
		<p class="code-gloss">{@render rich(block.gloss)}</p>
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
					class:is-active={activeSlide === i}
					aria-hidden={activeSlide !== i}
					inert={activeSlide !== i}
					aria-label={`Slide ${i + 1}: ${slide.short}`}
				>
					{#if isSectionStart(i)}
						<p class="why-link">
							<span>{slide.part}</span>
							<b>Why this step:</b>
							{sectionInfo[slide.part].why}
						</p>
					{/if}
					{#if slide.theorem}
						{@const t = slide.theorem}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(t.kicker, t.title, t.em)}
								</div>
								{@render ownerChip(t.owner, t.credit)}
							</header>
							<div class="thm-layout" class:thm-wide={t.cards.length > 1}>
								<ol class="thm-points">
									{#each t.points as point, index (index)}
										<li>
											<span>{String(index + 1).padStart(2, "0")}</span>
											<p>{@render rich(point)}</p>
										</li>
									{/each}
									{#if t.note}
										<li class="thm-note">
											<Icon icon="iconoir:light-bulb" width="18" />
											<p>{@render rich(t.note)}</p>
										</li>
									{/if}
								</ol>
								<div class="thm-code">
									{#each t.cards as card (card.label)}
										{@render codeCard(card)}
									{/each}
								</div>
							</div>
						</div>
					{:else if slide.id === "cover"}
						<div class="cover-grid" aria-hidden="true"></div>
						<div class="cover-turnstile" aria-hidden="true">⊢</div>
						<div class="cover-copy">
							<div class="deck-kicker">
								<span></span>
								Cordial Miners · Quarter Two Report
							</div>
							<h1>
								Quarter Two
								<strong>Report</strong>
							</h1>
							<p>
								Two tracks: Lean proofs of the Cordial Miners consensus rules, and a consensus
								runtime that lets the f1r3node-rust node host more than one protocol.
							</p>
						</div>
						<div class="cover-footer">
							<div>
								<span>Presented by</span>
								<strong>{profile.name}</strong>
							</div>
							<div class="cover-mark" aria-hidden="true">
								<span class="kernel-badge"
									><Icon icon="iconoir:check" width="16" /> merged · open · local</span
								>
								<small>each item shows its status</small>
							</div>
						</div>
					{:else if slide.id === "plan"}
						<div class="slide-inner">
							{@render heading(
								P0,
								"One goal:",
								"run Cordial Miners inside the f1r3node-rust node."
							)}
							<p class="slide-lead">
								A consensus protocol is the set of rules that lets nodes agree on one order of
								blocks. Cordial Miners is one such protocol. f1r3node-rust is a blockchain node that
								could run only one protocol, CBC Casper. Lean is a proof assistant: a program that
								checks every step of a proof. The Lean plan has five key results (KR1–KR5). Each
								number links to its pull request (PR), issue or commit on GitHub.
							</p>
							<div class="agenda-grid">
								{#each sectionParts as section, index (section.part)}
									<article class="agenda-card" class:agenda-mine={index < 4}>
										<button
											type="button"
											class="agenda-jump"
											onclick={() => goToSlide(section.start)}
										>
											<span class="agenda-num">{String(index + 1).padStart(2, "0")}</span>
											<strong>{section.part}</strong>
										</button>
										<small>{section.summary}</small>
										<em>{@render rich(section.state)} · slide {section.start + 1}</em>
									</article>
								{/each}
							</div>
						</div>
					{:else if slide.id === "timeline"}
						<div class="slide-inner">
							{@render heading(
								"Timeline · Quarter Two",
								"I worked in bursts,",
								"with quiet months."
							)}
							<div class="tl-board">
								<div class="tl-months" aria-hidden="true">
									<span></span>
									{#each months as month (month)}
										<span>{month}</span>
									{/each}
								</div>
								{#each lanes as lane (lane.repo)}
									<div class="tl-lane">
										<div class="tl-repo">
											<strong>{lane.repo}</strong>
											<small>{lane.sub}</small>
										</div>
										{#each lane.cells as cell, m (months[m])}
											<div class="tl-cell" class:tl-empty={cell.every((it) => it.kind === "quiet")}>
												<span class="tl-month-label">{months[m]}</span>
												{#each cell as it (it.t + it.ref)}
													<div class={`tl-item tl-${it.kind}`}>
														<strong
															>{#if it.d}<span class="tl-date">{it.d}</span>{/if}{it.t}</strong
														>
														<small>{@render rich(it.ref)}</small>
													</div>
												{/each}
											</div>
										{/each}
									</div>
								{/each}
							</div>
							<div class="tl-legend">
								{#each tlLegend as l (l.kind)}
									<span><i class={`tl-key tl-${l.kind}`}></i>{l.label}</span>
								{/each}
							</div>
						</div>
					{:else if slide.id === "lean-boot"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Lean · project setup (Issue 00)",
										"I set up the Lean project",
										"and a check that blocks unfinished proofs."
									)}
								</div>
								{@render ownerChip("mine", "Issues [ci#183]–[ci#189] · [c#203] · merged 08-17")}
							</header>
							<div class="thm-layout">
								<ol class="thm-points">
									<li>
										<span>01</span>
										<p>
											On 08-10 I opened seven Lean issues ({@render rich("[ci#183]–[ci#189]")}), one
											per key result of the plan, plus setup and a Rust refactor.
										</p>
									</li>
									<li>
										<span>02</span>
										<p>
											{@render rich("[c#203]")} created the project. It pins Lean and Mathlib, Lean's
											math library, to v4.33.0, so every machine builds the same proofs. It also created
											13 empty modules, one per topic, so the team could work in parallel.
										</p>
									</li>
									<li>
										<span>03</span>
										<p>
											In Lean, the keyword sorry marks a missing proof. The Lean build only warns
											about sorry. My recipe fails the build when the build log contains sorry. The
											CI job runs the recipe on every change under lean/.
										</p>
									</li>
								</ol>
								<div class="thm-code">
									{@render codeCard({
										lang: "config",
										label: "just lean-check-sorry",
										file: "Justfile:59-64",
										code: `lean-build:
    cd lean && lake build

lean-check-sorry:
    cd lean && lake build 2>&1 | tee /tmp/lean-build.log
    ! grep -q "declaration uses 'sorry'" /tmp/lean-build.log`,
										gloss: "The second recipe turns the sorry warning into a build failure."
									})}
									<div class="ci-badges">
										<span><Icon icon="iconoir:check" width="14" /> Lean v4.33.0</span>
										<span><Icon icon="iconoir:check" width="14" /> Mathlib v4.33.0</span>
										<span><Icon icon="iconoir:check" width="14" /> CI on lean/**</span>
										<span><Icon icon="iconoir:check" width="14" /> fails on sorry</span>
									</div>
								</div>
							</div>
						</div>
					{:else if slide.id === "kr3-boundary"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Lean · KR3 edge case",
										"Exactly two-thirds",
										"is not a quorum."
									)}
								</div>
								{@render ownerChip("mine", "test in certificate.rs · [c#249]")}
							</header>
							<p class="slide-lead">
								The rule is strict: support must be more than 2/3 of the weight, not equal to it.
								Example: nine validators have weight 100 each, and six of them sign. Support is 600
								of 900.
							</p>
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
									<p class="verdict verdict-danger">
										1800 is not greater than 1800, so this is not a quorum.
									</p>
								</div>
								{@render codeCard({
									lang: "rust",
									label: "quorum_is_strict_at_the_exact_boundary (trimmed)",
									file: "crates/cordial-miners-core/src/consensus/certificate.rs:272",
									code: boundaryTest,
									gloss: "The Rust test pins the same strict inequality that the Lean proofs use."
								})}
							</div>
						</div>
					{:else if slide.id === "kr3-quorum"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Lean · try it",
										"Two quorums always share",
										"an honest validator."
									)}
								</div>
								<div class="preset-row">
									<button type="button" onclick={() => preset("paper")}>Worked example</button>
									<button type="button" onclick={() => preset("majority")}
										>Simple majority fails</button
									>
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
									<p class="matrix-hint">
										Click cells to add or remove validators. The safety rule needs faulty weight
										below 1/3.
									</p>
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
					{:else if slide.id === "kr3-wcert"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Lean · KR3 incremental evidence",
										"Signatures arrive one at a time,",
										"and the certificate counts each signer once."
									)}
								</div>
								{@render ownerChip("mine", "WCert.lean · [c#204]")}
							</header>
							<div class="thm-layout">
								<div class="wcert-play">
									<p class="slide-lead">
										A WCert (weighted certificate) collects signers one at a time and keeps a
										running weight. Click to accept signers. Try the same signer twice.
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
									{@render codeCard({
										lang: "lean",
										label: "WCert.accept · WCert.accept_invariant",
										file: "lean/LeanVerification/WCert.lean",
										code: `def WCert.accept (w : Validator → ℕ) (c : WCert Validator) (p : Validator) :=
  if p ∈ c.accepted then c
  else { accepted := insert p c.accepted, weight := c.weight + w p }

theorem WCert.accept_invariant (w : Validator → ℕ) (c : WCert Validator)
    (p : Validator) (hc : c.Invariant w) : (WCert.accept w c p).Invariant w`,
										gloss:
											"WCert.empty_invariant covers the empty certificate, so the running weight always equals the recomputed weight."
									})}
								</div>
							</div>
						</div>
					{:else if slide.id === "kr4-intuition"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Lean · KR4 background",
										"A leader becomes final",
										"after two rounds of votes."
									)}
								</div>
								{@render ownerChip("mine", "Approval.lean · Finality.lean · [c#229]")}
							</header>
							<p class="slide-lead">
								Blocks form a blocklace: each block points to the earlier blocks its creator saw.
								These five steps take a block from leader to final leader.
							</p>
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
						</div>
					{:else if slide.id === "kr4-proof"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Lean · KR4 proof sketch",
										"The proof uses two overlaps",
										"and one contradiction."
									)}
								</div>
								{@render ownerChip("mine", "Finality.lean · [c#229]")}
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
								KR2 (equivocation) says which blocks conflict. KR3 (quorums) says that someone
								honest is in both quorums. KR4 combines the two.
							</p>
						</div>
					{:else if slide.id === "kr4-assume"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Lean · KR4 assumptions",
										"The theorem holds only",
										"under four stated assumptions."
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
						</div>
					{:else if slide.id === "lean-stats"}
						<div class="slide-inner">
							{@render heading(
								"Lean · results on dev",
								"71 Lean proofs,",
								"with no sorry and no axiom."
							)}
							<div class="stats-grid cols-4">
								{#each leanStats as stat (stat.label)}
									<article class="stat-tile" class:stat-proof={stat.proof}>
										<strong>{stat.value}</strong>
										<span>{stat.label}</span>
										<small>{@render rich(stat.sub)}</small>
									</article>
								{/each}
							</div>
							<div class="contrib-bars">
								<h3 class="box-title">71 proofs, by file</h3>
								{#each declFiles as row (row.file)}
									<div class="contrib-row">
										<span class="contrib-file">{row.file}.lean</span>
										<div class="contrib-track" style={`width:${(row.n / maxDecls) * 100}%`}>
											<div class="contrib-fill" style="width:100%"></div>
										</div>
										<strong>{row.n}</strong>
									</div>
								{/each}
							</div>
							<p class="slide-foot">
								Equivocation.lean includes the co-authored KR2 commits in {@render rich("[c#222]")}.
								They make the Lean definition of equivocation match the Rust detector and add a
								fully checked example blocklace.
							</p>
						</div>
					{:else if slide.id === "kr3-map"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Rust core · mapping",
										"Each Lean lemma points to",
										"the Rust function it covers."
									)}
								</div>
								{@render ownerChip(
									"mine",
									"docs/lean/01-kr3-weighted-quorum-reasoning.md · [c#204]"
								)}
							</header>
							<div class="map-table" role="table" aria-label="Lean to Rust mapping">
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
							<p class="slide-foot">
								The mapping showed a gap. Functions such as weighted_ratifies worked out which
								validators formed the quorum, then returned only a bool. The next two slides show
								the fix.
							</p>
						</div>
					{:else if slide.id === "integrate"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Rust core · integration on 09-27",
										"I merged the Lean branch into dev",
										"in one reviewed PR."
									)}
								</div>
								{@render ownerChip("mine", "[c#252] · +9,983 / −160 · 93 commits")}
							</header>
							<div class="integrate-layout">
								<div class="merge-visual" aria-hidden="true">
									<div class="mv-lane mv-lean">
										<span>lean-q1</span>
										{#each ["setup", "KR3", "KR4", "Issue 06"] as pr (pr)}
											<i>{pr}</i>
										{/each}
										<i class="mv-other">+ other KR work</i>
									</div>
									<div class="mv-merge">one merge</div>
									<div class="mv-lane mv-dev">
										<span>dev</span><i>benchmarks</i><i>checkpoints</i><i>caches</i>
									</div>
								</div>
								<div class="stack">
									<ul class="plain-list">
										<li>
											{@render rich("[c#252]")} merged the whole lean-q1 branch into dev. The branch held
											all the Lean work, including other contributors' proofs.
										</li>
										<li>
											I resolved the conflicts so that dev kept its benchmarks, its checkpoint
											handling, and its approval and finality caches.
										</li>
										<li>
											My new commits there: {@render rich("[cc:297b84d8]")} fixes a signature test that
											failed at random. The test assumed a 70-byte minimum length. Commit {@render rich(
												"[cc:2ba9a668]"
											)} removes a stale summary.md.
										</li>
									</ul>
									<div class="verify-box">
										<h3 class="box-title">
											{@render rich("[c#249]")} results, from its PR description
										</h3>
										<span><Icon icon="iconoir:check" width="14" /> 423 core tests pass</span>
										<span
											><Icon icon="iconoir:check" width="14" /> 428 tests pass with the trace feature</span
										>
										<span
											><Icon icon="iconoir:check" width="14" /> Lean build: 8,720 jobs, no sorry</span
										>
									</div>
									<p class="slide-foot">
										Most of the +9,983 lines in {@render rich("[c#252]")} are other contributors' work.
										I count only my own commits.
									</p>
								</div>
							</div>
						</div>
					{:else if slide.id === "f-problem"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Node runtime · the problem",
										"The node could run only CBC Casper,",
										"because its host code contained Casper."
									)}
								</div>
								{@render ownerChip("mine", "Issues [fi#624] · [fi#625] · opened 2026-10-04")}
							</header>
							<div class="before-after">
								<article class="ba-card ba-before">
									<h3>Before</h3>
									<ul>
										<li>
											CBC Casper is the node's existing consensus protocol. Its startup, recovery,
											message decoding, block workers, application programming interfaces (APIs) and
											storage cleanup lived inside NodeRuntime, the node's host code.
										</li>
										<li>So adding a second protocol meant editing the host.</li>
									</ul>
								</article>
								<Icon class="ba-arrow" icon="iconoir:arrow-right" width="30" />
								<article class="ba-card ba-after">
									<h3>After (my issue {@render rich("[fi#624]")})</h3>
									<ul>
										<li><b>NodeRuntime</b> runs the process, the network and the API servers.</li>
										<li>
											<b>ConsensusRuntime</b> runs exactly one adapter and limits its queues. An adapter
											is a module that wraps one consensus protocol behind a common interface.
										</li>
										<li><b>CasperConsensusAdapter</b> holds all Casper-specific code.</li>
									</ul>
								</article>
							</div>
							<blockquote>
								My issue {@render rich("[fi#625]")}: add Cordial as a second adapter with a fixed
								validator set. Cordial runs smart contracts only after its ordering commits the
								blocks. Casper stays the default.
							</blockquote>
						</div>
					{:else if slide.id === "f-arch"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Node runtime · architecture",
										"The host sends requests to a handle,",
										"and one adapter does the protocol work."
									)}
								</div>
								{@render ownerChip("mine", "[f#651] · docs/consensus-runtime.md")}
							</header>
							<div
								class="arch"
								role="img"
								aria-label="Architecture: NodeRuntime sends API requests and peer messages through ConsensusHandle into consensus-runtime. The runtime runs one adapter, chosen by the factory: CasperConsensusAdapter by default, or the local Cordial adapter."
							>
								<div class="arch-box arch-host">
									<div class="arch-head">
										<Icon icon="iconoir:server" width="18" />
										<strong>NodeRuntime</strong>
										<small>the host: config, network, API servers, process shutdown</small>
									</div>
									<div class="arch-ins">
										<span
											>API requests (gRPC remote procedure calls / HTTP) → routes from <b
												>ApplicationProvider</b
											>
											→
											<b>ConsensusHandle</b></span
										>
										<span
											>peer messages → <b>ConsensusPacketHandler</b> → raw NetworkPacket bytes</span
										>
									</div>
								</div>
								<div class="arch-flow" aria-hidden="true">
									<i></i><small>submit · propose · finalized · handle_packet</small>
								</div>
								<div class="arch-box arch-runtime">
									<div class="arch-head">
										<Icon icon="iconoir:cpu" width="18" />
										<strong>consensus-runtime</strong>
										<small>shared by every protocol</small>
									</div>
									<div class="arch-chips">
										<span>limits queues by count and bytes</span>
										<span>drops expired requests</span>
										<span>reports the lifecycle phase</span>
										<span>catches task failures and panics</span>
										<span>on shutdown: drain, then clean up</span>
									</div>
								</div>
								<div class="arch-flow" aria-hidden="true">
									<i></i><small>the factory starts exactly one adapter</small>
								</div>
								<div class="arch-adapters">
									<div class="arch-box arch-casper">
										<div class="arch-head">
											<Icon icon="iconoir:check-circle" width="18" />
											<strong>CasperConsensusAdapter</strong>
											<em class="arch-tag">default · {@render rich("[f#651]")}</em>
										</div>
										<small>node/src/rust/consensus/casper/</small>
										<p>Casper engine, block processor, proposer, existing APIs, storage cleanup</p>
									</div>
									<div class="arch-box arch-cordial">
										<div class="arch-head">
											<Icon icon="iconoir:git-merge" width="18" />
											<strong>Cordial adapter</strong>
											<em class="arch-tag arch-tag-local">local only</em>
										</div>
										<small>node/…/consensus/cordial/</small>
										<p>stores blocks → orders them → runs contracts → stores receipts</p>
									</div>
								</div>
							</div>
						</div>
					{:else if slide.id === "f-lifecycle"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Node runtime · try it",
										"Each adapter moves",
										"through six phases."
									)}
								</div>
								{@render ownerChip("mine", "[f#651] · Phase · RuntimeControl")}
							</header>
							<div class="lc-layout">
								<div class="quorum-panel">
									<div class="lc-track" role="list" aria-label="Phases">
										{#each phaseOrder as p (p)}
											<span role="listitem" class="lc-phase" class:lc-active={phase === p}>{p}</span
											>
										{/each}
										<span class="lc-ends">
											<span
												role="listitem"
												class="lc-phase lc-stopped"
												class:lc-active={phase === "Stopped"}>Stopped</span
											>
											<span
												role="listitem"
												class="lc-phase lc-failed"
												class:lc-active={phase === "Failed"}>Failed</span
											>
										</span>
									</div>
									<p class="lc-now" aria-live="polite">
										Phase: <strong>{phase}</strong>{failing && phase === "Draining"
											? " (adapter failed)"
											: ""}
									</p>
									<div class="preset-row">
										{#each phaseActions as action (action.label)}
											<button
												type="button"
												class:lc-bad={action.fail}
												onclick={() => runPhaseAction(action)}
											>
												{action.label}
											</button>
										{/each}
									</div>
									<ol class="lc-log">
										{#each phaseLog as entry (entry.key)}
											<li class:lc-log-bad={entry.bad}>
												<strong>{entry.text}</strong>
												<small>{entry.code}</small>
											</li>
										{/each}
									</ol>
								</div>
								<div class="quorum-result">
									<h3 class="box-title">What ConsensusHandle returns in {phase}</h3>
									{#each phaseCalls as c (c.call)}
										<div class="lc-call">
											<code>{c.call}</code>
											<span class:q-ok={c.ok} class:q-bad={!c.ok && c.result.startsWith("Err")}
												>{c.result}</span
											>
										</div>
									{/each}
									<p class="matrix-hint">
										This table assumes that the protocol supports each command. If the protocol does
										not support a command, the handle returns UnsupportedCapability, or Stopped
										after draining starts.
									</p>
									{@render codeCard({
										lang: "rust",
										label: "RuntimeControl::ready",
										file: "consensus/api/src/lib.rs",
										code: `pub fn ready(&self) {
    self.status.send_if_modified(|status| {
        if status.phase == Phase::Bootstrapping
            && !*self.shutdown.borrow()
        {
            status.phase = Phase::Ready;
            true
        } else {
            false
        }
    });
}`,
										gloss:
											"An adapter can only announce readiness while it is bootstrapping and not shutting down."
									})}
								</div>
							</div>
						</div>
					{:else if slide.id === "c-flow"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Cordial · data flow",
										"Cordial orders blocks,",
										"then contracts run."
									)}
								</div>
								<span class="status-pill status-local">
									<Icon icon="iconoir:warning-triangle" width="14" /> Local prototype · not in any PR
								</span>
							</header>
							<div class="pipeline" style="--gaps:4">
								{#each cordialFlow as step, index (step.title)}
									<div class="pipe-step" class:pipe-final={index === cordialFlow.length - 1}>
										<Icon icon={step.icon} width="22" />
										<strong>{step.title}</strong>
										<small>{step.sub}</small>
									</div>
									{#if index < cordialFlow.length - 1}
										<span class="pipe-arrow" aria-hidden="true"
											><Icon icon="iconoir:arrow-right" width="20" /></span
										>
									{/if}
								{/each}
							</div>
							<div class="thm-layout">
								<ol class="thm-points">
									<li>
										<span>01</span>
										<p>
											The store saves blocks and publishes their order in separate transactions.
											After a crash, the stored order can lag behind the stored blocks. So at
											startup the adapter calls advance_output before it reports ready.
										</p>
									</li>
									<li>
										<span>02</span>
										<p>
											CommittedRholang runs only stored, ordered blocks. On restart, the store
											checks that the receipts are in sequence and that each pre-state root matches
											the previous post-state root.
										</p>
									</li>
								</ol>
								{@render codeCard({
									lang: "rust",
									label: "DurableBlocklace::advance_output (trimmed)",
									file: "consensus/cordial/cordial-consensus/src/store.rs:740",
									code: `pub fn advance_output(&mut self) -> Result<usize, Error> {
    let output = self.native_output()?;           // weighted_tau(..)
    if !output.starts_with(&self.output) {
        self.poisoned = true;
        return Err(Error::Corrupt(
            "native output attempted to replace a committed prefix".into(),
        ));
    }
    // … then write the new entries and the count in one LMDB transaction
}`,
									gloss:
										"The ordered list can only grow. If a new list does not start with the stored one, the store stops."
								})}
							</div>
						</div>
					{:else if slide.id === "c-scope"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Cordial · scope and tests",
										"The prototype has a narrow scope,",
										"and it passed its local tests."
									)}
								</div>
								{@render ownerChip("mine", "local branch · 10-04 to 10-05 · issue [fi#625]")}
							</header>
							<blockquote>
								“Status: local implementation, not production-qualified.” From
								consensus/cordial/INTEGRATION-PROFILE.md on my local branch.
							</blockquote>
							<div class="caveat-grid">
								{#each cordialScope as c (c.t)}
									<article class="caveat-card">
										<Icon icon="iconoir:check-circle" width="18" />
										<h3>{c.t}</h3>
										<p>{c.d}</p>
									</article>
								{/each}
							</div>
							<div class="stats-grid cols-3">
								<article class="stat-tile stat-proof">
									<strong>3 / 3</strong>
									<span>multi-process Cordial network tests pass</span>
									<small>consensus_cordial · 4.89 s · on my machine</small>
								</article>
								<article class="stat-tile">
									<strong>123 / 124</strong>
									<span>Casper integration tests pass</span>
									<small>1 error: my machine's 8 GB memory limit stopped a load test</small>
								</article>
								<article class="stat-tile">
									<strong>~31.9k</strong>
									<span>lines of Cordial core</span>
									<small>imported from cordial-f1r3node at a pinned revision</small>
								</article>
							</div>
							<p class="slide-foot">
								The branch has 207 files, +47,191 / −1,846 against dev, including the imported core.
								I did not run the Casper suite on unchanged dev for comparison.
							</p>
						</div>
					{:else if slide.id === "o-dag"}
						<div class="slide-inner">
							<header class="thm-header">
								<div>
									{@render heading(
										"Other node fixes · bounded memory",
										"The node now keeps only recent blocks in memory,",
										"so memory use stays flat."
									)}
								</div>
								{@render ownerChip(
									"shared",
									"[f#949] · 24 of 37 commits mine · merged 11-11 · fixes [fi#933]"
								)}
							</header>
							<div class="dag-layout">
								<div
									class="dag-chart"
									role="img"
									aria-label="Memory growth per block: 2,575 bytes before the change, 12 bytes after it with a 100-height window"
								>
									<h3 class="box-title">Memory growth per block, from the PR</h3>
									<div class="dag-row">
										<span>Before</span>
										<div class="dag-track"><i class="dag-bar dag-before" style="--w:100%"></i></div>
										<strong>2,575 B</strong>
									</div>
									<div class="dag-row">
										<span>After</span>
										<div class="dag-track">
											<i class="dag-bar dag-after" style={`--w:${(12 / 2575) * 100}%`}></i>
										</div>
										<strong>12 B</strong>
									</div>
									<small
										>The PR measured the growth with a 100-height window. Memory use stayed flat
										over 44,800 blocks.</small
									>
								</div>
								<ul class="plain-list">
									<li>
										The node kept its whole block DAG (directed acyclic graph of blocks) in memory,
										so memory grew with every block.
									</li>
									<li>
										Now it keeps only heights <b>max(0, F − W) to H</b> in memory. F is the finalized
										height, W is the window (casper.dag-hot-window-depth, default 1,024), and H is the
										newest height.
									</li>
									<li>
										The node serves older blocks from LMDB indexes. It writes each index entry in
										the same transaction as the block data.
									</li>
									<li>
										My commits: the design, atomic storage transactions, the bounded index, three
										correctness fixes, and measurements over restarts and long runs. The change
										breaks the storage format and has no migration.
									</li>
								</ul>
							</div>
						</div>
					{:else if slide.id === "o-misc"}
						<div class="slide-inner">
							{@render heading(
								"Other node fixes",
								"Three smaller fixes:",
								"fork recovery, CI trust and strict parameters."
							)}
							<div class="work-grid">
								<article class="work-card">
									{@render ownerChip("mine", "[f#63] · +889 / −14 · merged 07-09")}
									<h3>Recovery from a minority fork</h3>
									<p>
										A validator could get stuck building on a stale minority fork, a short branch
										that the rest of the network had left. Now the validator leaves the running
										state, restarts initialization, and requests the ApprovedBlock from its peers to
										rebuild from the majority chain. This fixes {@render rich("[fi#21]")}. The PR
										also adds Rholang regression tests for {@render rich("[fi#5]")}.
									</p>
									<small>I wrote the fix in April–June, then rebased it and fixed CI in July.</small
									>
								</article>
								<article class="work-card">
									{@render ownerChip("shared", "my 2 commits in [f#1123] · merged 11-24")}
									<h3>CI trust for pull requests from forks</h3>
									<p>
										The CI cleanup job for pull requests from forks now trusts only pinned signers,
										listed in .github/cbc-allowed-signers. A test script checks this trust setup,
										and the merge-queue rules protect the signer list.
									</p>
									<small>Commits {@render rich("[fc:0c4cb363a] and [fc:75722c287]")}.</small>
								</article>
								<article class="work-card">
									{@render ownerChip("shared", "my 2 commits in [f#1212] · merged 12-02")}
									<h3>Stricter consensus parameters</h3>
									<p>
										Commit {@render rich("[fc:63507873d]")} reads the consensus parameters with one strict
										six-field decoder. This change breaks compatibility: operators must regenerate genesis
										(the first block). Commit
										{@render rich("[fc:95511eda1]")} rejects a quarantine-length query result that mixes
										an integer with parallel Rholang terms, and adds evidence in TLA+ and Rocq, two formal
										proof tools.
									</p>
									<small>Both commits are in a merged PR.</small>
								</article>
							</div>
						</div>
					{:else if slide.id === "status"}
						<div class="slide-inner">
							{@render heading("Status on 2026-12-02", "What is merged,", "open, or local only.")}
							<div class="status-board">
								{#each statusRows as row (row.pr + row.name)}
									<article class="status-row" class:status-mine={row.mine}>
										<span class="status-item">{row.item}</span>
										<div class="status-main">
											<strong>{row.name}</strong>
											<small>{@render rich(row.who)}</small>
										</div>
										<span class="status-pr">{@render rich(row.pr)}</span>
										<span
											class="status-pill"
											class:status-open={row.kind === "open"}
											class:status-local={row.kind === "local"}
										>
											<Icon
												icon={row.kind === "merged"
													? "iconoir:check"
													: row.kind === "open"
														? "iconoir:git-pull-request"
														: "iconoir:warning-triangle"}
												width="13"
											/>
											{row.status}
										</span>
									</article>
								{/each}
							</div>
						</div>
					{:else if slide.id === "caveats"}
						<div class="slide-inner">
							{@render heading("Limits", "What the proofs", "do not cover.")}
							<div class="caveat-grid">
								{#each caveats as c (c.t)}
									<article class="caveat-card">
										<Icon icon="iconoir:info-circle" width="18" />
										<h3>{c.t}</h3>
										<p>{c.d}</p>
									</article>
								{/each}
							</div>
						</div>
					{:else if slide.id === "next"}
						<div class="slide-inner">
							{@render heading(
								"Next steps",
								"Next, I will merge the runtime,",
								"then open Cordial as its own PR."
							)}
							<div class="next-grid">
								{#each nextSteps as col, index (col.h)}
									<article class="next-col" style={`--next:${index}`}>
										<h3>{@render rich(col.h)}</h3>
										<ul>
											{#each col.items as item (item)}
												<li>{@render rich(item)}</li>
											{/each}
										</ul>
									</article>
								{/each}
							</div>
							<p class="slide-foot">
								The production checks come from consensus/cordial/INTEGRATION-PROFILE.md.
							</p>
						</div>
					{:else if slide.id === "close"}
						<div class="cover-grid" aria-hidden="true"></div>
						<div class="close-layout">
							<div class="close-mark" aria-hidden="true">∎</div>
							<p class="deck-kicker"><span></span> Thank you</p>
							<h2 class="close-title">Questions?</h2>
							<div class="close-summary">
								<span
									><b>Lean</b> Two quorums always share an honest validator, and each wave has at most
									one final leader.</span
								>
								<span
									><b>Rust core</b> Vote decisions return checkable certificates ({@render rich(
										"[c#249]"
									)}).</span
								>
								<span
									><b>Node</b> One adapter interface for any consensus protocol ({@render rich(
										"[f#651]"
									)}, open).</span
								>
								<span><b>Cordial</b> Contracts run only after ordering (local prototype).</span>
								<span
									><b>Memory</b> Growth per block fell from 2,575 to 12 bytes ({@render rich(
										"[f#949]"
									)}, co-authored).</span
								>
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

	.ci-badges {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
	}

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
		word-spacing: 0.18em;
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

	/* ── quorum playground ─────────────────────────────── */

	.preset-row {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
	}

	.preset-row button,
	.rule-toggle button {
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

	.preset-row button:hover {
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

	.caveat-grid {
		display: grid;
		gap: 0.8rem;
		grid-template-columns: repeat(auto-fit, minmax(min(100%, 17rem), 1fr));
	}

	.caveat-card {
		display: grid;
		gap: 0.5rem;
		align-content: start;
		border: 1px solid var(--deck-line);
		border-radius: 1.2rem;
		background: var(--deck-panel);
		padding: 1rem;
	}

	.caveat-card h3 {
		font-size: 1.02rem;
		font-weight: 800;
	}

	.caveat-card p {
		color: var(--deck-muted);
		font-size: 0.88rem;
		line-height: 1.5;
	}

	.caveat-card {
		color: var(--deck-cyan);
	}

	.caveat-card h3 {
		color: var(--deck-ink);
	}

	/* ── before / after · verify box ─────────────────────────────── */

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

	/* ── merge visual · τ credit ─────────────────────────────── */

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

	/* ── shared helpers ─────────────────────────────── */

	.stack {
		display: grid;
		gap: 1rem;
		align-content: start;
	}

	.box-title {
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

	.quorum-layout,
	.integrate-layout,
	.boundary-layout,
	.lc-layout,
	.dag-layout {
		display: grid;
		gap: 1.2rem;
		align-items: start;
	}

	.quorum-layout > *,
	.integrate-layout > *,
	.boundary-layout > *,
	.lc-layout > *,
	.dag-layout > * {
		min-width: 0;
	}

	.dag-layout {
		align-items: start;
	}

	.status-open {
		background: rgba(246, 201, 107, 0.14);
		color: var(--deck-amber);
	}

	.status-local {
		background: rgba(251, 113, 133, 0.14);
		color: var(--deck-rose);
	}

	/* ── pipeline (thread · Cordial flow) ─────────────────────────────── */

	.pipeline {
		display: grid;
		gap: 0.5rem;
		align-items: stretch;
	}

	.pipe-step {
		position: relative;
		display: grid;
		gap: 0.3rem;
		align-content: start;
		justify-items: start;
		border: 1px solid rgba(111, 229, 236, 0.3);
		border-radius: 1.1rem;
		background: rgba(111, 229, 236, 0.06);
		padding: 0.9rem;
		color: var(--deck-cyan);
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

	/* ── timeline ─────────────────────────────── */

	.tl-board {
		display: grid;
		gap: 0.6rem;
	}

	.tl-months,
	.tl-lane {
		display: grid;
		grid-template-columns: 8.5rem repeat(7, minmax(0, 1fr));
		gap: 0.45rem;
	}

	.tl-months span {
		border-bottom: 2px solid var(--deck-line);
		padding-bottom: 0.3rem;
		color: var(--deck-cyan);
		font-family: var(--font-display);
		font-size: 0.95rem;
		font-weight: 900;
	}

	.tl-months span:first-child {
		border: 0;
	}

	.tl-lane {
		border-top: 1px solid var(--deck-line);
		padding-top: 0.6rem;
	}

	.tl-repo {
		display: grid;
		align-content: start;
		gap: 0.2rem;
	}

	.tl-repo strong {
		font-family: var(--mono);
		font-size: 0.8rem;
		overflow-wrap: anywhere;
	}

	.tl-repo small {
		color: var(--deck-muted);
		font-size: 0.7rem;
		line-height: 1.35;
	}

	.tl-cell {
		display: grid;
		gap: 0.35rem;
		align-content: start;
		min-width: 0;
	}

	.tl-month-label {
		display: none;
		color: var(--deck-cyan);
		font-family: var(--font-display);
		font-size: 0.85rem;
		font-weight: 900;
	}

	.tl-item {
		display: grid;
		gap: 0.1rem;
		border-left: 3px solid var(--deck-faint);
		border-radius: 0 0.6rem 0.6rem 0;
		padding: 0.3rem 0.45rem;
	}

	.tl-item strong {
		font-size: 0.74rem;
		line-height: 1.25;
	}

	.tl-item small {
		color: var(--deck-muted);
		font-family: var(--mono);
		font-size: 0.62rem;
		overflow-wrap: anywhere;
	}

	.tl-date {
		margin-right: 0.35rem;
		color: var(--deck-muted);
		font-family: var(--mono);
		font-size: 0.62rem;
		font-weight: 800;
	}

	.tl-mine {
		border-left-color: var(--proof);
		background: rgba(94, 230, 168, 0.11);
	}

	.tl-shared {
		border-left-color: var(--deck-cyan);
		background: rgba(111, 229, 236, 0.09);
	}

	.tl-open {
		border-left-color: var(--deck-amber);
		background: rgba(246, 201, 107, 0.09);
	}

	.tl-local {
		border-left-color: var(--deck-rose);
		background: rgba(251, 113, 133, 0.08);
	}

	.tl-review {
		border-left-color: rgba(255, 255, 255, 0.28);
		background: rgba(255, 255, 255, 0.03);
	}

	.tl-review strong,
	.tl-quiet strong {
		color: var(--deck-muted);
		font-weight: 600;
	}

	.tl-quiet {
		border-left: 3px dashed rgba(255, 255, 255, 0.18);
		background: transparent;
	}

	.tl-empty {
		opacity: 0.7;
	}

	.tl-legend {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem 1.1rem;
		color: var(--deck-muted);
		font-size: 0.74rem;
	}

	.tl-legend span {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
	}

	.tl-key {
		display: inline-block;
		width: 0.9rem;
		height: 0.9rem;
		border-left-width: 3px;
		border-radius: 0.2rem;
	}

	/* ── architecture ─────────────────────────────── */

	.arch {
		display: grid;
		gap: 0.45rem;
		width: 100%;
		max-width: 62rem;
		margin: 0 auto;
	}

	.arch-box {
		display: grid;
		gap: 0.5rem;
		min-width: 0;
		border: 1px solid var(--deck-line);
		border-radius: 1.1rem;
		background: var(--deck-panel);
		padding: 0.8rem 1rem;
	}

	.arch-head {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.35rem 0.6rem;
	}

	.arch-head strong {
		font-family: var(--mono);
		font-size: 0.95rem;
	}

	.arch-head small {
		color: var(--deck-muted);
		font-size: 0.74rem;
	}

	.arch-host {
		border-color: rgba(111, 229, 236, 0.35);
		color: var(--deck-cyan);
	}

	.arch-ins {
		display: grid;
		gap: 0.35rem;
	}

	.arch-ins span {
		border-radius: 0.6rem;
		background: rgba(0, 0, 0, 0.25);
		padding: 0.35rem 0.6rem;
		color: var(--deck-muted);
		font-size: 0.8rem;
		overflow-wrap: anywhere;
	}

	.arch-ins b {
		color: var(--deck-ink);
		font-family: var(--mono);
		font-weight: 700;
	}

	.arch-runtime {
		border-color: rgba(94, 230, 168, 0.45);
		background: rgba(94, 230, 168, 0.07);
		color: var(--proof);
	}

	.arch-chips {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
	}

	.arch-chips span {
		border: 1px solid rgba(94, 230, 168, 0.3);
		border-radius: 999px;
		padding: 0.25rem 0.65rem;
		color: var(--deck-ink);
		font-size: 0.74rem;
		font-weight: 700;
	}

	.arch-flow {
		position: relative;
		display: flex;
		align-items: center;
		min-height: 2.1rem;
		padding-left: 2.2rem;
	}

	.arch-flow i {
		position: absolute;
		top: 0;
		bottom: 0;
		left: 1.2rem;
		width: 2px;
		background: linear-gradient(var(--deck-cyan), var(--proof));
	}

	.arch-flow i::after {
		content: "";
		position: absolute;
		top: 0;
		left: -3px;
		width: 8px;
		height: 8px;
		border-radius: 50%;
		background: var(--proof);
		box-shadow: 0 0 10px var(--proof);
		animation: archPulse 1.8s linear infinite;
	}

	.arch-flow small {
		color: var(--deck-muted);
		font-family: var(--mono);
		font-size: 0.7rem;
	}

	.arch-adapters {
		display: grid;
		gap: 0.6rem;
	}

	.arch-casper {
		border-color: rgba(245, 165, 107, 0.45);
		background: rgba(245, 165, 107, 0.06);
		color: var(--rust);
	}

	.arch-cordial {
		border: 1.5px dashed rgba(251, 113, 133, 0.55);
		background: rgba(251, 113, 133, 0.04);
		color: var(--deck-rose);
	}

	.arch-tag {
		margin-left: auto;
		border-radius: 999px;
		background: rgba(245, 165, 107, 0.18);
		padding: 0.15rem 0.55rem;
		color: var(--rust);
		font-size: 0.66rem;
		font-style: normal;
		font-weight: 800;
		letter-spacing: 0.08em;
		text-transform: uppercase;
	}

	.arch-tag-local {
		background: rgba(251, 113, 133, 0.16);
		color: var(--deck-rose);
	}

	.arch-box > small {
		color: var(--deck-faint);
		font-family: var(--mono);
		font-size: 0.7rem;
		overflow-wrap: anywhere;
	}

	.arch-box > p {
		color: var(--deck-muted);
		font-size: 0.84rem;
		line-height: 1.45;
	}

	/* ── lifecycle stepper ─────────────────────────────── */

	.lc-track {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.4rem;
	}

	.lc-phase {
		border: 1px solid var(--deck-line);
		border-radius: 999px;
		padding: 0.35rem 0.7rem;
		color: var(--deck-muted);
		font-family: var(--mono);
		font-size: 0.76rem;
		transition:
			background 200ms ease,
			color 200ms ease;
	}

	.lc-phase.lc-active {
		border-color: var(--proof);
		background: var(--proof);
		color: #06261a;
		font-weight: 800;
	}

	.lc-ends {
		display: inline-flex;
		gap: 0.4rem;
	}

	.lc-failed.lc-active {
		border-color: var(--deck-rose);
		background: var(--deck-rose);
		color: #2a0710;
	}

	.lc-now {
		color: var(--deck-muted);
		font-size: 0.9rem;
	}

	.lc-now strong {
		color: var(--deck-ink);
		font-family: var(--mono);
	}

	.preset-row button.lc-bad {
		border-color: rgba(251, 113, 133, 0.4);
		color: var(--deck-rose);
	}

	.lc-log {
		display: grid;
		gap: 0.35rem;
		align-content: start;
		min-height: 8rem;
	}

	.lc-log li {
		display: grid;
		border-left: 3px solid var(--proof);
		padding-left: 0.6rem;
		animation: logIn 300ms ease both;
	}

	.lc-log strong {
		font-family: var(--mono);
		font-size: 0.8rem;
	}

	.lc-log small {
		color: var(--deck-muted);
		font-size: 0.74rem;
	}

	.lc-log li.lc-log-bad {
		border-color: var(--deck-rose);
	}

	.lc-call {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
		gap: 0.3rem 0.8rem;
		border-bottom: 1px solid var(--deck-line);
		padding-bottom: 0.45rem;
		font-family: var(--mono);
		font-size: 0.8rem;
	}

	.lc-call code {
		color: var(--deck-cyan);
	}

	/* ── bounded DAG ─────────────────────────────── */

	.dag-chart {
		display: grid;
		gap: 0.9rem;
		align-content: start;
		border: 1px solid var(--deck-line);
		border-radius: 1.3rem;
		background: var(--deck-panel);
		padding: 1.1rem;
	}

	.dag-row {
		display: grid;
		grid-template-columns: 6rem minmax(0, 1fr) 4.6rem;
		gap: 0.7rem;
		align-items: center;
	}

	.dag-row span {
		font-size: 0.84rem;
		font-weight: 700;
	}

	.dag-row strong {
		font-family: var(--mono);
		font-size: 0.86rem;
		text-align: right;
	}

	.dag-track {
		overflow: hidden;
		height: 1.6rem;
		border-radius: 0.5rem;
		background: rgba(255, 255, 255, 0.06);
	}

	.dag-bar {
		display: block;
		width: max(var(--w), 4px);
		height: 100%;
		border-radius: 0.5rem;
	}

	.is-active .dag-bar {
		animation: dagGrow 1.2s cubic-bezier(0.22, 1, 0.36, 1) both;
	}

	.dag-before {
		background: linear-gradient(90deg, #c2415a, var(--deck-rose));
	}

	.dag-after {
		background: var(--proof);
		box-shadow: 0 0 12px var(--proof);
	}

	.dag-chart small {
		color: var(--deck-faint);
		font-size: 0.76rem;
	}

	/* ── other work cards ─────────────────────────────── */

	.work-grid {
		display: grid;
		gap: 1rem;
		grid-template-columns: repeat(auto-fit, minmax(min(100%, 18rem), 1fr));
	}

	.work-card {
		display: grid;
		gap: 0.7rem;
		align-content: start;
		border: 1px solid var(--deck-line);
		border-radius: 1.3rem;
		background: var(--deck-panel);
		padding: 1.1rem;
	}

	.work-card h3 {
		font-family: var(--font-display);
		font-size: 1.25rem;
		font-weight: 900;
	}

	.work-card p {
		color: var(--deck-muted);
		font-size: 0.9rem;
		line-height: 1.55;
	}

	.work-card small {
		color: var(--deck-faint);
		font-size: 0.76rem;
		line-height: 1.45;
	}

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

	.assume-grid {
		display: grid;
		gap: 0.8rem;
		grid-template-columns: repeat(auto-fit, minmax(min(100%, 17rem), 1fr));
	}

	.assume-card {
		display: grid;
		gap: 0.5rem;
		align-content: start;
		border: 1px solid var(--deck-line);
		border-radius: 1.2rem;
		background: var(--deck-panel);
		padding: 1rem;
	}

	.assume-card h3 {
		font-size: 1.02rem;
		font-weight: 800;
	}

	.assume-card p {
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

	.wcert-buttons button {
		border: 1px solid var(--deck-line);
		border-radius: 999px;
		background: rgba(255, 255, 255, 0.05);
		padding: 0.45rem 0.85rem;
		color: var(--deck-ink);
		font-size: 0.8rem;
		font-weight: 700;
	}

	.wcert-buttons button:hover {
		border-color: var(--proof);
		background: rgba(94, 230, 168, 0.12);
	}

	/* ── links and agenda jump ─────────────────────────────── */

	a.ref {
		color: inherit;
		font-weight: 700;
		text-decoration: underline;
		text-decoration-color: rgba(111, 229, 236, 0.55);
		text-decoration-thickness: 1px;
		text-underline-offset: 2px;
		transition: color 150ms ease;
	}

	a.ref:hover,
	a.ref:focus-visible {
		color: var(--deck-cyan);
		text-decoration-color: currentColor;
	}

	.agenda-jump {
		display: grid;
		gap: 0.35rem;
		padding: 0;
		color: inherit;
		text-align: left;
	}

	.agenda-jump:hover strong,
	.agenda-jump:focus-visible strong {
		color: var(--deck-cyan);
	}

	/* ── section link, PR layout ─────────────────────────────── */

	.why-link {
		position: relative;
		z-index: 2;
		display: flex;
		flex-wrap: wrap;
		gap: 0.2rem 0.5rem;
		align-items: baseline;
		max-width: 86rem;
		margin: 0 auto 0.7rem;
		border-left: 3px solid var(--deck-cyan);
		border-radius: 0 0.8rem 0.8rem 0;
		background: rgba(111, 229, 236, 0.07);
		padding: 0.4rem 0.8rem;
		color: var(--deck-muted);
		font-size: 0.82rem;
		line-height: 1.5;
	}

	.why-link span {
		color: var(--deck-cyan);
		font-size: 0.66rem;
		font-weight: 900;
		letter-spacing: 0.16em;
		text-transform: uppercase;
	}

	.why-link b {
		color: var(--deck-ink);
	}

	.why-link + .slide-inner {
		min-height: auto;
	}

	.mv-lane i.mv-other {
		background: rgba(255, 255, 255, 0.08);
		color: var(--deck-muted);
	}

	.cols-4 .stat-tile {
		padding: 0.8rem 1rem;
	}

	.cols-4 .stat-tile strong {
		font-size: clamp(1.8rem, 2.6vw, 2.4rem);
	}

	.slide-lean-stats .contrib-bars {
		gap: 0.4rem;
	}

	.slide-lean-stats .contrib-track {
		height: 1rem;
	}

	/* ── responsive ─────────────────────────────── */

	@media (min-width: 1000px) {
		.thm-layout {
			grid-template-columns: minmax(0, 0.85fr) minmax(0, 1.15fr);
		}

		.thm-layout.thm-wide {
			grid-template-columns: minmax(0, 1fr);
		}

		.thm-wide .thm-points {
			grid-template-columns: repeat(3, minmax(0, 1fr));
			gap: 1.2rem;
		}

		.thm-wide .thm-points p {
			font-size: 0.9rem;
		}

		.thm-wide .thm-code {
			grid-template-columns: repeat(2, minmax(0, 1fr));
			align-items: start;
		}

		.quorum-layout,
		.lc-layout,
		.dag-layout,
		.arch-adapters {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}

		.integrate-layout,
		.boundary-layout {
			grid-template-columns: minmax(0, 1fr) minmax(0, 1.1fr);
		}

		.status-board {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}

		.slide-plan .agenda-grid {
			grid-template-columns: repeat(3, minmax(0, 1fr));
		}

		.stats-grid.cols-4 {
			grid-template-columns: repeat(4, minmax(0, 1fr));
		}

		.stats-grid.cols-3 {
			grid-template-columns: repeat(3, minmax(0, 1fr));
		}

		.before-after {
			grid-template-columns: 1fr auto 1fr;
		}

		.pipeline {
			grid-template-columns: repeat(var(--gaps), minmax(0, 1fr) auto) minmax(0, 1fr);
		}

		.pipe-arrow {
			rotate: 0deg;
		}
	}

	@media (max-width: 999px) {
		:global(.ba-arrow) {
			rotate: 90deg;
		}

		.tl-months {
			display: none;
		}

		.tl-lane {
			grid-template-columns: minmax(0, 1fr);
		}

		.tl-cell {
			grid-template-columns: 2.6rem minmax(0, 1fr);
			column-gap: 0.5rem;
		}

		.tl-month-label {
			display: block;
			grid-row: 1 / span 6;
		}

		.tl-item {
			grid-column: 2;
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
			grid-template-columns: 1fr 3rem;
		}

		.contrib-file {
			grid-column: 1 / -1;
		}

		.proof-steps li {
			grid-template-columns: 2.4rem 1fr;
		}

		.proof-tag {
			grid-column: 2;
			justify-self: start;
		}

		.matrix {
			grid-template-columns: 3.4rem repeat(4, minmax(0, 1fr));
			gap: 0.3rem;
		}

		.dag-row {
			grid-template-columns: minmax(0, 1fr) 4rem;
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

		.ladder code {
			grid-column: 2;
			justify-self: start;
		}

		.dag-track {
			grid-column: 1 / -1;
			grid-row: 2;
		}

		.arch-tag {
			margin-left: 0;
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

	@keyframes archPulse {
		to {
			top: calc(100% - 8px);
		}
	}

	@keyframes dagGrow {
		from {
			width: 0;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.deck-track,
		.cover-turnstile,
		.lc-log li,
		.wcert-log li,
		.arch-flow i::after,
		.is-active .dag-bar,
		.q-seg,
		.q-threshold {
			animation: none;
			transition-duration: 1ms;
		}
	}
</style>
