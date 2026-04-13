---
id: techbio-companies
type: topic
source: manual
updated: 2026-04-12
tags: [techbio, biotech, genomics, longevity, protein-design, ai-bio, pebblebed-relevant]
---

# TechBio Companies

Key players at the intersection of technology and biology — especially relevant to Pebblebed portfolio/thesis.

## Genomics / Reproductive

### Orchid Bioscience
- **What:** Full-genome sequencing and polygenic risk scoring for *fertilized embryos* (IVF context)
- **Distinction:** Most preimplantation genetic testing (PGT) today is chromosomal aneuploidy screening — Orchid is doing whole-genome analysis for complex polygenic traits (disease risk, not just single-gene disorders)
- **Why it matters:** The technical capability to do this has existed for a few years; Orchid is the company betting there's consumer demand and regulatory tolerance for acting on it
- **Watch:** The ethical surface area is large and deliberate — they're not hiding from it. The real question is whether polygenic scores are predictive enough at the embryo level to justify selection pressure. The confidence intervals on most complex trait PRS are still wide. Regulatory trajectory in the US is the gating variable.
- **Pebblebed relevance:** Direct intersection with genomics-as-consumer-product thesis

## Protein Design / AI Biology

### Chai Discovery
- **What:** Generative AI for custom protein design — broad applicability across drug discovery, enzyme engineering, materials
- **Approach:** AI-native protein structure prediction and design (in the AlphaFold lineage but focused on *generation* not just prediction)
- **Why it matters:** AlphaFold solved structure prediction; the next frontier is inverse folding / de novo design. Chai is positioning in that space with a generative model approach.
- **Watch:** Chai-1 (their multi-modal structure model) was open-sourced in late 2024 — serious technical credibility signal. The question is whether the generation side (not just prediction) holds up against RFdiffusion / EvolutionaryScale (ESM3) in real drug-discovery workflows.
- **Pebblebed relevance:** AI infrastructure for biology is a core thesis area; protein design is the near-term highest-value application

## Longevity

### Loyal
- **What:** Longevity medicine for dogs — first FDA-approved drug explicitly targeting lifespan extension in mammals
- **Founder:** Celine Halioua
- **Significance:** The FDA approval is the landmark event. "Longevity" as a therapeutic indication has been scientifically credible but regulatory-orphaned for years (TAME trial for metformin is still navigating this). Loyal getting approval for LOY-001 (for large dogs, where accelerated aging is a well-characterized phenotype) creates a regulatory precedent and a proof of concept in a mammalian system.
- **Dogs as model:** Large dogs have compressed lifespans with well-characterized aging trajectories — cleaner signal than human trials, faster endpoints, same mammalian biology. This is the correct wedge.
- **Watch:** Human translation timeline. The mechanism matters — if LOY-001 is IGF-1 axis modulation (as reported), that pathway has human data but also known tradeoffs (cancer risk, metabolic effects). Efficacy in dogs doesn't automatically translate, but it validates the regulatory approach.
- **Pebblebed relevance:** High — longevity is a core thesis area and this is the first real regulatory unlock in the space

## Landscape Notes

- The common thread across these three: **regulatory wedge + AI/genomics infrastructure**. Orchid is betting genomics-as-consumer is regulatorily tolerable; Loyal carved a new FDA indication; Chai is infrastructure-layer.
- The longevity and genomics spaces have both been credible scientifically for a decade while being regulatory orphans. 2024-2026 appears to be when that changes.
- Chai's open-source strategy (Chai-1) is notable — suggests they're competing on compute/data/deployment rather than model secrecy. Similar playbook to early Hugging Face.
