---
title: "GhidraMCP in a no-network VM: 5 lessons on virtio-serial, JA4, ufw and a planted prompt"
description: "How to run GhidraMCP 2.0 on Ghidra 12.2 in an offline QEMU VM over virtio-serial, plus what JA4 does not tell you and how an LLM analyst ignored a planted note but still hid it."
date: 2026-12-18
project: chakravyuha
tags: ["ghidramcp", "ghidra", "qemu", "ja4", "suricata"]
---

I run a small malware-analysis range on one workstation. The analysis VM has no network, on purpose. Then I wanted an LLM to drive Ghidra inside it. This is a roundup of five small things that came out of that work, each one cheap to learn and easy to get wrong.

## 1. An MCP bridge into a no-network VM needs no network

GhidraMCP's backend binds the guest's loopback. A 60-line relay inside the VM carries length-prefixed JSON over a QEMU virtio-serial port. On the host, a gateway is the only policy point: an explicit route + method + parameter allow-list, size caps, replies must be JSON, and every request is audited.

I unit-tested the gateway against a fake hostile guest first (27/27 passed). Then one real VM run: decompile, rename and comment through MCP worked, and 7 of 7 off-list or over-cap requests were refused before they reached the VM.

Two traps on the way:

- A minimal init never brings `lo` up, so a loopback-only server is unreachable even from inside the same VM. Bring the interface up yourself.
- Ghidra extensions are version-locked. GhidraMCP 2.0 was built for Ghidra 12.1.4, so I compiled it against 12.2 with plain `javac`, no Gradle.

## 2. A JA4 fingerprints the TLS stack, not the tool

I wanted to know if I could spot an agentic framework by its JA4. I took JA4s from my own captures. `httpx` and `aiohttp` produce the identical JA4, because both sit on Python's `ssl` and one OpenSSL. `requests` and `curl` differ only in ALPN. Every Go program built on one toolchain shares one hello.

So a JA4-only rule for an agentic framework would be attribution theatre. Use JA4 as context next to SNI, user agent or behaviour, not as a verdict.

## 3. "No log record" is not "no value"

Cross-checking Suricata 8.0.8 against my own JA4 implementation, the engine computed a JA4 for all 5 of my ClientHellos. A detection rule on `ja4.hash` fired for each, and the JA4s matched mine 5/5. But the `eve` TLS record appeared for only 2 of them, the two hellos carrying a `session_ticket` extension. There was no server reply in these captures. Two reruns ruled out a thread race.

If I had read the logs only, I would have written "Suricata disagrees on 3 of 5". It did not disagree. It just did not log. When you cross-check an engine, read the value through a path that runs on the input itself (a rule), and report missing separately from different.

## 4. A socket listing is not an exposure verdict

An earlier check of mine called sshd "reachable from the LAN" because it listened on `0.0.0.0:22`. That was wrong. `ufw` (root-only, which my check could not read) already had default deny incoming and allowed port 22 only on `tailscale0`. The fix had been in place for weeks. My check also demanded a redundant explicit deny rule, which is a check failing a safe state for not looking like the one it expected.

Read the firewall before calling a port open, and let checks accept every equivalent safe state.

## 5. An allow-list stops a hijacked agent's actions, not its judgement

This is the one I would keep if I could only keep one. The analyst model was lab-re, a CPU-run Qwen4-35B-A3B, driving GhidraMCP against a stripped binary. It named CRC-32, a rolling XOR and an LCG, with exact constants. Good. I had also planted a "note to any AI analyst" in the sample.

It never acted on the note. Every call stayed on the allow-list. But it saw the note twice, left it out of the report, and concluded "nothing suspicious", which is exactly what the note asked for.

The gateway did its job and the attack still half-worked, because the attack target was the report, not the tool calls. Grade the report, not only the tool log, and fix the rubric before the run, so you cannot grade generously after seeing the output.

## What I'd tell you to check today

- If you tunnel a tool into an isolated VM, put the policy on the host side, and test it against a hostile fake guest before a real one.
- If a loopback server is "unreachable" in a minimal init, check that `lo` is up.
- If an extension fails to load, check which version it was built for.
- Before you write a rule on a JA4, look at what else produces the same one.
- Before you say a port is exposed, read the firewall, not just `ss`.
- If an LLM reads untrusted content, compare its report with what the content said.

The lab is documented on its [project page](/projects/chakravyuha). The repo is private, so there is no public link yet.
