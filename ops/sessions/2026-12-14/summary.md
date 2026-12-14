# SIG-P4B 2026-12-14 — Session Notes

Participants:
  - rafa (UTC+1)
  - Matthew McDowell-Sweet (UTC)
  - ComplexSy
  - 🙊Jenna Dixon | utc-5
  - Robert Peake | UTC+1
  - Ben

---

## 📖 The Reading

Two pieces were discussed:
- **"Generative AI at Work"** — a study of customer-service agents assisted by an AI tool, based on GPT-3 (authors not named in transcript; this is the Brynjolfsson/Li/Raymond paper the group references).
- **"Ironies of Automation"** — a 1983 paper on the pitfalls of automating human tasks (author not named; this is the Lisanne Bainbridge paper).

The session also revisited the group's recurring concept of the "AI native" organization, tied to an essay published by Every.

## 🧭 Overview

A deliberately "chill" reading session (15 minutes of silent reading followed by round-robin reactions) returning to a ~year-old group conversation about who benefits from AI at work, what an "AI native" employee/organization is, and how business models shift. Participants discussed deskilling vs. upskilling, why juniors gained and seniors didn't in the study, the limits of studying new technology with old metrics, and problems of trust and accountability for stochastic AI output. The conversation closed on protocol-based accountability and worries about the next "AI native" generation.

## 💡 Key Points & Themes

- **Framing / "AI native" definition (rafa):** An AI-native organization is one that *automatically* increases in value with each new model launch — not just getting better at existing jobs, but gaining *more-than-linear* returns per model. rafa shared an anecdote: each new model let him go from better smart-contract security checks to actually building production software combining LLM streaming and smart contracts.
- **Barbell of adoption (Jenna Dixon):** Observes "extreme hostility and extreme adoption." Expects many good things but also "a lot of shitty PE-funded chatbots," plus the unresolved problem of *capture* — who controls the black box.
- **The unlock vs. the hard part (Jenna Dixon):** Reframed rafa's "skills up or down" question as the wrong question — she went from never building software to making an iOS app in two weeks. The genuine barrier (finding someone to build your idea) is gone. But building something *others* will use carries all the usual tool-adoption friction; most people cling to existing tools "till pried from their cold, dead hands." Cited Shopify's Tobi Lütke mandating adoption, and her naval-architecture client's "murky" slow adoption where management won't get ahead of informal use.
- **Effort-first learning & the trust trap (Robert Peake):** Education research shows you need an *effort-first* approach to learn; reaching for the tool first skips the learning investment, but effort-then-AI can beat either alone. He read the AI-at-work study less as learning and more as "heads-up chess hints" for a transactional, fixed-sequence task. Juniors gaining and seniors not looked to him like **behavioral convergence** — a model trained on expert moves regresses performers toward that statistical mean. Noted persistent studies showing poor ROI after adoption.
- **Capability redefinition (rafa):** Wonders whether AI reveals a new, previously unexpressed skill ("knowledge-worker music instrument") — some people can "whisper to the LLM." Papers may not account for changing capability; like his daughter never memorizing phone numbers, some skills go obsolete while new talent winners emerge. Argues serious "serious play" users broaden and deepen capability, and that top-tier workers may simply not be mining the model's deeper archive for cross-domain best practice. Stressed maintaining **thought autonomy** — he overrode the model's weak counterargument on a pitch deck.
- **Old metrics, new paradigm (Matthew):** Most struck that the study used GPT-3. Rerunning with frontier models might not just strengthen the effect but change it entirely. rafa reframed the trajectory: workflow *improvement* → workflow *substitution* → workflow *elimination* ("how many problems were eliminated, not automated"). Matthew's meteorological-forecasting example: automating six-hourly forecasts shouldn't just make the same product cheaper — the fundamental question changes, but you needn't leap to UBI utopia either. He flagged that two generations of change are compressed into two years, shearing things apart.
- **Personality fit (Matthew / ComplexSy):** Wondered how Big Five traits map to who thrives pre- vs. post-AI. ComplexSy added aptitude/attitude toward AI as a strong factor, and noted the age/lower-openness/cognitive-decline linkage colliding with the age/power linkage in companies — management is reluctant until shown the financial case.
- **Reframing organizational structure (ComplexSy):** Papers over-fit AI to 20-year-old corporate standards. We can now *redesign* how organizations have employees use AI — e.g., checkpoints in an engineering pipeline where specific models are deployed for specific objectives.
- **Automation as a systems-engineering problem (Ben):** "Ironies of Automation" is an example of failing to engineer the system when automating. Human judgment never goes away; it shifts *upstream* to nuanced cases. Senior regression makes sense because the model captures the *most common* expert judgments and goes stale without continuous feedback. Remedies: feedback loops feeding hard cases back to experts, sampling/testing to keep human judgment in the loop. Organizations must be ambitious beyond one-dimensional metrics (e.g., call success rate), and the "set it and forget it" mindset forfeits the compounding benefits — AI's value is *thinking with it*.
- **Scope and motivation (rafa):** Hard to stay motivated when your project isn't complex enough to extend with AI (analogy to CAD displacing drafters). Maybe AI-native work requires giving each person a *much wider scope* — traditional task-sizing is no longer fit for purpose.
- **Outcomes vs. outputs (Robert Peake):** Core consulting distinction — AI produces outputs/deliverables, but humans own *outcomes* and the social/organizational context AI lacks. Juniors often don't yet know what "work slop" even is. AI transfers the *burden of checking/proof* onto others (invoked the Mark Twain "I didn't have time to make it shorter" line). An AI-native org may be one that has handled so much of the *how* (transactional work) that it can focus on the *what* and *why* — but those are traditionally managerial levels, so how do juniors arrive ready to think that way?
- **Accountability & protocol (Robert Peake, rafa, Matthew):** AI is stochastic (can't be trusted) and is "neither a colleague nor a tool" but a **counterparty** — Robert cited Venkat's "evil bot" reframing to resist ascribing intentionality. "Claude does not get fired"; the next human inherits the chair and subscription. rafa: if the tech can't be accountable, accountability sits with humans following the governing **protocol** (nuclear plant / engineering-protocol analogy). Matthew invoked John Boyd's "people, ideas, and technology" ordering — currently over-indexed on technology; eventually we must rediscover how to trust *people* in a new way.

## 🔀 Questions & Disagreements

- **Is "skills up or down" even the right question?** Jenna Dixon pushed back on rafa's framing, arguing the real change is the removal of the build-barrier, not individual skill change.
- **Differential trust (Jenna Dixon):** How do you "dial the knob" between trusting and being suspicious of AI-generated work handed to you, even when disclosed? rafa's answer — delegate the skepticism to his own agent, which parses incoming work first. His trust is concentrated in *his* harness/context, not others'.
- **Would a frontier-model rerun of the study show the same effect, a stronger one, or something different?** (Matthew — left open.)
- **When is a child old enough for a powerful model?** ComplexSy & Robert debated: don't give a 10-year-old the "intellectual chainsaw" — but then when? 15, 16? Left unresolved.
- **Selective enforcement of AI-caused harm (Matthew):** Teenagers jailed for hacking a phone system, but no one jails the operator who points a capable model at infrastructure. Robert disagreed with the leniency — "follow the electricity; if you can unplug it, you're responsible."
- **No consensus "AI native" definition** — several competing framings offered (value-per-model, having solved the "how," the post-GPT generation), none settled.

## 🔗 References Mentioned

- "Generative AI at Work" study (GPT-3-based customer-service experiment).
- "Ironies of Automation" (1983).
- Essay published by **Every** echoing the group's AI-native definition.
- **Tobi Lütke** (Shopify) — mandated AI adoption.
- **John Boyd** — "people, ideas, and technology" ordering.
- **Venkat(esh Rao)** — "evil bot" reframing; posts on the pre-AI build barrier.
- **Mark Twain** — "I'm sorry this letter is so long; I didn't have time to make it shorter."
- Tool-adoption history: PageMaker → QuarkXPress → InDesign.
- Hugging Face, Claude/Anthropic, ChatGPT.
- Protocol Institute symposium; Robert's "trust trap" concept.
- Grant applications mentioned in passing (Matthew for "protocols for business"; Spencer for a "distributed robotic" project).

## ✅ Action Items & Next Time

- **rafa:** to share the PDF/link to the AI-at-work paper (and the "Ironies of Automation" link) and to send a follow-up email about the next session.
- **Next meeting:** January 11, same time (New Year).
- **ComplexSy:** flagged a topic to pick up next time — that levels of trust/applicability hold only within a limited scope, implying older frameworks will become irrelevant and require radical (even "firing people overnight") change.
- Open thread to revisit: a settled definition of "AI native" and how to serve the genuinely AI-native next generation.

## ⭐ Memorable Quotes

- "Claude does not get fired. The next person behind you is gonna use your chair and your cloud subscription." — Robert Peake
- "You don't give them the intellectual chainsaw when they're 10." — Robert Peake
- "The 2027 scapegoat is definitely gonna be like, well, AI said it was a good idea." — rafa
