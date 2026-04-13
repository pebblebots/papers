---
id: bci-companies
type: topic
source: manual
updated: 2026-04-12
tags: [bci, brain-computer-interface, neurotechnology, startups]
---

# BCI Companies

Key players in the brain-computer interface space.

## Invasive / Implantable

### Neuralink
- **Founded:** 2016 by Elon Musk, Max Hodak (departed 2021), and others
- **Approach:** fully implantable, high-channel-count electrode arrays ("Link")
- **Status:** human trials ongoing (N1 implant); first patient demonstrated cursor control via thought
- **Note:** flagship company; drives most public awareness of the space

### Science Corp.
- **Founded:** 2021 by Max Hodak (Neuralink cofounder, departed 2021)
- **Approach:** neural interface focused; reportedly pursuing photovoltaic retinal implants in addition to broader BCI work
- **Funding:** raised ~$40M+ as of 2023; stealth on some product details
- **Key person:** Max Hodak — one of the more credible technical founders in the space given Neuralink tenure

### Synchron
- **Approach:** minimally invasive endovascular electrode (Stentrode), inserted via blood vessel — no open-brain surgery
- **Status:** human trials in US; demonstrated text entry at ~40 chars/min
- **Notable backer:** Jeff Bezos, Bill Gates

## Non-Invasive

### Orbit Technologies
- **Location:** Boston, MA
- **Approach:** non-invasive BCI, reportedly gaming/VR focus (Crunchbase) — modality unconfirmed
- **Status:** stealth; limited public disclosure
- **Proximity signal:** Boston + proximity to Martinos Center (MGH) talent pool — suggests possible MEG, advanced fNIRS, or TMS-adjacent modality rather than commodity EEG
- **Watch:** gaming/VR framing could be a wedge to consumer scale before pivoting to clinical; modality clarification is the key unknown.

### Neurosity
- **Approach:** EEG-based developer-focused headset
- **Status:** shipping product; used primarily for focus/productivity apps, not medical-grade

## Merge Labs
- **Founded:** came out of stealth January 2026
- **Modality:** focused ultrasound (non-invasive)
- **Founders:** Mikhail Shapiro (Caltech, acoustic reporter genes / ultrasound-based cell control), Tyson Aflalo, Sumner Norman
- **Backers:** Sam Altman, Alex Blania (World/Worldcoin); OpenAI investing AND doing research collab
- **Funding:** $252M seed at $850M post-money — unusually large/high for pre-product
- **Key distinction:** focused ultrasound can reach deep brain structures non-invasively, unlike EEG/ECoG; Shapiro's background is specifically in acoustic neurostimulation/imaging
- **Architecture thesis:** same transducer array for both readout (fUS) and stimulation (tFUS) → closed-loop BCI in unified hardware; no separate EEG + TMS coil. If this works, it's a fundamentally different architecture.
- **Temporal resolution:** fUS measures CBV directly, not BOLD — Deffieux/Tanter group (ESPCI) demonstrated ~100ms temporal resolution in portable human fUS (~2021). Sufficient for cursor-control class tasks (~200ms threshold per BrainGate). Motor timing applications still marginal.
- **Team split:** Shapiro = hardware/transducer (acoustic reporter genes, ultrasound molecular imaging background); Norman = decoder (Utah array / intracortical BCI, Caltech/JPL) — the pairing is legible.
- **OpenAI angle:** likely cross-subject generalization — transformer decoders trained across users rather than per-session calibration. That's the consumer-scale unlock.
- **Key open question:** SNR at 100ms frame rates for reliable neural decoding in humans. If they've cracked that, the rest of the thesis follows.

## Landscape Notes

- **The bandwidth wall:** non-invasive methods (EEG, fNIRS) top out around 1-2 bits/sec for intent decoding. Invasive arrays can hit 10x+ that. The gap is structural, not just engineering — skull + tissue blur signals fundamentally.
- **Regulatory moat:** FDA's De Novo and PMA pathways are long. Invasive players who get through first have durable advantages.
- **The Neuralink diaspora:** Hodak (Science Corp.) is the most prominent; watch for more Neuralink alumni companies as the company matures.
- **Cross-domain watch:** AI decoding models are improving fast (see cross-subject-brain-decoding-meta-icl-2604.08537). The signal processing bottleneck may be more tractable than the hardware bottleneck.
