# SIG-P4B 2026-11-30 — Session Notes

Participants:
  - Matthew McDowell-Sweet (UTC)
  - rafa (UTC+1)
  - Will Binns
  - ComplexSy
  - Josh c | UTC -4
  - seref
  - alex.eth | UTC-4/5

---

## 📖 The Reading
Not clearly identified in the discussion. This session was not a conventional reading discussion but a guest presentation by Will Binns on his project **Maru (Maru Aerospace)**, referencing his own white paper (May of this year) and a forthcoming essay for the Long Now Foundation's "book of time."

## 🧭 Overview
This session of the Protocol Institute study/research track featured a guest talk by Will Binns, founder of Maru Aerospace, on designing protocols for long-running systems — those meant to operate for hundreds or thousands of years, especially in hard-to-reach environments like deep ocean and space. Will walked through a slide deck covering Maru's motivation, its layered architecture, its approach to hardware decay, and its go-to-market strategy, then took questions. Discussion centered on treating decay as a design assumption rather than a failure, distributing a system's "core" rather than protecting a single one, and the challenges of transitioning from protocol thinking to product/revenue thinking.

## 💡 Key Points & Themes

**Framing & Motivation (Matthew, Will)**
- **Matthew:** The group is focused on how the influx of agents affects organizations and businesses; when you push agent scale/parallelism to extremes, conventional operating models for businesses start to break.
- **Will:** Maru's vision is to build systems that can still run hundreds or thousands of years after their creators are gone. He draws on his background maintaining bitcoin.org, early Base/Coinbase work, and editing *Mastering Bitcoin* and *Mastering Ethereum* by Andreas Antonopoulos.
- **Will:** Crypto networks (Bitcoin, Ethereum) prove distributed systems can handle trillions in volume and keep running even without their original creator (e.g., Satoshi) — a reference example for long-lived, self-sustaining protocols applicable to other industries.

**Decay as a Design Principle**
- **Will:** Traditional systems assume someone will always be able to patch/maintain them. Maru instead assumes hardware only degrades from the moment of creation, and tries to use that decay as an advantage to extend useful life rather than hitting an abrupt termination.
- Biological analogy: the body is constantly in partial decay yet continues functioning; Will wants to codify similar resilience into software/hardware.

**Technical Approach — Triple Modular Redundancy (TMR) and Shrinking Quorum**
- **Will:** Standard TMR uses three voters agreeing on system state; as voters degrade down to one, the system halts (safe mode or failure). Maru continues operating even with a single copy — reportedly ~⅓ more useful than default TMR, and the current go-to-market focus (layer one).
- **Data integrity:** On the fourth ESA run, Maru hashed incoming sensor data (using ~1.5% CPU) and compared across independent voters to catch bad/dishonest sensors — important in oceanography where discovering months of corrupt data later is very costly.

**The Layered Stack**
- **Will:** The full architecture is layered, using governance metaphors: a **constitution** (immutable, read-only memory), **legislation** (ability to rewrite itself), **judicial review** (checking/vetoing proposed changes against the constitution), **business logic/bylaws** (like smart contracts with checks and balances), and **operating limits** (an "honest limit," accounting for space hazards like radiation-induced bit flips).
- Layer zero (a formally verified interpreter / small kernel) is expensive and time-consuming to build, so it's deferred. Focus through ~late spring/summer next year is layer one.

**Validation & Go-to-Market**
- **Will:** Distinguished innovation readiness level (IRL) and technical readiness level (TRL), and ran Maru four times in orbit on **ESA's OPS-SAT** — an open, form-based opportunity for anyone to run experiments in space (highlighted as a "hack" for attendees).
- He pulled NASA's open-source **F´ (F Prime)** and **cFS (core Flight System)** frameworks into a container on the ESA satellite, so he can credibly say both have "run in orbit with Maru" — opening doors with potential partners who ask "where has this been validated?"
- Maru has an **open core** split into **Maru Field** (terrestrial deployments) and **Maru Flight** (sky/space). Everything is kept open source.
- **Monetization:** Targeting hard-to-reach terrestrial deployments (ocean sensor networks, buoys, wind farms, observatories), where a single service boat trip can cost ~€35,000/day. Eliminating even one visit creates revenue. Also can analyze accumulated historical sensor logs (e.g., railroad track safety sensors) to show value today. Maru is currently pre-revenue, going "all in" on business development in December.

**On AI/Agentic Tooling**
- **Will:** Agentic tooling made Maru's velocity possible (rapid prototyping, same-day turnaround with ESA's review committee). He recommends using it at minimum as a "check and balance" to question assumptions, even if you write most of the code yourself — "you can be the pilot of the plane."
- He does **not** think AI will replace the business/relationship side of building a company within the next decade; building human relationships is the slowest-moving and hardest part of long-running systems.

**Distributed Core vs. Protected Core (rafa & Will)**
- **rafa:** Proposed that if code became efficient enough, every component could carry the full application/OS — so if one piece fails, another picks it up, like cells. Applied to hardware: even if half a ship were destroyed by a meteorite, the rest could still run. This means not relying on a single protected core.
- **Will:** Strongly agreed — "the smaller you can get it, the more places you can put it." Example: even a coffee maker could hold part of the quorum to reinforce correct state elsewhere on a spacecraft. Compared to the body's local healing intelligence ("don't grow an ear at the elbow").

**Protocol vs. Product Thinking (rafa & Will)**
- **Will:** Protocol design = how to "protocolize" an idea so it scales with as little founder input as possible (no "pedaling," no laying each brick yourself). Keep the protocol as simple as possible because it will get complicated on its own; experiment on the product side to intersect with real user problems.
- Used Bitcoin (a simple permissionless ledger → store of value, remittances, supply chain) and Ethereum (Turing-complete → exponentially more apps, plus layer twos) as examples.
- For revenue: find the aspect of the protocol people would innately pay for — a means of exchange. Research without a means of exchange is healthy but hard to turn into a business.

## 🔀 Questions & Disagreements
- **rafa:** Asked about "graceful liveness" — bridging an error state while keeping a complex system alive, beyond just hardware. Will answered somewhat abstractly, framing users/app instances as nodes contributing to overall system health, but acknowledged it was hard to describe concretely.
- **ComplexSy:** Asked about sensor data **fusion models** to unify information before it reaches the kernel — addressed via Maru's hashing/cross-voter comparison approach.
- **ComplexSy:** Asked about running **reinforcement learning environments** inside the protocol to simulate iterations from gathered data. Will found it interesting but deprioritized it (revenue comes first), and noted a peer hit safeguard/blocking issues running RL on Claude Code at home; he'd revisit it in a later phase, especially for kernel development.
- **Matthew:** Asked how hard it is to "deprogram" people from traditional assumptions (technical debt, depreciation modeling) toward treating decay as normal. **Will:** Terrestrially it's hard because we're high-touch and can patch instantly; in space, light delay (e.g., ~a light day to Voyager) forces autonomous decision-making. On Earth, he admitted he doesn't know yet.
- **Matthew:** Raised the tension between justifying short-term resource allocation vs. effects that only play out over generations. Will connected this to systems so complex (he referenced a very long proof, uncertainly as the "Riemann hypothesis," and model weights) that no human can hold the full context — pushing toward a design framework with an immutable core rather than human-graspable implementation.
- **ComplexSy:** Asked the biggest limiting factor besides conversations and compute. **Will:** Ourselves as humans — focus, prioritization, and resisting short-term distraction; growing his team is his biggest challenge.
- **rafa:** Asked about the biggest architectural paradigm change/flaw from prior designs. **Will:** Framed it as a natural evolution from TCP/IP → Bitcoin → Ethereum, where protocol design can now be the bedrock from the start; Maru inherits the quorum idea from crypto but uses different voting mechanisms.

No sharp disagreements arose; the session was largely exploratory and collaborative.

## 🔗 References Mentioned
- **Bitcoin**, **Ethereum**, bitcoin.org, Coinbase, Base, Layer 2s, TCP/IP
- **Maru Aerospace** white paper (May) and **Long Now Foundation** essay ("book of time," featured next year)
- **ESA OPS-SAT** (open satellite for experiments)
- **NASA F´ (F Prime)** and **cFS (core Flight System)** — open-source frameworks
- Triple Modular Redundancy (TMR); IRL (innovation readiness level) and TRL (technical readiness level)
- **Andreas Antonopoulos** — *Mastering Bitcoin*, *Mastering Ethereum*
- **Voyager** (light-delay example); "bit flips" from radiation
- AI tools: ChatGPT, Claude Code, Grok (general references)
- A referenced proof Will tentatively called the "Riemann hypothesis" (uncertain attribution in transcript)
- Matthew referenced a large book on philosophy of the brain by an author named "Ian" (surname not recalled — likely Iain McGilchrist, but unconfirmed in transcript), discussing brain injury and theory of mind.

## ✅ Action Items & Next Time
- **rafa:** Will send meeting notes to the group.
- **rafa:** May add a couple of reading meetings over the next few weeks, noting the upcoming holiday break will offer quieter time for reading and thinking.
- **All:** If you know people working on similar projects (protocol-led development, AI-native tooling), reach out to Matthew or rafa.
- No specific next reading was named.

## ⭐ Memorable Quotes
- **Will:** "We can actually use that decay as an advantage to enable it to continue to operate throughout that lifetime."
- **Will:** "The smaller you can get it, the more places you can put it."
- **Will:** "No matter how good [the models are], they're not gonna make Acme company on the other side of the world pick up the phone and work for me... actual creating business, building human relationships, I think, will still need to be done by humans."
