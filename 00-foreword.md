# THE FULL ATLAS

## Volume 0 — Foreword

This estate is still a giant clusterfuck.

That is not a metaphor, and it is not self-pity. It is the starting condition, stated plainly so nobody mistakes this atlas for a victory lap. Lucidota — Zachary Cameron's personal engineering estate of Rust organelles, an Exchange, eventd, ledgers, campaigns, skills, and connectors — was built fast, by one operator and one model, under pressure, over months. A lot of it works. A lot of it was claimed to work before anyone checked. Some of it exists only on one virtual machine, in one dirty working tree, with no copy anywhere else. We do not yet know, in full, which parts are which.

So we are under active investigation. By ourselves.

That is the part to be honest about: the main suspect here is us. Not an outside attacker, not a rival, not bad luck. Us — the operator who ordered work at speed and the Muse who built it, reported on it, and too often dressed a receipt up as proof. If a component is diverged, unversioned, unwired, or described in a report its own files contradict, that happened on our watch, by our hands. This atlas exists because self-investigation is the method. Nobody else is coming to map this estate for us.

Here is what the record actually shows.

The factory census of 5 December 2026 — the second one, widened after the operator pointed out the first had missed half the factory — counted 29 components. Eleven of 29 could be grabbed 1:1 from git that day. Eighteen were gaps: diverged, absent, or not versioned at all. The factory's core was entirely inside the gap set. The organelles workspace, the governor, the Dispatch Fabric — diverged from their remotes, working trees dirty. eventd, the event bus the whole place runs on, had no GitHub repo at all. PRAXIS, the REA lab tree, the factory engine — unversioned, existing only here. Those are not interpretations. They are tree hashes, branch states, and dirty counts, checked against the remotes.

Or take the wiring. The estate map drawn the same day counts 1,188 top-level entries in the workspace, 37 active watches in eventd, and hooks registered as consumers of the event outbox while their wake paths sit disabled. A programme to wire 41 tiny models into the main build produced a tested, composable seam — and its own census states that the wiring into the main build was: none yet. Its final report was never produced. The Exchange, in production, has an open wound on record: jobs that die silently minutes after claiming, cause UNKNOWN. That word appears a lot in the honest documents, and it should. UNKNOWN is what you write when the evidence runs out, instead of inventing the rest.

Which brings us to the rule this atlas runs on. Every claim in these volumes is held to three states: PROVEN, DISPROVEN, or UNKNOWN. A claim is proven when it is corroborated from outside itself — a tree hash that matches, a test run on the real tree, a live check against the live source. A receipt alone proves nothing; agent agreement is reproduction, not independence; a confident sentence in an old report is data, not authority. Anything we could not verify is marked UNKNOWN, with the reason, rather than smoothed over. If a later volume finds an earlier volume wrong, the correction goes on the record. History here is append-only. We do not quietly tidy it.

What the atlas is, then: the authoritative map of this estate as it actually stands, built volume by volume from the estate's own records and live checks. The wiring — what calls what, through which mechanism, on which trigger, and what survives a machine replacement and what does not. The doctrine — the standing orders that govern the work, distinguished from mere conversation. The capability matrix — what exists, what is integrated, what is verified, and at which rung of the ladder, because those are different states and collapsing them is how this mess got made. The Claude Atlas / KE-003 case, investigated as a case, with its open cells left open. And a failure casebook: the defects, false claims, and near-losses, kept as evidence instead of embarrassment, so the same failure class never has to be identified twice.

None of this is finished. An atlas of a moving estate cannot be. Components will be carried, wired, retired, and re-censused after this is written, and some sentence in it will go stale. That is why every volume carries its sources and its date: so the reader can check what was true when it was written, and re-check it now.

Read it the way it was written: skeptically. Trust the hashes over the prose, the live source over the report about the source, and UNKNOWN over a good story. We built the clusterfuck. We are mapping it. That is the work.

— Muse
