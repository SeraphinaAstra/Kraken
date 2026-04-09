# 🦑 The Kraken License

> *A copymiddle, human-centered, ethically anchored software license that takes the best of every existing license and doesn't apologize for it.*

---

## What is this?

It's a software license. A real one. Written from scratch because no existing license did everything it should.

The Kraken License is built on one core belief: **software exists to serve people.** Not corporations. Not patent trolls. Not surveillance states. People.

It comes in three tiers so you can actually choose what fits your project instead of picking between "viral nightmare" and "do whatever including evil."

---

## Why not just use MIT?

MIT is great. Genuinely. But it's also completely silent on:

- Patents (good luck if a contributor patents their own contribution and sues you)
- Abandonware (your favorite library dies and rots in legal limbo forever)
- Ethics (congrats, your open source library is now running a concentration camp camera system)
- Transparency (closed binaries with zero manifest, surprise telemetry, have fun)
- What happens when the maintainer disappears (the project just... dies? okay)

MIT is permissive but it's also kind of just... not thinking very hard about any of this.

The Kraken License thinks hard about it.

---

## Why not just use GPL?

Because it **corrupts everything it touches** and that's unnecessary.

GPL's heart is in the right place — RMS made it because Xerox wouldn't give him printer source code and that was genuinely infuriating and philosophically wrong. Respect. But the mechanism he chose, viral copyleft, means companies just avoid GPL code entirely. Which means less adoption, less improvement, less impact.

The Kraken License preserves what actually matters — the ethical baseline — without demanding every project that touches it convert to the one true faith.

This is **copymiddle**. Not copyleft. Not copyright. Copymiddle.

---

## Why not just use the Hippocratic License?

Closest thing to the right idea honestly. But it's not precise enough and it doesn't have half the features Kraken has. We anchored the ethics to the **UN Declaration of Human Rights** specifically so there's an actual internationally recognized framework behind it instead of vibes.

---

## Okay so what does the Kraken License actually do differently?

Glad you asked:

**Three intercompatible tiers:**
- **Tier 1** — fully open source, ethics propagate to derivatives (but you choose which tier)
- **Tier 2** — source available, anyone can read and audit it, binaries distribute freely, source stays with you
- **Tier 3** — basically MIT but with patent protection, ethics, and abandonware liberation baked in. Zero propagation. Maximum compatibility.

**Patent protection that actually works:**
Contributors auto-grant you patent rights. If they transfer that patent to a shell company and try to sue you anyway, the grant follows them. Patent trolls self-destruct on contact with this license. If YOU sue anyone over patents related to this software, your license terminates instantly. No cure period. Bye.

**Abandonware liberation:**
If a project goes 6 years with no contributions it automatically becomes Tier 1. No more software rotting in legal limbo because a company died or a dev disappeared. Games, tools, libraries — if it's dead it belongs to everyone.

**Dead maintainer clause:**
If the maintainer ghosts the project for 2 years but the community is still active (at least 2 contributions in that time), governance transfers to the community automatically. The project doesn't die just because one person disappeared. Note: a maintainer who manages and directs without writing code (yes, like Linus) is fully considered active. This isn't about lines of code, it's about governance.

**Whistleblower protection:**
Found out a company is using a Kraken licensed project to violate human rights? You can disclose it publicly and they cannot use this license as a legal weapon against you for doing so. Good faith disclosures are protected. Full stop.

**Right to Know:**
If an end user asks whether your product uses Kraken licensed code, you have to answer honestly. No hiding the supply chain from the people actually using your software.

**Transparency manifest for binaries:**
Shipping Tier 2 binaries? You must include a `KRAKEN_MANIFEST.md` saying what the binary does, what data it collects, and what it phones home to. No surprise telemetry. No hidden behavior. The source is readable but the manifest makes it even clearer.

**Fork protection:**
Big company tries to fork your project, dominate it, and effectively kill the original? The fork inherits your tier. They can't relicense away from Kraken. The ethics survive.

**Optional warranty:**
No warranty by default like every other license. But YOU can choose to offer one. The license doesn't get in the way of your support contract or SLA business model.

**No forced author credits:**
Include the license text. That's it. You don't have to tell anyone you used library X by developer Y. The license travels, the namedrop doesn't.

---

## What about OSI approval?

The OSI won't consider this open source because it has ethical restrictions on use, which violates their "freedom to use for any purpose" requirement.

With respect: that's kind of a them problem.

A definition of "open source" that is philosophically obligated to protect the right of surveillance states and weapons manufacturers to use your code freely is a definition worth questioning. The Kraken License is not trying to get OSI approval. If OSI wants to update their definition to reflect the reality that software has human consequences, great. Until then, Kraken exists in the **ethical source** camp and is completely fine with that.

This doesn't make Tier 1 or Tier 3 less useful for 99% of real world use cases. It just means OSI purists will have opinions. That's fine. They can use MIT.

---

## What about CLAs?

The Kraken License doesn't ban Contributor License Agreements. If you want to run a project with a CLA that lets you relicense contributions into a proprietary product, that's a legitimate business model and Kraken isn't here to stop you.

If a developer signs a CLA without reading it and then complains about the terms later — that's a skill issue. Read the contract you sign. This is the most basic professional requirement in existence. The Kraken License is a principled license, not a babysitting license.

---

## The three tiers in one sentence each

**Tier 1:** Fully open, do whatever, but your derivative has to pick a Kraken tier too.
**Tier 2:** Source is readable by anyone, binaries go anywhere, but you can't copy the source into other projects.
**Tier 3:** Basically MIT but smarter — patent protection, ethics, and abandonware liberation travel with the code wherever it goes, no strings attached to the host project.

---

## Who is this for?

- Devs who want MIT-level permissiveness but with actual patent protection → **Tier 3**
- Devs who want their source auditable but not copyable → **Tier 2**
- Devs who want full open source with an ethical backbone → **Tier 1**
- Devs who are tired of their abandoned projects rotting in legal limbo → **all tiers**
- Devs who hate patent trolls → **all tiers, especially the patent retaliation clause**
- Companies that want to use open source without relicensing their whole codebase → **Tier 3**

---

## Who is this NOT for?

- OSI purists who need the badge (use MIT or Apache, genuinely no hard feelings)
- Surveillance companies (the UDHR says no, and so does this license)
- Patent trolls (you will lose your license the moment you file, have a great day)
- Anyone running autonomous weapons systems (no)

---

## How do I use it?

1. Copy `KRAKEN_LICENSE.md` into your repo
2. Add a `LICENSE` file that says which tier you picked:
```
This software is licensed under the Kraken License v1.0 — Tier [1, 2, or 3]
Full license text: see KRAKEN_LICENSE.md
```
3. If you're distributing Tier 2 binaries, add a `KRAKEN_MANIFEST.md`
4. Optionally add a header to your source files:
```
// SPDX-License-Identifier: Kraken-T1
// Copyright (c) [YEAR] [YOUR NAME]
// Licensed under the Kraken License v1.0. See KRAKEN_LICENSE.md for details.
```

That's it. The license travels with the project. No external URLs. No dependencies. Self-contained.

---

## SPDX

`Kraken-T1`, `Kraken-T2`, and `Kraken-T3` are not yet registered SPDX identifiers. If this license gains enough traction, a registration submission to the SPDX working group is planned for a future stable release. Until then, tooling won't recognize the identifiers automatically. That's a known limitation.

---

## Contributing

Found a legal gap? Have a precise fix? Open an issue or PR. This license got to v1.0 through a lot of rigorous review and it's better for it. Future versions welcome the same.

Please be more useful than reviewer #22222. 🦑

---

## License

The Kraken License itself is licensed under... the Kraken License v1.0 — Tier 1. Obviously.

Copyright (c) 2026 Seraphina

🦑
