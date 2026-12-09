---
title: "Sigma and Suricata rule testing: 4 gotchas that green tests hid"
description: "Why do my Sigma rules pass unit tests but miss real attack logs? Four detection-testing lessons from Sigma 2.4.0 (pySigma), Suricata 8.0.8 and Chainsaw 2.18.1."
date: 2026-12-09
project: chakravyuha
tags: ["sigma", "suricata", "chainsaw", "detection-engineering", "pysigma"]
---

I wrote 15 detection rules for a security lab, then built an offline test bench to check them. Everything came back green. Then each new kind of test found something the previous one could not. Four of those findings, each of which cost me an afternoon of being sure I was done.

The bench runs on one workstation, with no VMs and no live malware. Every step that touches hostile input runs in a container with `--network none` and a read-only mount. Tools: sigma-cli 4.1.2 with pySigma 2.4.0, Suricata 8.0.8, Chainsaw 2.18.1, scapy 2.8.0.

## 1. The first run of a rule tester finds a real false positive

I wrote 13 synthetic pcaps to match my own Suricata rules. 13 of 13 behaved as expected. The Sigma side had unit cases too. Still, the first run turned up a real bug.

A rule for a C2 beacon domain, `update.pentagi.com`, used a substring match. So this lookalike fired it:

```
update.pentagi.com.example
```

The fix was exact name or subdomain: `dotprefix` in Suricata, and `query` / `query|endswith` in Sigma. The lookalike and a `notupdate.` prefix are now negative cases that must stay quiet.

**Lesson:** write the negatives as adversarially as the positives. Lookalike suffix, lookalike prefix, different case. I also reverted the fix on purpose to check the suite fails. It does, with 2 negatives hitting and exit code 1.

## 2. Taxonomies move under your rules

`sigma check` on my rules, after pinning pySigma 2.4.0, reported a validation issue on a tag I had used for weeks:

```
attack.defense-evasion
```

pySigma 2.4.0 ships ATT&CK 20.1, which splits defense-evasion into stealth and defense-impairment. The old tag stopped being a valid tactic. Nothing was wrong with the rule logic. The ground moved.

**Lesson:** run `sigma check` on every pin bump, not once at authoring time. It is cheap, and it is the only thing that notices a taxonomy change.

## 3. `--cap-drop ALL` breaks Suricata's config reads

I run the Suricata image (`jasonish/suricata`, pinned by digest) with all capabilities dropped. It could not read its config. Running as root without `DAC_OVERRIDE` means root cannot read files owned by another user, here the `suricata` user.

The fix is not adding capabilities back. Run the container as the unprivileged user:

```bash
--user suricata --network none
```

That is stricter than root with a capability list, and it works.

## 4. 66 green unit tests, then public data found two misses

The Sigma unit suite had 66 cases and all passed. Every rule had at least one positive and one near-miss negative. Then I ran the four Windows rules with Chainsaw 2.18.1 over a public attack-sample EVTX corpus (599 files, pinned by commit, offline container, read-only).

First run: **4 of 6 labelled attack files detected.** Two real misses, both rule bugs:

- **Kerberoasting** pinned one TicketOptions value, `0x40810000`, and missed a sample using `0x40810010`. Tools set that field differently, and I had pinned the value I happened to see.
- **WinRM** looked only for the `wsmprovhost.exe` process and missed `winrs`, whose parent is `winrshost.exe`. Same technique, two host processes.

Both fixes are now locked in as unit cases (66 became 68). After the fixes the score is 6 of 6.

That 6 of 6 is a **fit**, not a result. I tuned the rules against the same corpus I scored them on. The other 593 files had no hits, but that is not a false-positive rate either, because the whole corpus is attack samples with no normal traffic. A held-out set is the next step, and until it runs I label the number as a fit.

**Lesson:** synthetic test rows inherit the author's blind spots. If you wrote the rule and the test, the test passes because you thought of the same cases twice.

## What I'd tell you to check today

1. Search your rules for `contains` on domains. Add a lookalike suffix and a prefix as negative tests.
2. Put `sigma check` in CI and run it after every pySigma bump.
3. If a container needs capabilities to read its own config, try `--user` first.
4. Run your rules over one public, independently produced log set. Note the licence: the corpus I used has none, so I use it for private testing and do not republish it.
5. Say "fit" when you scored on the data you tuned on.

The lab is documented on its [project page](/projects/chakravyuha). The repo is private, so there is no public link yet.
