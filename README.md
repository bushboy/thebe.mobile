# Thebe Mobile

**An open, offline "antivirus for AI agents" for budget Android phones.**

*Thebe* means "shield" in Setswana.

> **Status: concept / pre-launch.** No app code yet. This repo holds the design notes, the threat model and the roadmap. Thebe Mobile will be a new, separate codebase. It does not reuse code from any other project.

---

## The problem

AI assistants are turning into agents that act inside apps for you: they read messages, fill in forms and move money.

- **Android's new controls don't reach everyone.** Android 17 lets people choose which apps an approved assistant may automate: always allow, ask every time, or don't allow. These controls only exist on Android 17 and later, and they cover approved assistants, not every app that can control the phone.
- **Malware already uses AI to drive phones.** The RatHat Android trojan (disclosed September 2026) abuses Android's Accessibility Service: it sends the screen to an AI, which decides where to tap and scroll in the victim's apps.
- **The people most exposed have the least help.** Most phones sold in Africa are budget devices. Many of their owners have limited literacy or digital skills and cannot easily read a permissions screen in their second language.

Agent safety is being built for flagship phones and company IT departments. Thebe is for everyone else.

## What Thebe will do

Thebe is a **check-and-guide** app. It runs on the phone, offline, with no account.

1. **Audit:** list every app that holds a powerful permission an agent or malware could abuse:
   - Accessibility Service (can see and control the screen)
   - Notification access (can read your messages and one-time PINs)
   - Display over other apps
   - Device admin
   - Default SMS app
   - Install unknown apps
   - AI assistant and automation roles
2. **Explain:** say what each permission lets an app do, in plain words and by voice, in English, isiZulu, Sesotho and Setswana.
3. **Alert:** warn when an app is newly given one of these powers.
4. **Guide:** take the user step by step to the exact setting to switch it off.

## What Thebe will *not* do

An ordinary Android app cannot watch or block another app's taps in real time, and Thebe will not pretend to.

- Thebe is **not** a real-time interceptor or firewall.
- Thebe will **not** itself be an Accessibility Service. That would copy the very pattern it warns about.
- Thebe will **not** collect personal data: no account, no analytics, no cloud calls. The audit runs on the phone.

## Design principles

- **Offline first.** The rules are deterministic and need no AI model. An optional small on-device model may help phrase explanations, but nothing depends on it.
- **Low-end hardware.** Built for Android Go and entry-level phones.
- **Plain language and voice before text.** Designed for people with limited literacy, and tested with them.
- **Co-designed, not designed about.** Built with the people who will use it and the people who help them (see Partners).
- **Open and maintainable.** The rule set is versioned, documented and reusable by other security apps, researchers and phone makers.

## Planned outputs

| Output | What it is | Licence |
| --- | --- | --- |
| Thebe app | Android app (Kotlin) | Apache 2.0 |
| Rule set | Versioned list of risky permission patterns, with plain-language explanations | CC BY 4.0 |
| Handset benchmark | Which agent controls budget phones sold in South Africa actually expose | CC BY 4.0 (data) |
| Facilitator kit | How to run a "phone check" at a hub or repair shop | CC BY 4.0 |

## Roadmap (12 months, from June 2027 if funded)

| Quarter | Milestones |
| --- | --- |
| Q1 (Jun–Aug 2027) | Test 15 budget handsets sold in South Africa. Publish an open taxonomy of agent risks and a draft rule set. Run co-design sessions with a township hub and local phone repairers. |
| Q2 (Sep–Nov 2027) | Release v0.1: offline audit, plain-language and voice explanations in four languages, guided switch-off. Usability-test with 30 people of varied literacy. |
| Q3 (Dec 2027–Feb 2028) | Field pilot with 200 users through township hubs and phone repairers. Add alerts for new grants and a simple trusted-helper mode. Publish benchmark v1. |
| Q4 (Mar–May 2028) | Release v1.0 on F-Droid and Google Play. Publish pilot findings, rule set v1 and the facilitator kit. Hand the rule set to a maintainer group with a public governance file. |

**What we are measuring:** handsets audited (0/15), co-design participants (0/30), pilot users (0/200), partners (0/2).

## Partners

None are confirmed yet. Organisations I plan to approach:

- **Phone repairers**, through the South African Mobile Devices Distributors and Repairers Association (SAMDDRA). Repairers already hold people's trust and their phones, and can offer a Thebe check alongside a repair.
- **Township innovation hubs**, such as The Innovation Hub's eKasi Labs in Gauteng, for co-design sessions and community phone-check days.
- **Small business agencies**, such as the Gauteng Enterprise Propeller and SEDFA, to support repairers who offer phone checks as a service.

Phone checks through repairers will come with a simple code of conduct. Thebe checks the phone itself rather than relying on whoever is holding it.

## Known risks

- **Google Play policy:** seeing every installed app needs the restricted `QUERY_ALL_PACKAGES` permission. Security apps are an allowed category; F-Droid is the fallback channel.
- **Fragmentation:** settings screens differ between phone makers, so guided switch-off flows will be tested on real handsets.
- **Trust:** a tool that inspects a phone must itself be trustworthy. Open code, no network access and a public rule set are how Thebe earns that.

## Contributing

It's early. The most useful contributions right now are:

- reports of apps or malware abusing Accessibility, notification access or overlays on budget phones;
- translations and voice recordings in isiZulu, Sesotho, Setswana and other South African languages;
- access to budget handsets for testing.

Please open an issue to start a conversation.

## Background reading

- Google: [Manage automation controls for apps on Android](https://support.google.com/android/answer/18921033)
- Malwarebytes: [New Android malware uses AI to steal bank logins and PINs](https://www.malwarebytes.com/blog/news/2026/09/new-android-malware-uses-ai-to-steal-bank-log) (RatHat)
- Cloud Security Alliance: [New attack surfaces in third-party mobile AI agents](https://labs.cloudsecurityalliance.org/research/csa-research-note-mobile-agent-attack-surface-screen-injecti/)
- arXiv: [From Assistants to Adversaries: Exploring the Security Risks of Mobile LLM Agents](https://arxiv.org/abs/2505.12981)
