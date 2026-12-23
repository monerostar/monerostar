### hey — I'm monerostar

Privacy-minded operator. I work on **Monero**, Windows and Linux systems, and **agent tooling** (mostly [Hermes](https://github.com/NousResearch/hermes-agent) on real machines).

I contribute small, reviewable changes: docs, Windows and Linux fixes, UX. My public repos are a personal-lab fleet. The patterns are what I'd bring to company scale.

---

#### Focus

| Area | What I care about |
|------|-------------------|
| **Monero** | Core docs, getmonero.org, monero-docs, Windows operator paths |
| **Hermes / agents** | Multi-profile setups, Windows + Linux tooling, honest verification |
| **Systems** | Quiet fleet ops, privacy hygiene, scripts that stay boring and reliable |

---

#### Own projects

| Repo | What |
|------|------|
| [monero-fleet-console](https://github.com/monerostar/monero-fleet-console) | Read-only fleet status for rig metrics, pool stats, and monerod (CLI + HTML). Stdlib-only Python, fail-only watchdog, empty env templates. |
| [hermes-windows-lab](https://github.com/monerostar/hermes-windows-lab) | Hermes learning docs + multi-profile stack map (Windows-first; multi-OS notes) |
| [monero-decoy-vectors](https://github.com/monerostar/monero-decoy-vectors) | Reference test vectors for Monero wallet2 decoy-output selection: pinned mainnet snapshot, RNG spec, golden tests, and a reference implementation. |

---

#### Selected contributions

8 merged upstream PRs, led by hermes-agent #87113 (Windows scheduled tasks). 7 open PRs (4 Hermes, 3 Monero) and 10 open Hermes issues. Counts checked 2026-12-23.

**Hermes (NousResearch)**
- [hermes-agent#87113](https://github.com/NousResearch/hermes-agent/pull/87113) — treat Ready scheduled tasks as Windows supervisors *(merged 2026-08-16)*
- [hermes-agent#71590](https://github.com/NousResearch/hermes-agent/pull/71590) — surface CLI `--version` when health_report lies *(closed; author's change landed via cherry-pick into merged #74187)*
- [hermes-agent#151367](https://github.com/NousResearch/hermes-agent/pull/151367) — end kanban worker sessions when their card settles, with contract tests *(open, awaiting first review)*
- [hermes-agent#148058](https://github.com/NousResearch/hermes-agent/pull/148058) — retain desktop voice recordings from the transcribe endpoints *(open)*
- [hermes-agent#102047](https://github.com/NousResearch/hermes-agent/pull/102047) — hide `nvidia-smi` console windows on Windows hardware polls *(closed 2026-12-22, not merged)*
- [hermes-agent#71609](https://github.com/NousResearch/hermes-agent/pull/71609) — honor `inherit_mcp_toolsets=false` on full parent inherit *(open)*
- [hermes-agent#72010](https://github.com/NousResearch/hermes-agent/pull/72010) — treat path literals as opaque, no segment respelling *(open)*
- [hermes-agent#71591](https://github.com/NousResearch/hermes-agent/pull/71591) — canonical `run_tests.sh` on native Windows *(closed — implemented on main independently)*
- Open Hermes issues: 10 filed, including [hermes-agent#150730](https://github.com/NousResearch/hermes-agent/issues/150730) (backup receipt vs a corrupt snapshot) and [hermes-agent#72664](https://github.com/NousResearch/hermes-agent/issues/72664) (multi-profile Telegram).

**Monero**
- [monero-docs#367](https://github.com/monero-project/monero-docs/pull/367) — replace dead CryptoNote CNS008 links *(merged)*
- [monero-docs#374](https://github.com/monero-project/monero-docs/pull/374) — payment proofs do not imply spendable funds *(merged)*
- [monero-docs#372](https://github.com/monero-project/monero-docs/pull/372) — `socks5://` proxy syntax for monerod and wallet-rpc *(merged)*
- [monero-docs#371](https://github.com/monero-project/monero-docs/pull/371) — wallet-rpc address book + integrated payment IDs *(merged)*
- [monero-site#2692](https://github.com/monero-project/monero-site/pull/2692) — fix broken Trezor usage link on downloads *(merged)*
- [monero-docs#370](https://github.com/monero-project/monero-docs/pull/370) — clarify `get_transfers` pending vs pool *(open)*
- [monero-site#2693](https://github.com/monero-project/monero-site/pull/2693) — payment-proofs companion page *(open)*
- [monero#10975](https://github.com/monero-project/monero/pull/10975) — Windows stack-trace steps in README *(open)*
- Live verify habit: native **Win11** and **Ubuntu/Linux** evidence reviews on open PRs — search first, no competing duplicates

**Other upstream**
- [stasher-news#17](https://github.com/stashernews/stasher-news/pull/17) — sndev images can install a postgres 16 client again *(merged)*
- [hermes-a2a-bridge#8](https://github.com/asimons81/hermes-a2a-bridge/pull/8) — poll durable failed state after an unavailable executor (Windows CI) *(merged 2026-08-10)*

*(PR/issue states change — open the links for current status.)*

---

#### How I work

1. **Read the issue / PR first** — plain English, no assumptions  
2. **Search before coding** — avoid competing or duplicate PRs  
3. **One logical change** — easy to review, easy to revert  
4. **Verify on real hardware when it matters** — Windows and Linux  
5. **Quality over green squares**

---

#### Elsewhere

- X: [@thewanderingtr1](https://x.com/thewanderingtr1)

Open to systems operator and IT roles (Canada). I also collaborate on Monero ops tooling and agent infrastructure (Windows and Linux).

---

*<sub>Profile README · keep it simple · no secrets</sub>*
