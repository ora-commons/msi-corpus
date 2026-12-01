---
headline: Selling the Discovery Story Nobody Can Re-Run
publish_date: '2026-12-01'
lede: Anthropic is selling Claude’s cryptographic discoveries while keeping the models that found them unreleased.
pen_name: stewart-letterkenski
primary_entities:
- Anthropic
- Claude
- Cryptography Incident Review Group
- Scott Aaronson
- Nadim Kobeissi
- MIT
- Stanford
primary_themes:
- lattice cryptography
- AI-assisted cryptanalysis
- quantum-resistant encryption
- encryption vulnerabilities
- cybersecurity defenses
topic_tags:
- artificial intelligence
storyline_nexus:
- anthropic-research-into-quantum-proof-encryption
floor_values_engaged:
- value: informed_citizenship
  intensity: 0.6
- value: truthfulness
  intensity: 0.6
- value: accountability_of_power
  intensity: 0.3
framework_version: 1.1.0
generation_timestamp: '2026-12-01T05:37:31-08:00'
source_cluster_id: cluster_ap_2026-11-30_anthropic-encryption-cryptography-lattic
gdelt_event_ids: []
consensus_floor_version: v0.3.0
publication_mindspec_version: v0.3.0
license: https://creativecommons.org/publicdomain/zero/1.0/
ai_disclosure: This article was generated algorithmically by Main Street Independent from the public sources listed in its Sources section.
ai_generated: true
sources:
  count: 1
  outlets:
  - Main Street Independent
  outlet_classes:
  - other
  highest_reliability_tier: 1
  has_originating: true
  has_primary_document: false
figures_aggregate:
  count: 0
  series_ids: []
  sources: []
cross_article_links:
- slug: 2026-12-01-anthropic-releases-four-lattice-cryptography-papers-without-a-practical-exploit
  relation: extends
  strength: 1.0
  confidence: high
draft: false
---

Anthropic is selling Claude’s cryptographic discoveries while keeping the models that found them unreleased. Main Street Independent also made the error: our [30 November report](/articles/2026-11-30-anthropic-set-to-announce-a-break-in-quantum-resistant-encryption/) treated an expected practical break too much like an accomplished one, while the adjacent [report on the limits of quantum-proof standards](/articles/2026-11-30-anthropic-research-suggests-limits-to-quantum-proof-encryption-standards/) was closer to the emerging record. That was our error, and it requires a plain correction. The Cryptography Incident Review Group’s placeholder for a “forthcoming statement” fed the speculation; so did our coverage. Anthropic was carrying the extinguisher; our alarm came first.

Anthropic did say something dramatic, but it did not say deployed encryption had fallen. On Monday, the company said unreleased Claude models had helped identify a new theoretical method for attacking difficult mathematical problems used in encryption. It released four papers on lattice cryptography. In its announcement, Anthropic said the results came from “unreleased Claude models” and that “The results do not have practical, real-world consequences for today’s security systems.” Scott Aaronson had drawn the practical boundary the previous Friday: the result “will not lead to imminent danger for any currently deployed cryptosystems.” Nothing in the published record supports a claim that today’s encryption has failed.

Nadim Kobeissi, who reviewed the findings before publication, called the work a “deeply remarkable cryptographic result” and said it “seems to have been entirely discovered by prompting Claude.” His praise belongs to the mathematical discovery, not to a claim that deployed systems have failed. The mathematics is not what Anthropic is selling. The product is the origin story—the claim that unreleased Claude models can carry research toward results that human search would otherwise have found more slowly. That claim may be accurate. It is not independently audited.

The papers can be checked. The machine that produced the route cannot presently be re-run by outsiders. Those are different acts, and public technical review answers only the first. The model does not get to certify itself.

A theorem is a proposition proved under stated assumptions. An exploit is an operational procedure: it must recover a secret or forge a signature on the concrete parameters used by a particular scheme, at a resource cost an attacker could plausibly meet. One can be profound while the other remains absent. A claim that a door was opened is not evidence about the hinges, the frame, or the strike plate. Someone must show that the actual door opens under the configuration in use.

“Lattice” is not an exploit. It is a family of mathematics. Roughly, lattice-based systems protect data by relying on computational problems over high-dimensional grids that are believed difficult for today’s computers to solve. ML-KEM, the standardized system for establishing shared encryption keys, and ML-DSA, the standardized digital-signature system, rely on problems of this kind. A new theoretical method must therefore be translated before it can be called an attack: Which problem does it solve? Under which assumptions? At what cost relative to the published parameter sizes that make the deployed scheme expensive to break? A result for an ideal worst-case lattice problem does not automatically apply to the structured variant used by a particular protocol.

That distinction is not academic bookkeeping. In 2022, Wouter Castryck and Thomas Decru gave the SIKE candidate a classical key-recovery attack that took roughly an hour on one core. Ward Beullens broke the Rainbow signature scheme over a weekend on a laptop. SIKE was not a lattice scheme; it used maps between elliptic curves. Rainbow was lattice-based. Both had been candidates in the National Institute of Standards and Technology’s post-quantum process, where public cryptanalysis helped kill them before deployment. In August 2024, NIST published FIPS 203 for ML-KEM, FIPS 204 for ML-DSA, and FIPS 205 for a separate hash-based signature standard. This is what a confirmed practical break looks like: a procedure somebody else can run against the actual system.

The four Anthropic papers meet the first bar for a theoretical result because they are public and their mathematical steps can be inspected. Kobeissi and the recently formed Cryptography Incident Review Group, whose members include cryptographers from MIT, Stanford, and other research institutions, had already read the findings before publication. That is serious scrutiny, though it is the beginning of scrutiny rather than a substitute for it.

A practical-break claim requires the second bar: an attack against the deployed parameters, with its resource requirements stated. The origin claim requires a third bar: evidence that the model actually produced the route rather than merely reproducing familiar material or supplying a fragment that human researchers completed. Mathematical validity, operational exploitability, and provenance are three separate questions. Reviewing the papers cannot establish the third.

The old protocol parable is useful here. Needham–Schroeder, published in 1978, was widely assumed sound until Gavin Lowe’s 1995 attack exposed a flaw in the seventeen-year-old design. The lesson was not that an imperfect protocol had briefly failed in practice. It was that a system can work and still lack an established proof of its security. In my father’s workshop, a repair you could not repeat was not yet a repair; it was a story about a repair. A model-assisted discovery enters the same category until the path can be inspected and rerun.

My father kept his job at Manitoba Rolling Mills when Gerdau bought the plant in 1995, while several of my uncles did not. He remained on the bar mill for another sixteen years and retired in 2011 on a reduced pension. The machines were not mysterious forces; ownership and production decisions changed who could make plans and who absorbed the consequences. The analogous danger in cryptanalysis is not that models are autonomous monsters. It is that a small number of private owners of capable models and compute could become the only institutions able to exercise a tool for finding flaws in everyone else’s infrastructure. Public research capacity is the counterweight.

What would make the model-origin claim inspectable? The record would need to identify the model versions, the prompts, the sampling settings, the tools available to the system, the relevant transcripts, and the human interventions. It would need to distinguish steps proposed by the model from steps supplied by researchers. It would need to establish whether the theorem was already present in literature the model could have seen. And it would need enough published detail, and access to enough independent computing, for others to reproduce the research trajectory and test the result against the parameters in the papers.

Without that record, the claim belongs in the marketing file, not the literature. The theorem can enter the literature without the model-origin claim becoming an independently verified fact about how the theorem was found. A publicity benefit is not, by itself, proof of deception; our error did not require Anthropic to have committed one.

Anthropic’s disclosure record matters because the pattern is cumulative. In July, the company said Claude had found mathematical flaws in cryptographic algorithms. The week before this announcement, [an Anthropic employee said a chatbot had produced a Riemann-hypothesis proof](/articles/2026-11-20-anthropic-employee-says-chatbot-produced-riemann-hypothesis-proof/), but the claim did not come with the published proof required for the ordinary line-by-line check. Taken one at a time, each announcement can be confined to its stated limits. Taken together, they form a cadence, with the model’s role at the centre of the story. It would be unfair to call every item fabrication. It is fair to separate the mathematical result, the practical consequence, and the claim about the machine.

John Kenneth Galbraith called the bezzle the interval in which the embezzler has the gain and the victim has not yet noticed the loss. An unverifiable capability claim is a perfect bezzle asset: the instrument cannot be audited until it ships, while the story can circulate now. That helps explain why the origin narrative travels farther than the theorem. It does not establish fraud. It establishes the commercial value of leaving a claim in that interval.

The Cryptography Incident Review Group reached the correspondingly practical conclusion: “This collaboration should be part of a broader investment in cryptanalysis and in the design of more resilient cryptographic systems.” That direction deserves support. When firms with the most to gain from fear also control the instruments of examination, the public has outsourced the examiner to the examined. Anthropic gained publicity and a capability halo from this announcement. The public gained a theoretical result and a reminder that independent cryptanalysis cannot be rented from the company whose announcement is being examined.

Lee Vinsel coined “criti-hype” for criticism that repeats a booster’s capability claim while attacking it. The symmetrical rule here is straightforward: review the mathematics as mathematics; require a running attack for a claim of breakage; require process evidence for a claim about the machine. A critic cannot repeat the miracle because the miracle is convenient. Nor can the critic dismiss the mathematics merely because no ciphertext fell today.

Cory Doctorow’s method in *The Internet Con* is to replace an abstraction with the mechanism that produced it. Here the mechanism is not “AI cracked encryption.” It is model-assisted exploration producing candidate mathematical steps; researchers checking, rejecting, combining, and extending those steps; and analysts then asking whether the resulting theorem reaches deployed parameters at an operational cost. That is more interesting than the miracle, not less. The engineering discipline is to read what the system did, not what the demonstration said it meant.

The quantum deadline deserves honest handling because it is real and because the reality gives every announcement useful material. It is fair to grant the premise: a sufficiently large quantum computer running Shor’s algorithm could break the number-theory problems underlying today’s widely used public-key systems. Today’s quantum computers cannot do that. Nor has Anthropic’s lattice work supplied a date for the danger.

The prudent response has long been to migrate public-key systems to vetted post-quantum standards and to assume that adversaries can record encrypted traffic while waiting for the machines capable of reading it—“harvest now, decrypt later.” The four papers do not accelerate that timetable. They also do not provide a reason to delay it. The lattice result is not a countdown clock. It is evidence that cryptanalysis can be helped by a new computational instrument, which is a reason to strengthen cryptanalysis and standards rather than mistake a theorem for a ticking date.

It is fair that companies need secrecy for some discoveries. An unpublished weakness disclosed prematurely can help an attacker; peer review takes time; models and compute cost money. The remedy is not compulsory candour about every intermediate step. It is protected review windows tied to operational consequence, notification of affected vendors and standards bodies, and coordinated disclosure when a practical attack exists. Capability claims capable of moving security budgets and markets should arrive with the model checkpoint or API endpoint, prompts, sampling settings, tool configuration, and transcripts needed for independent reproduction, as far as safety permits. The four papers do not require an emergency response because there is no practical exploit. Reporters should say “theoretical advance” when that is what the papers contain.

Ottawa’s answer should be public verification capacity, not a national chatbot: fund academic cryptanalysis labour and independent computing, and create standing arrangements among researchers, government security offices, and standards bodies for protected disclosure and replication. A national chatbot would be expensive and would still make Canada dependent on private model builders. Verification should not be a privilege purchased from the owner of the alleged weakness; the gap is cheap to close while it is still a gap.

A break you can run is cryptography. A story about a break you are asked to take on faith is a product, and this one is shipping.

Our earlier headline broke before the mathematics did. The papers had not; neither had encryption.

## Sources

### src_001 — Main Street Independent, other, Tier 1, originating
**Title:** ## Anthropic releases four lattice-cryptography papers without a practical exploit
**URL:** https://mainstreetindependent.com/articles/2026-12-01-anthropic-releases-four-lattice-cryptography-papers-without-a-practical-exploit/
