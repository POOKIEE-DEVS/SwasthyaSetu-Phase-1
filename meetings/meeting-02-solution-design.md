# Minutes of Meeting 2 — Solution Design & Feasibility Study

**Team:** Pookiedevs
**Date:** Saturday, 4 July 2026
**Time:** 3:00 PM – 5:45 PM
**Mode:** Hybrid (in person + online)
**Chairperson:** Aaditya Raj Uprety
**Minute Taker:** Shreyam Regmi

## Attendance

| Member | Present |
|--------|---------|
| Aaditya Raj Uprety | Yes |
| Arekh Shrestha | Yes |
| Raksha Karn | Yes |
| Shreyam Regmi | Yes |
| Smriti Adhikari | Yes |
| Srijit Gyawali | Yes |
| Yojana Ghimire | Yes (online) |

## Agenda

1. Presentation of research findings from Meeting-1 action items.
2. Definition of the combined solution and its core features.
3. Feasibility review — technology stack, AI approach, and risks.
4. Definition of target users.

## Research Findings & Member Contributions

- **Aaditya Raj Uprety** presented the competitive landscape. Existing telemedicine apps assume paid consultations and reliable internet; none combine volunteer doctors, offline first-aid content, and on-device AI. He highlighted two reference models: **Be My Eyes** (proof that a volunteer-on-call model scales) and **BridgeDx** (AI clinical decision support for frontline workers). Conclusion: the merged concept fills a real gap.
- **Arekh Shrestha** reported on mobile feasibility. A cross-platform framework can deliver both Android and iOS from one codebase, and adaptive-bitrate video calling is workable on low-end devices if the app falls back to voice-only on weak networks. Recommended designing the call flow around graceful degradation.
- **Raksha Karn** presented options for the on-device model: small quantized language/classification models can run on entry-level smartphones and classify an emergency description into categories (bleeding, burns, choking, fracture, poisoning, cardiac, etc.) mapped to first-aid protocols. Fully offline operation is achievable.
- **Yojana Ghimire** (joining online) proposed the **edge + cloud architecture**: the lightweight on-device model handles immediate classification offline, while a stronger cloud model is periodically retrained on anonymized feedback and pushes improved versions to devices. Stressed anonymization and consent as non-negotiable.
- **Shreyam Regmi** compared video/voice call APIs (WebRTC-based services) on pricing, reliability on 3G, and SDK support, and recommended a managed WebRTC provider for Phase 1 to avoid building call infrastructure from scratch.
- **Smriti Adhikari** presented low-literacy UX findings: step-by-step first-aid instructions must be icon-first with minimal text, support local language, and be fully available offline. Proposed a "big red help button" home screen so a panicked user reaches a doctor or guidance in at most two taps.
- **Srijit Gyawali** walked through his draft architecture: mobile app + companion website → backend API → doctor-matching/notification service, content library (synced for offline), and the AI feedback pipeline. Identified the doctor-availability/matching logic as the highest-complexity backend component.

## Discussion

- The team debated whether to include the AI component in Phase 1 or defer it. Raksha and Yojana demonstrated that a scoped emergency-classification model is realistic; the team agreed to keep it, with the doctor connection and first-aid library as the safety net if AI accuracy falls short.
- Arekh questioned how doctors would be verified. Aaditya proposed a manual credential-verification step during doctor onboarding for Phase 1; agreed.
- Smriti proposed the three user personas: the everyday citizen, the caregiver/first responder, and the volunteering fresh doctor. Srijit suggested adding community health workers as a secondary user; both adopted.
- Yojana reiterated the safety framing from Meeting 1: all AI output is worded as first-aid guidance with an explicit prompt to reach a doctor.

## Decisions

1. The solution will stand on **three pillars**:
   - **Pillar 1 — Human connection:** video/voice consultation with volunteering doctors and medical practitioners.
   - **Pillar 2 — Trusted knowledge:** a structured, offline-capable library of first-aid and basic medical guidance.
   - **Pillar 3 — Intelligent assistance:** an on-device AI model that identifies the nature of an emergency and suggests immediate steps, improved over time by a cloud model learning from anonymized feedback.
2. Target users confirmed: everyday citizens, caregivers/first responders, volunteering fresh doctors, with community health workers as a secondary group.
3. Technology direction approved: cross-platform mobile app + companion website, managed WebRTC provider for calls, lightweight quantized on-device model with a cloud training loop.
4. Doctor onboarding will include manual credential verification in Phase 1.

## Action Items

| # | Task | Owner | Due |
|---|------|-------|-----|
| 1 | Draft the full proposal document (introduction, problem statement, solution, objectives) | Aaditya Raj Uprety | 8 July 2026 |
| 2 | Draft the eight-sprint project plan | Srijit Gyawali & Shreyam Regmi | 8 July 2026 |
| 3 | Propose project name options and initial logo concepts | Smriti Adhikari | 8 July 2026 |
| 4 | Write the AI objectives section (edge + cloud model training) | Raksha Karn & Yojana Ghimire | 8 July 2026 |
| 5 | Review proposal draft for mobile-side feasibility claims | Arekh Shrestha | 9 July 2026 |

**Next meeting:** Thursday, 9 July 2026 — Proposal Finalization, Roles & Sprint Plan.

*Minutes prepared by Shreyam Regmi and circulated to all members for confirmation.*
