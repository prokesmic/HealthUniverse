# Codex / Claude — Breakthroughs → Corpus seeding brief

**Generated:** 2026-12-27
**Source:** `data/breakthroughs.json` orphan queue (post-live-rematch)
**Total candidates:** 347 across 6 categories
**Strength threshold:** ≥ 0.7

## How to use

Each block below is a single edge to seed. For each one:

1. **Research the factor → outcome relationship** using PubMed + the linked
   source. Don't trust the headline — pull the underlying study/trial.
2. **Grade the evidence tier** per our methodology (A=meta-analysis or
   multiple RCTs converging, B=single registrational RCT or strong cohort,
   C=Phase 1/2 or emerging, D=limited/preclinical-only, X=contested).
3. **Write the edge payload** in the standard seed schema (factor entity,
   outcome entity, edge object with direction/tier/summary/effect_size,
   and ≥3 evidence rows with PMIDs).
4. **Match the existing entity slugs** if the factor or outcome already
   exists; only mint a new entity if there's no match.
5. **Include the breakthrough id** in the edge's `provenance` field so we
   can close the loop: `provenance: { "breakthrough_id": "br_..." }`

Acceptance criteria:
- ≥ 3 PMID-verified evidence rows per edge.
- Tier rationale documented in the edge `tier_reason` field.
- Direction is one of: protective / harmful / mixed / u_shaped / neutral.
- Effect size is one of: small / moderate / large / trivial / unknown.
- If the source readout is a single trial, prefer tier B with a note that
  replication is pending; do not over-grade.

---


## Oncology  ·  129 candidates
### 1. Combination therapy extends survival in EGFR lung cancer by over 10 months

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_036069b76d4e1788` |
| **Stage** | Phase 3 |
| **Published** | 2026-09-08 (110d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2852633) |
| **Suggested `factor.slug`** | `osimertinib_plus_platinum_pemetrexed` |
| **Suggested `outcome.slug`** | `overall_survival` |

**Summary.** A phase 3 trial showed adding chemotherapy to targeted therapy increased median survival from 37.6 to 47.5 months. The combination reduced death risk by 23% compared to targeted therapy alone.

**Why it matters.** If you or a loved one has EGFR-mutated lung cancer, discuss combination therapy with your doctor as a first-line treatment option.

**Seed direction.** Search PubMed for `osimertinib_plus_platinum_pemetrexed overall_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_036069b76d4e1788"`

---

### 2. New drug combo approved for advanced HER2-positive breast cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_54e28f36524fc62b` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-08 (80d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/resources-information-approved-drugs/fda-approves-tucatinib-trastuzumab-and-pertuzumab-maintenance-treatment-her2-positive-breast-cancer) |
| **Suggested `factor.slug`** | `tucatinib_trastuzumab_pertuzumab_combo` |
| **Suggested `outcome.slug`** | `her2_positive_breast_cancer_maintenance` |

**Summary.** The FDA has approved a new combination therapy for adults with advanced HER2-positive breast cancer. It is used after initial treatment to help maintain control of the disease.

**Why it matters.** This approval offers a new maintenance option for patients with advanced HER2-positive breast cancer, potentially extending time without disease progression.

**Seed direction.** Search PubMed for `tucatinib_trastuzumab_pertuzumab_combo her2_positive_breast_cancer_maintenance` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_54e28f36524fc62b"`

---

### 3. New drug approved for rare blood disorder causing excess red blood cells

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c647df2d84a6abc2` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-09 (79d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-drug-its-kind-polycythemia-vera-rare-blood-disorder) |
| **Suggested `factor.slug`** | `rusfertide` |
| **Suggested `outcome.slug`** | `polycythemia_vera` |

**Summary.** The FDA has approved rusfertide for adults with polycythemia vera, a rare blood disorder that causes the body to produce too many red blood cells. This is the first drug of its kind approved for this condition.

**Why it matters.** People with polycythemia vera should talk to their doctor about this new treatment option.

**Seed direction.** Search PubMed for `rusfertide polycythemia_vera` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_c647df2d84a6abc2"`

---

### 4. New treatment approved for early-stage colon cancer with specific genetic marker

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_5f7c11942825c50a` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-09 (79d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/resources-information-approved-drugs/fda-approves-atezolizumab-combination-chemotherapy-stage-iii-mismatch-repair-deficient-colon-cancer) |
| **Suggested `factor.slug`** | `chemo_immunotherapy_combo` |
| **Suggested `outcome.slug`** | `colon_cancer_recurrence` |

**Summary.** The FDA has approved a combination of chemotherapy and immunotherapy for adults and children with Stage III colon cancer that has a specific genetic defect. This treatment is intended to reduce the risk of cancer returning after surgery.

**Why it matters.** If you or a loved one has this type of colon cancer, ask your doctor if this new option is right for you.

**Seed direction.** Search PubMed for `chemo_immunotherapy_combo colon_cancer_recurrence` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_5f7c11942825c50a"`

---

### 5. New drug approved for advanced pancreatic cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_fb068eb5540424c0` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-09 (79d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-class-targeted-therapy-metastatic-pancreatic-cancer) |
| **Suggested `factor.slug`** | `ras_inhibitor` |
| **Suggested `outcome.slug`** | `metastatic_pancreatic_cancer` |

**Summary.** The FDA has approved a new targeted therapy for metastatic pancreatic cancer. It is the first of its kind to treat the most common form of this aggressive disease.

**Why it matters.** Patients with advanced pancreatic cancer now have a new treatment option approved ahead of schedule.

**Seed direction.** Search PubMed for `ras_inhibitor metastatic_pancreatic_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_fb068eb5540424c0"`

---

### 6. New drug approved for advanced pancreatic cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_197794650cda0485` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-13 (75d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854429) |
| **Suggested `factor.slug`** | `new_pancreatic_cancer_drug` |
| **Suggested `outcome.slug`** | `metastatic_pancreatic_cancer` |

**Summary.** The FDA has approved a first-in-class therapy for metastatic pancreatic cancer. This marks the first new treatment option in years for this aggressive disease.

**Why it matters.** Patients with advanced pancreatic cancer now have a new treatment option approved by the FDA.

**Seed direction.** Search PubMed for `new_pancreatic_cancer_drug metastatic_pancreatic_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_197794650cda0485"`

---

### 7. FDA Approves First Treatment for Advanced Bladder Cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_5b1c7b88ed5b24a9` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-15 (73d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-treatment-certain-people-bcg-unresponsive-bladder-cancer) |
| **Suggested `factor.slug`** | `bcg_unresponsive_bladder_cancer_treatment` |
| **Suggested `outcome.slug`** | `bladder_cancer_response` |

**Summary.** The FDA has approved a new treatment for adults with certain types of bladder cancer that no longer respond to BCG therapy. This approval marks the first option for this specific group of patients.

**Why it matters.** People with advanced bladder cancer that doesn’t respond to standard therapy now have a new treatment option.

**Seed direction.** Search PubMed for `bcg_unresponsive_bladder_cancer_treatment bladder_cancer_response` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_5b1c7b88ed5b24a9"`

---

### 8. New treatment approved for aggressive bladder cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b8a7c0e2049d627e` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-15 (73d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/resources-information-approved-drugs/fda-approves-expanded-indication-nogapendekin-alfa-inbakicept-pmln-bcg-unresponsive-non-muscle) |
| **Suggested `factor.slug`** | `nogapendekin_alfa_inbakicept` |
| **Suggested `outcome.slug`** | `bladder_cancer_progression` |

**Summary.** The FDA has approved a new treatment for adults with BCG-unresponsive non-muscle invasive bladder cancer. It is used in combination with BCG to help prevent cancer progression.

**Why it matters.** If you or a loved one has this type of bladder cancer, this approval offers a new treatment option after BCG failure.

**Seed direction.** Search PubMed for `nogapendekin_alfa_inbakicept bladder_cancer_progression` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_b8a7c0e2049d627e"`

---

### 9. New drug recommended for approval in Europe for pancreatic cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_adc710a9c539df29` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-16 (72d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/10/16/biotech-news-revmed-pancreatic-cancer-drug-nears-european-approval/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `pancreatic_cancer_drug` |
| **Suggested `outcome.slug`** | `pancreatic_cancer` |

**Summary.** European regulators have recommended approval for a new pancreatic cancer drug following FDA approval. The recommendation marks a key step toward wider availability in Europe.

**Why it matters.** This could mean faster access to a new treatment option for patients with advanced pancreatic cancer in Europe.

**Seed direction.** Search PubMed for `pancreatic_cancer_drug pancreatic_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_adc710a9c539df29"`

---

### 10. New cancer drug gets full FDA approval after proven benefit

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_cc3ab2f08f1d152f` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-18 (70d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/resources-information-approved-drugs/verified-clinical-benefit-cancer-accelerated-approvals) |
| **Suggested `factor.slug`** | `cancer_drug` |
| **Suggested `outcome.slug`** | `cancer_outcome` |

**Summary.** Several cancer drugs previously granted accelerated approval have now received full FDA approval after postmarketing trials confirmed their clinical benefit. These approvals apply to specific blood and solid tumor cancers.

**Why it matters.** Patients and doctors can now rely on these treatments as proven options for certain cancers.

**Seed direction.** Search PubMed for `cancer_drug cancer_outcome` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_cc3ab2f08f1d152f"`

---

### 11. New immunotherapy may let some rectal cancer patients skip chemo, radiation, and surgery

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_154f8e2b8fa04d0d` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-20 (68d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-immunotherapy-may-allow-certain-patients-rectal-cancer-avoid-chemotherapy-radiation-and) |
| **Suggested `factor.slug`** | `dostarlimab` |
| **Suggested `outcome.slug`** | `rectal_cancer` |

**Summary.** The FDA approved a new use of immunotherapy for certain patients with locally advanced rectal cancer. This treatment may allow some to avoid chemotherapy, radiation, and surgery.

**Why it matters.** If you or a loved one has rectal cancer, ask your doctor if you might be eligible for this treatment option.

**Seed direction.** Search PubMed for `dostarlimab rectal_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_154f8e2b8fa04d0d"`

---

### 12. New drug gets FDA approval for advanced rectal cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_2ae03698430d7f2f` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-20 (68d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/resources-information-approved-drugs/fda-grants-accelerated-approval-dostarlimab-locally-advanced-rectal-cancer) |
| **Suggested `factor.slug`** | `dostarlimab` |
| **Suggested `outcome.slug`** | `rectal_cancer` |

**Summary.** The FDA has granted accelerated approval to a new drug for locally advanced rectal cancer. This approval is based on tumor response rates observed in clinical trials.

**Why it matters.** People with this type of rectal cancer now have a new treatment option approved by the FDA.

**Seed direction.** Search PubMed for `dostarlimab rectal_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_2ae03698430d7f2f"`

---

### 13. FDA approves new drug for lung cancer with RET gene change

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f980e8e8bd67b97b` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-21 (67d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/drug-approvals-and-databases/fda-approves-pralsetinib-non-small-cell-lung-cancer-ret-gene-fusions) |
| **Suggested `factor.slug`** | `pralsetinib` |
| **Suggested `outcome.slug`** | `non_small_cell_lung_cancer_ret_fusion` |

**Summary.** The FDA has approved pralsetinib for non-small cell lung cancer patients with RET gene fusions. This approval is based on clinical trial results showing significant tumor response in this specific genetic subgroup.

**Why it matters.** If you or a loved one has lung cancer with a RET gene fusion, this drug may be a treatment option worth discussing with your doctor.

**Seed direction.** Search PubMed for `pralsetinib non_small_cell_lung_cancer_ret_fusion` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_f980e8e8bd67b97b"`

---

### 14. New melanoma vaccine cuts recurrence risk by 42%

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a97e596b2014a1c8` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-22 (66d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/10/22/esmo-moderna-merck-cancer-vaccine-intismeran-data-released/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `mRNA_cancer_vaccine` |
| **Suggested `outcome.slug`** | `melanoma_recurrence` |

**Summary.** A personalized mRNA cancer vaccine reduced the risk of melanoma returning by 42% compared to standard treatment. The results came from a large clinical trial in patients with high-risk melanoma.

**Why it matters.** This vaccine may help prevent melanoma from coming back after surgery—talk to your doctor about new treatment options.

**Seed direction.** Search PubMed for `mRNA_cancer_vaccine melanoma_recurrence` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_a97e596b2014a1c8"`

---

### 15. New approval for cancer treatment in high-TMB tumors

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_6bcb430c57ae9162` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-23 (65d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/resources-information-approved-drugs/fda-grants-traditional-approval-pembrolizumab-or-pembrolizumab-and-berahyaluronidase-alfa-pmph) |
| **Suggested `factor.slug`** | `pembrolizumab` |
| **Suggested `outcome.slug`** | `tmb_h_cancer` |

**Summary.** The FDA has granted traditional approval for a treatment in patients with unresectable or metastatic solid tumors that have high tumor mutational burden. The approval includes a new indication based on updated clinical data.

**Why it matters.** Patients with certain advanced cancers may now have access to a new treatment option backed by FDA approval.

**Seed direction.** Search PubMed for `pembrolizumab tmb_h_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_6bcb430c57ae9162"`

---

### 16. New lung cancer treatment cuts death risk by more than half

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b6b219dca86cf5bb` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-24 (64d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/esmo26-amgens-imdelltra-regimen-more-than-halves-risk-of-death-in-phase-3-lung-cancer-trial/) |
| **Suggested `factor.slug`** | `imdeltra_plus_imfinzi` |
| **Suggested `outcome.slug`** | `overall_survival` |

**Summary.** In a phase 3 trial, adding a new drug to standard treatment reduced the risk of death by 58% in certain small cell lung cancer patients. The results were compared to standard treatment alone.

**Why it matters.** People with certain lung cancers may now have a significantly better chance of survival with this new combination therapy.

**Seed direction.** Search PubMed for `imdeltra_plus_imfinzi overall_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_b6b219dca86cf5bb"`

---

### 17. New drug added to prostate cancer treatment reduces spread risk

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_34487fe908d304a2` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-24 (64d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42921729/) |
| **Suggested `factor.slug`** | `enzalutamide` |
| **Suggested `outcome.slug`** | `metastasis_free_survival` |

**Summary.** Adding a daily oral drug to standard therapy reduced the risk of cancer spreading in men with high-risk prostate cancer. The study found a significant improvement in metastasis-free survival over 24 months.

**Why it matters.** Men with high-risk prostate cancer may benefit from this treatment combination to lower the chance of cancer spreading.

**Seed direction.** Search PubMed for `enzalutamide metastasis_free_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_34487fe908d304a2"`

---

### 18. First effective cancer vaccine shows promise in multiple tumors

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e3c1c7d3ee4af58d` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-25 (63d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/10/25/mrna-cancer-vaccine-merck-moderna-esmo-intismeran-next-applications/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `mrna_cancer_vaccine` |
| **Suggested `outcome.slug`** | `cancer_survival` |

**Summary.** A new mRNA-based cancer vaccine has shown success in treating certain cancers. Researchers are now testing it in additional tumor types.

**Why it matters.** This marks the first time a cancer vaccine has proven effective, offering hope for broader treatments in the future.

**Seed direction.** Search PubMed for `mrna_cancer_vaccine cancer_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_e3c1c7d3ee4af58d"`

---

### 19. New lung cancer drug cuts death risk by 44% in trial

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_45bbae2461fe2a6f` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-25 (63d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/esmo26-roche-details-magnitude-of-its-kras-g12c-inhibitors-win-over-rivals-in-lung-cancer-trial/) |
| **Suggested `factor.slug`** | `kras_g12c_inhibitor` |
| **Suggested `outcome.slug`** | `overall_survival` |

**Summary.** In a head-to-head trial, a new drug for non-small cell lung cancer reduced the risk of death by 44% compared to older treatments. The trial included patients previously treated with other therapies.

**Why it matters.** If you or a loved one has this type of lung cancer, this treatment may offer a significant survival advantage.

**Seed direction.** Search PubMed for `kras_g12c_inhibitor overall_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_45bbae2461fe2a6f"`

---

### 20. New drug shows promise for lung cancer with KRAS mutation

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_8ec1e58823b7e321` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-26 (62d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/10/26/roche-kras-drug-divarasib-lung-cancer-treatment-win/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `divarasib` |
| **Suggested `outcome.slug`** | `lung_cancer_kras` |

**Summary.** A Roche drug improved outcomes in patients with a specific type of lung cancer. Results from a major study showed meaningful benefits in survival and disease control.

**Why it matters.** People with this common lung cancer subtype now have a new treatment option that may extend life and improve outcomes.

**Seed direction.** Search PubMed for `divarasib lung_cancer_kras` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_8ec1e58823b7e321"`

---

### 21. New drug cuts death risk by one-third in advanced endometrial cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_22fa798280f1e32d` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-26 (62d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/10/26/merck-kelun-sac-tmt-endometrial-cancer-study-esmo-2026/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `targeted_drug` |
| **Suggested `outcome.slug`** | `overall_survival` |

**Summary.** A Phase 3 trial showed a targeted drug reduced the risk of death by one-third in patients with advanced endometrial cancer. The results were based on overall survival data from the study.

**Why it matters.** This treatment offers new hope for patients with advanced endometrial cancer, potentially improving survival rates.

**Seed direction.** Search PubMed for `targeted_drug overall_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_22fa798280f1e32d"`

---

### 22. New drug combo extends survival in lung cancer with resistance

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_ba74938210ba94fa` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-26 (62d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42928710/) |
| **Suggested `factor.slug`** | `egfr_met_combination` |
| **Suggested `outcome.slug`** | `progression_free_survival` |

**Summary.** In patients with advanced lung cancer resistant to EGFR therapy and with MET amplification, a combination of two targeted drugs improved outcomes compared to chemotherapy. The trial showed a significant benefit in progression-free survival.

**Why it matters.** If you or a loved one has EGFR-mutated lung cancer that stopped responding to treatment, this combo may offer a better option than chemotherapy.

**Seed direction.** Search PubMed for `egfr_met_combination progression_free_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_ba74938210ba94fa"`

---

### 23. New drug combo approved for advanced prostate cancer with specific gene mutations

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_3f13862c1b79578e` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-27 (61d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/resources-information-approved-drugs/fda-approves-talazoparib-enzalutamide-metastatic-androgen-pathway-modulation-naive-or-sensitive) |
| **Suggested `factor.slug`** | `talazoparib_enzalutamide_combo` |
| **Suggested `outcome.slug`** | `metastatic_prostate_cancer` |

**Summary.** The FDA has approved a combination of talazoparib and enzalutamide for adults with metastatic prostate cancer linked to HRR gene mutations. This treatment is for patients who haven't received prior androgen pathway modulation therapy.

**Why it matters.** Men with certain advanced prostate cancers may now have a new treatment option approved by the FDA.

**Seed direction.** Search PubMed for `talazoparib_enzalutamide_combo metastatic_prostate_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_3f13862c1b79578e"`

---

### 24. New guidance on PARP inhibitors for ovarian cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_236cb9e7c93a47b7` |
| **Stage** | Guideline |
| **Published** | 2026-10-27 (61d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42945508/) |
| **Suggested `factor.slug`** | `parp_inhibitors` |
| **Suggested `outcome.slug`** | `ovarian_cancer_outcomes` |

**Summary.** This updated guideline reviews 79 studies on PARP inhibitors for epithelial ovarian cancer. It provides evidence-based recommendations on testing for DNA repair defects and using these drugs to improve outcomes.

**Why it matters.** Women with ovarian cancer should discuss PARP inhibitor therapy and genetic testing with their doctor to guide treatment decisions.

**Seed direction.** Search PubMed for `parp_inhibitors ovarian_cancer_outcomes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_236cb9e7c93a47b7"`

---

### 25. New treatment combo improves survival for early lung cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e09440eed3ac5880` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-28 (60d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42950173/) |
| **Suggested `factor.slug`** | `pembrolizumab` |
| **Suggested `outcome.slug`** | `overall_survival` |

**Summary.** Adding a key immune therapy to radiation improved outcomes in people with early-stage lung cancer who couldn’t have surgery. The study showed a significant reduction in cancer progression or death.

**Why it matters.** If you or a loved one has early-stage lung cancer and can’t have surgery, this treatment may offer better outcomes.

**Seed direction.** Search PubMed for `pembrolizumab overall_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_e09440eed3ac5880"`

---

### 26. New guidance for advanced lung cancer with specific genetic changes

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_4fbb3cc990301303` |
| **Stage** | Guideline |
| **Published** | 2026-10-29 (59d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42956324/) |
| **Suggested `factor.slug`** | `targeted_therapy` |
| **Suggested `outcome.slug`** | `non_small_cell_lung_cancer` |

**Summary.** The latest ASCO living guideline updates treatment recommendations for stage IV non-small cell lung cancer patients with driver alterations. It provides evidence-based guidance on targeted therapies based on continuous review of emerging data.

**Why it matters.** Patients with certain lung cancer gene changes should discuss updated treatment options with their doctor.

**Seed direction.** Search PubMed for `targeted_therapy non_small_cell_lung_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_4fbb3cc990301303"`

---

### 27. Genomic testing helps decide chemotherapy for early breast cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_cb2ac79f30eef936` |
| **Stage** | Guideline |
| **Published** | 2026-10-30 (58d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42962160/) |
| **Suggested `factor.slug`** | `genomic_testing` |
| **Suggested `outcome.slug`** | `chemotherapy_avoidance` |

**Summary.** A new analysis shows that genomic testing can accurately identify which women with early-stage breast cancer can safely avoid chemotherapy. The results support updated guidelines recommending personalized treatment based on genetic risk scores.

**Why it matters.** Women with early breast cancer can now avoid unnecessary chemo if their tumor has a low genetic risk score.

**Seed direction.** Search PubMed for `genomic_testing chemotherapy_avoidance` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_cb2ac79f30eef936"`

---

### 28. FDA approves first DNA-based therapy for recurring throat tumors

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a6b5fd2dc7f769c6` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-31 (57d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-plasmid-dna-based-immunotherapy-adults-recurrent-respiratory-papillomatosis) |
| **Suggested `factor.slug`** | `plasmid_dna_therapy` |
| **Suggested `outcome.slug`** | `recurrent_respiratory_papillomatosis` |

**Summary.** The FDA has approved a new plasmid DNA therapy for adults with recurrent respiratory papillomatosis. It is the first such treatment approved for this rare condition.

**Why it matters.** This approval offers a new treatment option for adults with recurring throat tumors caused by HPV.

**Seed direction.** Search PubMed for `plasmid_dna_therapy recurrent_respiratory_papillomatosis` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_a6b5fd2dc7f769c6"`

---

### 29. New staging system improves survival prediction for medullary thyroid cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_69be8d38f2ce8c7d` |
| **Stage** | Guideline |
| **Published** | 2026-11-04 (53d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42981561/) |
| **Suggested `factor.slug`** | `refined_staging_system` |
| **Suggested `outcome.slug`** | `disease_specific_survival` |

**Summary.** A multinational study of 43 centers refined the staging system for medullary thyroid cancer. The updated system better predicts disease-specific survival compared to the previous version.

**Why it matters.** This new staging system helps doctors more accurately assess patient prognosis and guide treatment decisions.

**Seed direction.** Search PubMed for `refined_staging_system disease_specific_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_69be8d38f2ce8c7d"`

---

### 30. New drug approved for advanced head and neck cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_867051790657271d` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-06 (51d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-grants-accelerated-approval-new-treatment-head-and-neck-squamous-cell-carcinoma) |
| **Suggested `factor.slug`** | `amivantamab_hyaluronidase` |
| **Suggested `outcome.slug`** | `head_and_neck_squamous_cell_carcinoma` |

**Summary.** The FDA has approved a new treatment for adults with recurrent or metastatic head and neck squamous cell carcinoma that has worsened after platinum-based chemotherapy.

**Why it matters.** This approval offers a new option for patients with advanced head and neck cancer who have limited treatment choices.

**Seed direction.** Search PubMed for `amivantamab_hyaluronidase head_and_neck_squamous_cell_carcinoma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_867051790657271d"`

---

### 31. New drug approved for advanced head and neck cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_399c9466a3cdf069` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-06 (51d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/resources-information-approved-drugs/fda-grants-accelerated-approval-amivantamab-and-hyaluronidase-lpuj-recurrent-or-metastatic-head-and) |
| **Suggested `factor.slug`** | `amivantamab_hyaluronidase` |
| **Suggested `outcome.slug`** | `head_and_neck_squamous_cell_carcinoma` |

**Summary.** The FDA has approved a new drug combination for adults with recurrent or metastatic head and neck squamous cell carcinoma. It is for patients whose cancer has progressed after platinum-based chemotherapy and anti-PD-(L)1 therapy.

**Why it matters.** This approval offers a new treatment option for patients with advanced head and neck cancer who have limited choices.

**Seed direction.** Search PubMed for `amivantamab_hyaluronidase head_and_neck_squamous_cell_carcinoma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_399c9466a3cdf069"`

---

### 32. New drug approved for recurrent head and neck cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_6a213b70881e7391` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-06 (51d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/jjs-rybrevant-nets-fda-approval-in-head-and-neck-cancer/) |
| **Suggested `factor.slug`** | `rybrevant` |
| **Suggested `outcome.slug`** | `head_and_neck_cancer` |

**Summary.** The FDA has approved a new treatment for head and neck cancer that has returned after chemotherapy and immunotherapy. This is the first approval in over a decade for this type of cancer.

**Why it matters.** Patients with recurrent head and neck cancer now have a new treatment option after failing prior therapies.

**Seed direction.** Search PubMed for `rybrevant head_and_neck_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_6a213b70881e7391"`

---

### 33. New drug approved for advanced small cell lung cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_672dd645349c4065` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-07 (50d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-grants-traditional-approval-tarlatamab-dlle-extensive-stage-small-cell-lung-cancer) |
| **Suggested `factor.slug`** | `tarlatamab_dlle` |
| **Suggested `outcome.slug`** | `extensive_stage_small_cell_lung_cancer` |

**Summary.** Tarlatamab-dlle received full FDA approval for adults with extensive-stage small cell lung cancer that worsened after platinum chemotherapy. It is the first new treatment approved for this condition in over a decade.

**Why it matters.** Patients with advanced small cell lung cancer now have a new treatment option after chemotherapy failure.

**Seed direction.** Search PubMed for `tarlatamab_dlle extensive_stage_small_cell_lung_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_672dd645349c4065"`

---

### 34. New safety warnings for common chemotherapy drugs

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_1db7a8a8df93d256` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-07 (50d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/safety-labeling-update-capecitabine-and-fluorouracil-5-fu-risks-associated-dihydropyrimidine) |
| **Suggested `factor.slug`** | `capecitabine_fluorouracil` |
| **Suggested `outcome.slug`** | `dpd_deficiency_toxicity` |

**Summary.** The FDA updated labels for two common chemotherapy drugs to warn about severe side effects in people with a rare genetic deficiency. This deficiency affects how the body processes the drugs, increasing the risk of life-threatening reactions.

**Why it matters.** If you're on this chemotherapy, ask your doctor if you should be tested for a genetic condition that raises your risk of serious side effects.

**Seed direction.** Search PubMed for `capecitabine_fluorouracil dpd_deficiency_toxicity` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_1db7a8a8df93d256"`

---

### 35. FDA approves new treatment for aggressive bladder cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_973459ce20b1c7b9` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-08 (49d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-gemcitabine-intravesical-system-non-muscle-invasive-bladder-cancer) |
| **Suggested `factor.slug`** | `gemcitabine_intravesical_system` |
| **Suggested `outcome.slug`** | `non_muscle_invasive_bladder_cancer` |

**Summary.** The FDA has approved gemcitabine delivered directly into the bladder for adults with high-risk non-muscle invasive bladder cancer that did not respond to BCG therapy. This treatment offers a new option for patients with limited alternatives.

**Why it matters.** If you or a loved one has BCG-unresponsive bladder cancer, this approval means a new treatment option is now available.

**Seed direction.** Search PubMed for `gemcitabine_intravesical_system non_muscle_invasive_bladder_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_973459ce20b1c7b9"`

---

### 36. New drug combo approved for BRCA2-mutated prostate cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_307f70fecf5e0204` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-08 (49d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-niraparib-and-abiraterone-acetate-plus-prednisone-brca2-mutated-metastatic-castration) |
| **Suggested `factor.slug`** | `niraparib_abiraterone_prednisone` |
| **Suggested `outcome.slug`** | `brca2_mutation_prostate_cancer` |

**Summary.** The FDA has approved a combination of niraparib and abiraterone acetate with prednisone for adults with BRCA2-mutated metastatic castration-sensitive prostate cancer. This approval is based on clinical trial results showing improved outcomes in this specific subgroup.

**Why it matters.** Men with BRCA2-mutated prostate cancer now have a new FDA-approved treatment option that may improve survival.

**Seed direction.** Search PubMed for `niraparib_abiraterone_prednisone brca2_mutation_prostate_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_307f70fecf5e0204"`

---

### 37. Alectinib approved for early-stage lung cancer with ALK mutation

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_28df138a09674f07` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-08 (49d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-alectinib-adjuvant-treatment-alk-positive-non-small-cell-lung-cancer) |
| **Suggested `factor.slug`** | `alectinib` |
| **Suggested `outcome.slug`** | `recurrence_of_alk_positive_nsclc` |

**Summary.** The FDA has approved alectinib as a follow-up treatment after surgery for people with ALK-positive non-small cell lung cancer. This approval is based on evidence showing it reduces the risk of cancer returning.

**Why it matters.** If you or a loved one has ALK-positive lung cancer, this treatment may help prevent the cancer from coming back after surgery.

**Seed direction.** Search PubMed for `alectinib recurrence_of_alk_positive_nsclc` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_28df138a09674f07"`

---

### 38. New drug combo approved for certain lung cancer patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_af5144f4e2eee96f` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-08 (49d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-amivantamab-vmjw-carboplatin-and-pemetrexed-non-small-cell-lung-cancer-egfr-exon-19) |
| **Suggested `factor.slug`** | `amivantamab_carboplatin_pemetrexed` |
| **Suggested `outcome.slug`** | `non_small_cell_lung_cancer` |

**Summary.** The FDA has approved a combination of amivantamab, carboplatin, and pemetrexed for adults with advanced non-small cell lung cancer driven by specific EGFR mutations. This approval is based on clinical trial results showing improved outcomes in patients with EGFR exon 19 deletions or L858R mutations.

**Why it matters.** Patients with certain EGFR-mutated lung cancers now have a new FDA-approved treatment option that may improve survival.

**Seed direction.** Search PubMed for `amivantamab_carboplatin_pemetrexed non_small_cell_lung_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_af5144f4e2eee96f"`

---

### 39. New drug approved for rare lung cancer with EGFR exon 20 mutations

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_2beec4d9338a3291` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-08 (49d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-amivantamab-vmjw-egfr-exon-20-insertion-mutated-non-small-cell-lung-cancer-indications) |
| **Suggested `factor.slug`** | `amivantamab` |
| **Suggested `outcome.slug`** | `egfr_exon20_mutated_nsclc` |

**Summary.** The FDA has approved amivantamab-vmjw combined with chemotherapy for first-line treatment of advanced non-small cell lung cancer with EGFR exon 20 insertions. This approval is based on clinical trial results showing improved outcomes in this specific subtype.

**Why it matters.** Patients with this rare lung cancer type now have a new first-line treatment option approved by the FDA.

**Seed direction.** Search PubMed for `amivantamab egfr_exon20_mutated_nsclc` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_2beec4d9338a3291"`

---

### 40. New subcutaneous form of cancer immunotherapy approved

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_fb5163c6506b94ce` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-09 (48d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-atezolizumab-and-hyaluronidase-tqjs-subcutaneous-injection) |
| **Suggested `factor.slug`** | `atezolizumab_hyaluronidase` |
| **Suggested `outcome.slug`** | `cancer` |

**Summary.** The FDA has approved a new subcutaneous version of a cancer immunotherapy drug for all adult uses previously available only as an intravenous infusion. This change allows for faster, easier administration in outpatient settings.

**Why it matters.** Patients may now receive this cancer treatment in less time with fewer clinic visits, improving access and convenience.

**Seed direction.** Search PubMed for `atezolizumab_hyaluronidase cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_fb5163c6506b94ce"`

---

### 41. New drug approved for chronic graft-versus-host disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_82c1a1a700c9651d` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-09 (48d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-axatilimab-csfr-chronic-graft-versus-host-disease) |
| **Suggested `factor.slug`** | `axatilimab_csfr` |
| **Suggested `outcome.slug`** | `chronic_graft_vs_host_disease` |

**Summary.** The FDA has approved axatilimab-csfr for adults with chronic graft-versus-host disease who have not responded to at least two prior treatments. It is a colony stimulating factor-1 receptor-blocking antibody.

**Why it matters.** Patients with this rare immune condition now have a new treatment option after failing earlier therapies.

**Seed direction.** Search PubMed for `axatilimab_csfr chronic_graft_vs_host_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_82c1a1a700c9651d"`

---

### 42. FDA approves new drug for advanced skin cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_cebe393662e72642` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-09 (48d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-cosibelimab-ipdl-metastatic-or-locally-advanced-cutaneous-squamous-cell-carcinoma) |
| **Suggested `factor.slug`** | `cosibelimab_ipdl` |
| **Suggested `outcome.slug`** | `metastatic_cutaneous_squamous_cell_carcinoma` |

**Summary.** The FDA has approved cosibelimab-ipdl for adults with metastatic or locally advanced cutaneous squamous cell carcinoma. This is a PD-L1 blocking antibody designed to help the immune system attack cancer cells.

**Why it matters.** People with advanced skin cancer now have a new treatment option approved by the FDA.

**Seed direction.** Search PubMed for `cosibelimab_ipdl metastatic_cutaneous_squamous_cell_carcinoma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_cebe393662e72642"`

---

### 43. FDA approves new drug for early-stage lung cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_aa633f775393eaed` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-09 (48d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-durvalumab-limited-stage-small-cell-lung-cancer) |
| **Suggested `factor.slug`** | `durvalumab` |
| **Suggested `outcome.slug`** | `limited_stage_small_cell_lung_cancer` |

**Summary.** The FDA has approved durvalumab for adults with limited-stage small cell lung cancer who have not had disease progression after chemotherapy and radiation. This approval is based on clinical trial results showing improved outcomes in this patient group.

**Why it matters.** If you or a loved one has early-stage small cell lung cancer, this drug may be an option after standard treatment.

**Seed direction.** Search PubMed for `durvalumab limited_stage_small_cell_lung_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_aa633f775393eaed"`

---

### 44. New drug approved for ALK-positive lung cancer patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_8bbc808668236836` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-09 (48d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-ensartinib-alk-positive-locally-advanced-or-metastatic-non-small-cell-lung-cancer) |
| **Suggested `factor.slug`** | `ensartinib` |
| **Suggested `outcome.slug`** | `alk_positive_nsclc` |

**Summary.** The FDA has approved ensartinib for adults with ALK-positive advanced or metastatic non-small cell lung cancer who haven't taken an ALK inhibitor before. It's the first treatment approved specifically for this group without prior ALK inhibitor use.

**Why it matters.** If you or a loved one has ALK-positive lung cancer and hasn't had prior ALK inhibitor treatment, this drug is now an approved option.

**Seed direction.** Search PubMed for `ensartinib alk_positive_nsclc` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_8bbc808668236836"`

---

### 45. New treatment extends progression-free survival in multiple myeloma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_25297157e250790a` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-09 (48d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43002730/) |
| **Suggested `factor.slug`** | `daratumumab_bortezomib_lenalidomide_dexamethasone` |
| **Suggested `outcome.slug`** | `progression_free_survival` |

**Summary.** In newly diagnosed multiple myeloma, the combination therapy significantly improved progression-free survival compared to standard treatment. Median progression-free survival has not yet been reached in either transplant-eligible or ineligible patients.

**Why it matters.** Patients with newly diagnosed multiple myeloma may live longer without disease progression with this treatment option.

**Seed direction.** Search PubMed for `daratumumab_bortezomib_lenalidomide_dexamethasone progression_free_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_25297157e250790a"`

---

### 46. New drug gets FDA approval for aggressive lymphoma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_66cf9049d05ee60a` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-10 (47d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-pirtobrutinib-relapsed-or-refractory-mantle-cell-lymphoma) |
| **Suggested `factor.slug`** | `pirtobrutinib` |
| **Suggested `outcome.slug`** | `mantle_cell_lymphoma` |

**Summary.** Pirtobrutinib has received accelerated FDA approval for patients with relapsed or refractory mantle cell lymphoma. The approval is based on clinical trial results showing response in patients who no longer benefit from other treatments.

**Why it matters.** This approval offers a new treatment option for patients with a hard-to-treat form of lymphoma who have run out of other choices.

**Seed direction.** Search PubMed for `pirtobrutinib mantle_cell_lymphoma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_66cf9049d05ee60a"`

---

### 47. New drug approved for advanced leukemia after prior treatments

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e8e5e5b53b7e1880` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-10 (47d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-pirtobrutinib-chronic-lymphocytic-leukemia-and-small-lymphocytic) |
| **Suggested `factor.slug`** | `pirtobrutinib` |
| **Suggested `outcome.slug`** | `chronic_lymphocytic_leukemia` |

**Summary.** Pirtobrutinib is approved for adults with chronic lymphocytic leukemia or small lymphocytic lymphoma who have had at least two prior therapies, including a BTK inhibitor. It offers a new option for patients whose disease has progressed on earlier treatments.

**Why it matters.** If you or a loved one has advanced CLL/SLL and has tried two prior treatments, this drug may be an option to discuss with your doctor.

**Seed direction.** Search PubMed for `pirtobrutinib chronic_lymphocytic_leukemia` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_e8e5e5b53b7e1880"`

---

### 48. New drug approved for certain ovarian cancers

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a96ddb69cd7dbefc` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-10 (47d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-mirvetuximab-soravtansine-gynx-fra-positive-platinum-resistant) |
| **Suggested `factor.slug`** | `mirvetuximab_soravtansine` |
| **Suggested `outcome.slug`** | `frα_positive_platinum_resistant_ovarian_cancer` |

**Summary.** The FDA has approved mirvetuximab soravtansine for patients with FRα-positive, platinum-resistant ovarian, fallopian tube, or peritoneal cancer. This approval is based on clinical trial results showing meaningful responses in a hard-to-treat group.

**Why it matters.** If you or a loved one has this type of cancer, ask your doctor if this drug is an option.

**Seed direction.** Search PubMed for `mirvetuximab_soravtansine frα_positive_platinum_resistant_ovarian_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_a96ddb69cd7dbefc"`

---

### 49. New CAR-T therapy approved for advanced follicular lymphoma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_821c34a6a6aee1eb` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-10 (47d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-lisocabtagene-maraleucel-follicular-lymphoma) |
| **Suggested `factor.slug`** | `lisocabtagene_maraleucel` |
| **Suggested `outcome.slug`** | `follicular_lymphoma` |

**Summary.** The FDA has approved lisocabtagene maraleucel for adults with follicular lymphoma that has returned or worsened after at least two prior treatments.

**Why it matters.** This approval offers a new treatment option for patients with advanced lymphoma who have limited choices.

**Seed direction.** Search PubMed for `lisocabtagene_maraleucel follicular_lymphoma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_821c34a6a6aee1eb"`

---

### 50. New guidelines update treatment for early-stage nasopharyngeal cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c81145f0857cf4ac` |
| **Stage** | Guideline |
| **Published** | 2026-11-10 (47d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43008242/) |
| **Suggested `factor.slug`** | `chemoradiotherapy` |
| **Suggested `outcome.slug`** | `nasopharyngeal_carcinoma_survival` |

**Summary.** The updated CSCO-ASCO guideline offers new recommendations for treating non-metastatic nasopharyngeal cancer using combined chemotherapy and radiotherapy. It includes updated approaches to radiation targeting, chemotherapy timing, and immunotherapy use.

**Why it matters.** Patients with early-stage nasopharyngeal cancer should discuss the latest treatment options with their doctor to ensure they receive the most current care.

**Seed direction.** Search PubMed for `chemoradiotherapy nasopharyngeal_carcinoma_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_c81145f0857cf4ac"`

---

### 51. US cancer deaths keep falling, mainly due to lung cancer drop

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_6da17c3d13f5cae4` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-10 (47d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2855640) |
| **Suggested `factor.slug`** | `lung_cancer_prevention` |
| **Suggested `outcome.slug`** | `cancer_mortality` |

**Summary.** Cancer mortality in the U.S. continues to decline, with lung cancer deaths driving the trend. The latest annual report shows sustained progress in reducing cancer-related deaths.

**Why it matters.** This trend shows that prevention and early detection are working—stay up to date with screenings and avoid smoking.

**Seed direction.** Search PubMed for `lung_cancer_prevention cancer_mortality` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_6da17c3d13f5cae4"`

---

### 52. FDA approves new drug for painful joint tumor

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_d32c9491ca11df3e` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-11 (46d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-pimicotinib-symptomatic-tenosynovial-giant-cell-tumor) |
| **Suggested `factor.slug`** | `pimicotinib` |
| **Suggested `outcome.slug`** | `tenosynovial_giant_cell_tumor` |

**Summary.** Pimicotinib is approved for adults with symptomatic tenosynovial giant cell tumor when surgery could cause serious harm. The approval is based on clinical trial results showing meaningful symptom improvement.

**Why it matters.** If you have a painful joint tumor that’s hard to treat, this drug offers a new option to reduce symptoms without major surgery.

**Seed direction.** Search PubMed for `pimicotinib tenosynovial_giant_cell_tumor` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_d32c9491ca11df3e"`

---

### 53. New drug gets FDA approval for multiple myeloma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c408e4fbb0ea0a88` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-11 (46d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-elranatamab-bcmm-multiple-myeloma) |
| **Suggested `factor.slug`** | `elranatamab` |
| **Suggested `outcome.slug`** | `multiple_myeloma` |

**Summary.** The FDA has granted accelerated approval to a new treatment for multiple myeloma. This decision is based on clinical trial results showing meaningful responses in patients with advanced disease.

**Why it matters.** People with advanced multiple myeloma now have a new treatment option approved by the FDA.

**Seed direction.** Search PubMed for `elranatamab multiple_myeloma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_c408e4fbb0ea0a88"`

---

### 54. New immunotherapy approved for advanced cancers with DNA repair defect

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_03a0aade9184a666` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-11 (46d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-dostarlimab-gxly-dmmr-advanced-solid-tumors) |
| **Suggested `factor.slug`** | `dostarlimab_gxly` |
| **Suggested `outcome.slug`** | `dmmr_advanced_solid_tumors` |

**Summary.** The FDA has approved dostarlimab-gxly for advanced solid tumors with mismatch repair deficiency. A companion diagnostic test was also approved to identify eligible patients.

**Why it matters.** If you or a loved one has an advanced solid tumor, ask your doctor if testing for DNA repair defects could open access to this treatment.

**Seed direction.** Search PubMed for `dostarlimab_gxly dmmr_advanced_solid_tumors` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_03a0aade9184a666"`

---

### 55. New drug combo gets FDA approval for light chain amyloidosis

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b3d7cadb341f13cd` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-11 (46d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-darzalex-faspro-newly-diagnosed-light-chain-amyloidosis) |
| **Suggested `factor.slug`** | `daratumumab_plus_bortezomib_cyclophosphamide_dexamethasone` |
| **Suggested `outcome.slug`** | `light_chain_amyloidosis` |

**Summary.** The FDA has approved a combination of daratumumab and other drugs for newly diagnosed light chain amyloidosis. This approval is based on clinical trial results showing meaningful responses in patients.

**Why it matters.** People with this rare blood disorder now have a new treatment option approved by the FDA.

**Seed direction.** Search PubMed for `daratumumab_plus_bortezomib_cyclophosphamide_dexamethasone light_chain_amyloidosis` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_b3d7cadb341f13cd"`

---

### 56. New drug approved for first-line treatment of chronic leukemia

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_d1013ba395f25f50` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-12 (45d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-asciminib-newly-diagnosed-chronic-myeloid-leukemia) |
| **Suggested `factor.slug`** | `asciminib` |
| **Suggested `outcome.slug`** | `chronic_myeloid_leukemia` |

**Summary.** The FDA has approved asciminib for adults with newly diagnosed chronic myeloid leukemia. It is the first new treatment approved for this condition in over a decade.

**Why it matters.** Patients with newly diagnosed chronic leukemia now have a new first-line treatment option with a different mechanism of action.

**Seed direction.** Search PubMed for `asciminib chronic_myeloid_leukemia` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_d1013ba395f25f50"`

---

### 57. New T-cell therapy approved for advanced synovial sarcoma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_749fd6e8ffeb6fce` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-12 (45d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-afamitresgene-autoleucel-unresectable-or-metastatic-synovial-sarcoma) |
| **Suggested `factor.slug`** | `afamitresgene_autoleucel` |
| **Suggested `outcome.slug`** | `synovial_sarcoma` |

**Summary.** Afamitresgene autoleucel, a genetically modified T-cell therapy, has been approved by the FDA for adults with unresectable or metastatic synovial sarcoma. The approval was based on clinical trial results showing objective responses in patients with this rare cancer.

**Why it matters.** This approval offers a new treatment option for adults with advanced synovial sarcoma, a rare and aggressive cancer.

**Seed direction.** Search PubMed for `afamitresgene_autoleucel synovial_sarcoma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_749fd6e8ffeb6fce"`

---

### 58. New drug combo gets FDA approval for certain colorectal cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_8e6e39392b837eea` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-12 (45d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-adagrasib-cetuximab-kras-g12c-mutated-colorectal-cancer) |
| **Suggested `factor.slug`** | `adagrasib_cetuximab_combo` |
| **Suggested `outcome.slug`** | `kras_g12c_colorectal_cancer` |

**Summary.** The FDA has approved a combination of adagrasib and cetuximab for adults with advanced colorectal cancer driven by a specific gene mutation. Approval was based on clinical trial results showing tumor response in patients with KRAS G12C-mutated tumors.

**Why it matters.** People with this rare form of colorectal cancer should ask their doctor if this approved treatment is right for them.

**Seed direction.** Search PubMed for `adagrasib_cetuximab_combo kras_g12c_colorectal_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_8e6e39392b837eea"`

---

### 59. FDA approves new form of entrectinib for young cancer patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_ffad2781ace49c33` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-12 (45d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-expands-pediatric-indication-entrectinib-and-approves-new-pellet-formulation) |
| **Suggested `factor.slug`** | `entrectinib` |
| **Suggested `outcome.slug`** | `ntrk_fusion_cancer` |

**Summary.** Entrectinib is now approved for children over 1 month with certain solid tumors caused by NTRK gene fusions. The approval includes a new pellet formulation for easier dosing.

**Why it matters.** Children with rare NTRK-fusion cancers now have a new treatment option approved for use from just one month old.

**Seed direction.** Search PubMed for `entrectinib ntrk_fusion_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_ffad2781ace49c33"`

---

### 60. New treatment approved for advanced endometrial cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_606d59d4a06d0853` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-12 (45d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-expands-endometrial-cancer-indication-dostarlimab-gxly-chemotherapy) |
| **Suggested `factor.slug`** | `dostarlimab_gxly` |
| **Suggested `outcome.slug`** | `endometrial_cancer` |

**Summary.** The FDA has approved a combination of a PD-1 inhibitor and chemotherapy for adults with advanced or recurrent endometrial cancer. The treatment includes initial chemotherapy followed by continued immunotherapy.

**Why it matters.** This approval offers a new standard option for patients with advanced endometrial cancer, potentially improving survival and treatment outcomes.

**Seed direction.** Search PubMed for `dostarlimab_gxly endometrial_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_606d59d4a06d0853"`

---

### 61. New drug approved for early-stage breast cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_16a5022a947a3a92` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-12 (45d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-expands-early-breast-cancer-indication-abemaciclib-endocrine-therapy) |
| **Suggested `factor.slug`** | `abemaciclib` |
| **Suggested `outcome.slug`** | `breast_cancer_recurrence` |

**Summary.** Abemaciclib with hormone therapy is now approved for early-stage HR-positive, HER2-negative breast cancer. It reduces the risk of cancer returning in adults after surgery.

**Why it matters.** If you or a loved one has early-stage HR-positive breast cancer, ask your doctor if this treatment option is right for you.

**Seed direction.** Search PubMed for `abemaciclib breast_cancer_recurrence` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_16a5022a947a3a92"`

---

### 62. New data show lower second cancer risk in female HL survivors

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_01a2c3b87f9756e2` |
| **Stage** | Guideline |
| **Published** | 2026-11-12 (45d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43019503/) |
| **Suggested `factor.slug`** | `treatment_era` |
| **Suggested `outcome.slug`** | `subsequent_primary_malignancy` |

**Summary.** Female Hodgkin lymphoma survivors treated in recent decades have lower risks of second cancers compared to those treated decades ago. The study analyzed over 60 years of treatment data across a large national cohort.

**Why it matters.** Women who survived Hodgkin lymphoma should discuss updated screening guidelines with their doctors based on treatment era.

**Seed direction.** Search PubMed for `treatment_era subsequent_primary_malignancy` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_01a2c3b87f9756e2"`

---

### 63. New drug approved for relapsed follicular lymphoma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_25e315b6dcaf756e` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-13 (44d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-zanubrutinib-relapsed-or-refractory-follicular-lymphoma) |
| **Suggested `factor.slug`** | `zanubrutinib_obinutuzumab_combination` |
| **Suggested `outcome.slug`** | `relapsed_refractory_follicular_lymphoma` |

**Summary.** Zanubrutinib, in combination with obinutuzumab, has been approved by the FDA for patients with follicular lymphoma that has returned or not responded to at least two prior treatments.

**Why it matters.** This approval offers a new treatment option for patients with a hard-to-treat form of lymphoma who have limited choices after earlier therapies.

**Seed direction.** Search PubMed for `zanubrutinib_obinutuzumab_combination relapsed_refractory_follicular_lymphoma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_25e315b6dcaf756e"`

---

### 64. New drug approved for advanced HER2-positive bile duct cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_4d83f191a83eada8` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-13 (44d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-zanidatamab-hrii-previously-treated-unresectable-or-metastatic-her2) |
| **Suggested `factor.slug`** | `zanidatamab` |
| **Suggested `outcome.slug`** | `her2_positive_biliary_tract_cancer` |

**Summary.** The FDA has approved zanidatamab for patients with HER2-positive biliary tract cancer that has spread or cannot be removed. Approval was based on response rates observed in clinical trials.

**Why it matters.** Patients with this rare cancer now have a new treatment option after prior therapies failed.

**Seed direction.** Search PubMed for `zanidatamab her2_positive_biliary_tract_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_4d83f191a83eada8"`

---

### 65. New drug combo approved for muscle-invasive bladder cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_eb9363c41d2457ff` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-14 (43d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-durvalumab-enfortumab-vedotin-ejfv-muscle-invasive-bladder-cancer) |
| **Suggested `factor.slug`** | `durvalumab_enfortumab_vedotin` |
| **Suggested `outcome.slug`** | `muscle_invasive_bladder_cancer` |

**Summary.** The FDA has approved a combination of durvalumab and enfortumab vedotin for muscle-invasive bladder cancer. This approval is based on clinical trial results showing improved outcomes.

**Why it matters.** This treatment offers a new option for patients with advanced bladder cancer, potentially improving survival and quality of life.

**Seed direction.** Search PubMed for `durvalumab_enfortumab_vedotin muscle_invasive_bladder_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_eb9363c41d2457ff"`

---

### 66. FDA approves new Roche breast cancer drug for some patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b585111cd3dac4dd` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-16 (41d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/11/16/fda-approves-new-roche-breast-cancer-drug/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `roche_breast_cancer_drug` |
| **Suggested `outcome.slug`** | `breast_cancer` |

**Summary.** The FDA has approved a new breast cancer drug from Roche. The company expects it could become its top-selling product ever.

**Why it matters.** This approval offers a new treatment option for certain breast cancer patients, potentially improving outcomes.

**Seed direction.** Search PubMed for `roche_breast_cancer_drug breast_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_b585111cd3dac4dd"`

---

### 67. Partial-breast radiation safe and effective for early breast cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c93df4e049b4f505` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-17 (40d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43044095/) |
| **Suggested `factor.slug`** | `accelerated_partial_breast_irradiation` |
| **Suggested `outcome.slug`** | `local_control_in_breast_cancer` |

**Summary.** After 5 years, partial-breast irradiation was as effective as whole-breast irradiation in preventing cancer recurrence. The study included women with low-risk early-stage breast cancer.

**Why it matters.** Women with early-stage breast cancer may have a shorter, less intensive radiation treatment option with no loss in effectiveness.

**Seed direction.** Search PubMed for `accelerated_partial_breast_irradiation local_control_in_breast_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_c93df4e049b4f505"`

---

### 68. New treatment timing improves outcomes in early-stage lung cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_858150ab3e1daaa3` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-20 (37d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43063374/) |
| **Suggested `factor.slug`** | `alectinib` |
| **Suggested `outcome.slug`** | `progression_free_survival` |

**Summary.** In patients with early-stage ALK-positive lung cancer, starting treatment before surgery led to better outcomes. The study showed a significant improvement in progression-free survival compared to post-surgery treatment.

**Why it matters.** If you or a loved one has early-stage ALK-positive lung cancer, ask your doctor about the timing of treatment to improve chances of long-term survival.

**Seed direction.** Search PubMed for `alectinib progression_free_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_858150ab3e1daaa3"`

---

### 69. FDA approves new hormone therapy for early-stage breast cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_7e91772bad71c579` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-24 (33d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-new-hormone-therapy-early-stage-breast-cancer-more-20-years) |
| **Suggested `factor.slug`** | `giredestrant` |
| **Suggested `outcome.slug`** | `early_stage_breast_cancer` |

**Summary.** The FDA approved giredestrant for use after surgery in adults with estrogen receptor–positive, HER2-negative breast cancer. This is the first new hormone therapy approved for this condition in over 20 years.

**Why it matters.** People with this common breast cancer type now have a new treatment option after surgery.

**Seed direction.** Search PubMed for `giredestrant early_stage_breast_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_7e91772bad71c579"`

---

### 70. New treatment approved for advanced stomach tumor patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_52889c83cb962b05` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-24 (33d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/cogent-prepares-for-first-commercial-launch-with-gi-tumor-treatment/) |
| **Suggested `factor.slug`** | `bezuclastinib_sutent_combination` |
| **Suggested `outcome.slug`** | `gastrointestinal_stromal_tumor` |

**Summary.** The FDA has approved a new combination therapy for patients with gastrointestinal stromal tumors that have progressed after initial treatment. The treatment combines a kinase inhibitor with another drug to improve outcomes.

**Why it matters.** This approval offers a new option for patients with advanced gastrointestinal stromal tumors who have limited treatment choices.

**Seed direction.** Search PubMed for `bezuclastinib_sutent_combination gastrointestinal_stromal_tumor` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_52889c83cb962b05"`

---

### 71. Roche's breast cancer pill gets new FDA approval

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_559d1062a7fcf747` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-24 (33d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/11/24/biotech-news-roche-potential-breast-cancer-blockbluster-drug-wins-second-fda-nod/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `roche_breast_cancer_drug` |
| **Suggested `outcome.slug`** | `early_stage_breast_cancer` |

**Summary.** The drug has received FDA approval for early-stage breast cancer patients after surgery. This is the second recent FDA nod for the treatment.

**Why it matters.** Patients with early-stage breast cancer may now have a new treatment option to reduce recurrence risk after surgery.

**Seed direction.** Search PubMed for `roche_breast_cancer_drug early_stage_breast_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_559d1062a7fcf747"`

---

### 72. New drug combo approved for advanced stomach tumor patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_181ae7a65959e25b` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-25 (32d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-bezuclastinib-combination-sunitinib-advanced-gastrointestinal-stromal-tumors) |
| **Suggested `factor.slug`** | `bezuclastinib_sunitinib_combo` |
| **Suggested `outcome.slug`** | `advanced_gastrointestinal_stromal_tumors` |

**Summary.** The FDA has approved a combination of bezuclastinib and sunitinib for adults with advanced gastrointestinal stromal tumors who have previously been treated with imatinib.

**Why it matters.** This approval offers a new treatment option for patients with advanced stomach tumors who have limited choices after imatinib.

**Seed direction.** Search PubMed for `bezuclastinib_sunitinib_combo advanced_gastrointestinal_stromal_tumors` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_181ae7a65959e25b"`

---

### 73. FDA approves new treatment for rare stomach cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_0c2c9ae8f64470f3` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-25 (32d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/11/25/biotech-news-fda-approves-cogents-drug-for-rare-stomach-cancer/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `new_stomach_cancer_drug` |
| **Suggested `outcome.slug`** | `rare_stomach_cancer` |

**Summary.** The FDA has approved a new drug combination for a rare form of stomach cancer. It is used with Pfizer's Sutent and is the first treatment approved for this specific subtype.

**Why it matters.** People with this rare stomach cancer now have a new treatment option approved by the FDA.

**Seed direction.** Search PubMed for `new_stomach_cancer_drug rare_stomach_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_0c2c9ae8f64470f3"`

---

### 74. Low-dose tamoxifen still effective for premenopausal breast cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e8980f5db00616ce` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-01 (26d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43118377/) |
| **Suggested `factor.slug`** | `tamoxifen` |
| **Suggested `outcome.slug`** | `breast_cancer_recurrence` |

**Summary.** A large study found that low-dose tamoxifen remains effective in reducing breast cancer recurrence in premenopausal women. The benefit was consistent across different subgroups and over long-term follow-up.

**Why it matters.** Women with premenopausal breast cancer should continue taking low-dose tamoxifen as prescribed to reduce recurrence risk.

**Seed direction.** Search PubMed for `tamoxifen breast_cancer_recurrence` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_e8980f5db00616ce"`

---

### 75. New scan predicts response to breast cancer hormone therapy

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_71eca511ca00030f` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-03 (24d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43131467/) |
| **Suggested `factor.slug`** | `fes_pet_scan` |
| **Suggested `outcome.slug`** | `endocrine_therapy_response` |

**Summary.** A PET scan using a special tracer was used in 98 patients with advanced breast cancer to predict how well hormone therapy would work. The scan accurately predicted treatment response before therapy began.

**Why it matters.** This scan could help avoid ineffective treatments and guide better care for women with hormone-sensitive breast cancer.

**Seed direction.** Search PubMed for `fes_pet_scan endocrine_therapy_response` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_71eca511ca00030f"`

---

### 76. New drug approved for rare brain cancer in adults

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_1a481b0901684e7c` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-03 (24d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/onos-deciphera-wins-fdas-first-approval-for-rare-cns-cancer/) |
| **Suggested `factor.slug`** | `tirabrutinib` |
| **Suggested `outcome.slug`** | `rare_cns_cancer` |

**Summary.** The FDA has approved a new treatment for adults with a rare type of brain cancer. This is the first FDA-approved therapy specifically for this condition.

**Why it matters.** Patients with this rare brain cancer now have a targeted treatment option approved by the FDA.

**Seed direction.** Search PubMed for `tirabrutinib rare_cns_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_1a481b0901684e7c"`

---

### 77. New drug approved for rare brain cancer in adults

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a5df1120c738ec78` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-04 (23d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approval-delivers-new-treatment-option-adults-rare-brain-cancer) |
| **Suggested `factor.slug`** | `tirabrutinib` |
| **Suggested `outcome.slug`** | `primary_central_nervous_system_lymphoma` |

**Summary.** The FDA has approved a new treatment for adults with primary central nervous system lymphoma, a rare type of brain cancer. It is the first drug specifically approved for this condition.

**Why it matters.** This approval offers a new treatment option for patients with a rare and serious brain cancer.

**Seed direction.** Search PubMed for `tirabrutinib primary_central_nervous_system_lymphoma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_a5df1120c738ec78"`

---

### 78. FDA approves first drug for rare brain lymphoma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f2d73cd51587fcb9` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-04 (23d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/12/04/biotech-news-fda-approves-first-drug-for-cns-lymphoma/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `first_cns_lymphoma_drug` |
| **Suggested `outcome.slug`** | `cns_lymphoma` |

**Summary.** The FDA has approved the first drug specifically for primary central nervous system lymphoma, a rare and aggressive cancer. This marks the first treatment approved for this condition.

**Why it matters.** People with this rare brain cancer now have their first approved treatment option.

**Seed direction.** Search PubMed for `first_cns_lymphoma_drug cns_lymphoma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_f2d73cd51587fcb9"`

---

### 79. New international standard for rhabdomyosarcoma risk levels

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_84b838e37fdb6054` |
| **Stage** | Guideline |
| **Published** | 2026-12-08 (19d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43153594/) |
| **Suggested `factor.slug`** | `risk_stratification` |
| **Suggested `outcome.slug`** | `event_free_survival` |

**Summary.** A pooled analysis of 4,621 patients found a harmonized risk stratification system for localized rhabdomyosarcoma. This system improves prognostic accuracy across North American and European trials.

**Why it matters.** This new standard helps doctors better predict outcomes and tailor treatment for children with this rare cancer.

**Seed direction.** Search PubMed for `risk_stratification event_free_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_84b838e37fdb6054"`

---

### 80. Personalized mRNA vaccine cuts melanoma recurrence

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_4db1765514e16145` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-08 (19d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2856885) |
| **Suggested `factor.slug`** | `personalized_mrna_vaccine` |
| **Suggested `outcome.slug`** | `melanoma_recurrence` |

**Summary.** A phase 3 trial found that a personalized mRNA cancer vaccine significantly reduced the risk of melanoma returning or causing death in high-risk patients. The exact risk reduction was not specified in the summary.

**Why it matters.** People with high-risk melanoma may benefit from a new vaccine that lowers recurrence risk.

**Seed direction.** Search PubMed for `personalized_mrna_vaccine melanoma_recurrence` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_4db1765514e16145"`

---

### 81. Surgery may be safely skipped in some early breast cancer patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_63df37210b449e55` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-10 (17d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43164535/) |
| **Suggested `factor.slug`** | `surgery_omission` |
| **Suggested `outcome.slug`** | `cancer_recurrence` |

**Summary.** In women with early HER2-positive breast cancer who had no detectable cancer after treatment, skipping surgery did not increase cancer recurrence. The study found no significant difference in outcomes compared to those who had surgery.

**Why it matters.** If your cancer responds completely to treatment, you may be able to avoid surgery—talk to your doctor about this option.

**Seed direction.** Search PubMed for `surgery_omission cancer_recurrence` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_63df37210b449e55"`

---

### 82. New treatment approved for advanced multiple myeloma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_0a9671d2d6cce385` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-11 (16d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-two-additional-multiple-myeloma-indications-talquetamab-tgvs) |
| **Suggested `factor.slug`** | `talquetamab_combo` |
| **Suggested `outcome.slug`** | `multiple_myeloma` |

**Summary.** The FDA approved a new combination therapy for adults with relapsed or refractory multiple myeloma who have had at least one prior treatment. The treatment includes talquetamab with daratumumab and hyaluronidase, with or without pomalidomide.

**Why it matters.** This approval offers a new option for patients with advanced multiple myeloma who have not responded to earlier treatments.

**Seed direction.** Search PubMed for `talquetamab_combo multiple_myeloma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_0a9671d2d6cce385"`

---

### 83. FDA approves new drug for relapsed multiple myeloma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a977f9f5f2104966` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-11 (16d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-teclistamab-relapsed-or-refractory-multiple-myeloma) |
| **Suggested `factor.slug`** | `teclistamab` |
| **Suggested `outcome.slug`** | `multiple_myeloma` |

**Summary.** The FDA has approved teclistamab as a treatment for adults with relapsed or refractory multiple myeloma. It is approved as a monotherapy.

**Why it matters.** This approval offers a new treatment option for patients with advanced multiple myeloma who have limited choices.

**Seed direction.** Search PubMed for `teclistamab multiple_myeloma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_a977f9f5f2104966"`

---

### 84. New blood test predicts AML relapse in remission

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_609be1ee358c98da` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-12 (15d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43179919/) |
| **Suggested `factor.slug`** | `molecular_mrd_blood_test` |
| **Suggested `outcome.slug`** | `aml_relapse` |

**Summary.** A nationwide study found that a molecular blood test can detect residual leukemia in adults with acute myeloid leukemia who appear to be in remission. The test identified patients at high risk of relapse, enabling earlier intervention.

**Why it matters.** If you or a loved one has AML, this test could help catch relapse early, improving chances of successful treatment.

**Seed direction.** Search PubMed for `molecular_mrd_blood_test aml_relapse` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_609be1ee358c98da"`

---

### 85. New cancer drug gets full FDA approval after proven benefit

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_0ae45c06add42c32` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-13 (14d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/verified-clinical-benefit-cancer-accelerated-approvals) |
| **Suggested `factor.slug`** | `cancer_drug` |
| **Suggested `outcome.slug`** | `blood_cancer` |

**Summary.** A cancer drug previously granted accelerated approval has now received full FDA approval after postmarketing trials confirmed its clinical benefit. The approval is specific to certain blood cancers.

**Why it matters.** Patients and doctors can now rely on this treatment as a proven option for certain blood cancers.

**Seed direction.** Search PubMed for `cancer_drug blood_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_0ae45c06add42c32"`

---

### 86. New radiation therapy as effective as ablation for small liver cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_3421a1dd4bc95f36` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-17 (10d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43204798/) |
| **Suggested `factor.slug`** | `stereotactic_body_radiotherapy` |
| **Suggested `outcome.slug`** | `hepatocellular_carcinoma` |

**Summary.** In a large trial, stereotactic body radiotherapy was found to be as effective as radiofrequency ablation for small liver tumors. Both treatments showed similar outcomes in patients with early-stage hepatocellular carcinoma.

**Why it matters.** If you or a loved one has small liver cancer, this offers a non-surgical option that may be easier to access.

**Seed direction.** Search PubMed for `stereotactic_body_radiotherapy hepatocellular_carcinoma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_3421a1dd4bc95f36"`

---

### 87. New treatment improves survival for advanced nose cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_2f16a94c5b510fb3` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-21 (6d ago) |
| **Strength** | 95% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43222650/) |
| **Suggested `factor.slug`** | `immunotherapy_plus_chemotherapy` |
| **Suggested `outcome.slug`** | `overall_survival` |

**Summary.** After six years, more than half of patients with advanced nasopharyngeal cancer treated with immunotherapy and chemotherapy were still alive. Quality of life was also better compared to standard treatment.

**Why it matters.** People with advanced nose cancer now have a better chance of long-term survival and improved quality of life with this treatment.

**Seed direction.** Search PubMed for `immunotherapy_plus_chemotherapy overall_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_2f16a94c5b510fb3"`

---

### 88. First mRNA cancer vaccine may get FDA approval next summer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_5b609bb7945bf85d` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-22 (5d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/merck-moderna-could-get-first-mrna-cancer-vaccine-approval-next-summer/) |
| **Suggested `factor.slug`** | `mRNA_cancer_vaccine` |
| **Suggested `outcome.slug`** | `melanoma` |

**Summary.** The FDA has given priority review to an mRNA cancer vaccine for melanoma. An approval decision is expected by June 28, 2027.

**Why it matters.** This could be the first mRNA vaccine approved to treat cancer, offering new hope for melanoma patients.

**Seed direction.** Search PubMed for `mRNA_cancer_vaccine melanoma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_5b609bb7945bf85d"`

---

### 89. New CAR-T therapy approved for advanced multiple myeloma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_96175989a4aff57f` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-24 (3d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-anitocabtagene-autoleucel-relapsed-or-refractory-multiple-myeloma) |
| **Suggested `factor.slug`** | `anitocabtagene_autoleucel` |
| **Suggested `outcome.slug`** | `multiple_myeloma` |

**Summary.** The FDA has approved anitocabtagene autoleucel for patients with relapsed or refractory multiple myeloma. This approval is based on clinical trial results showing significant response rates in patients who had limited treatment options.

**Why it matters.** People with advanced multiple myeloma now have a new treatment option that may extend survival and improve quality of life.

**Seed direction.** Search PubMed for `anitocabtagene_autoleucel multiple_myeloma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_96175989a4aff57f"`

---

### 90. New treatment approved for advanced breast cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_df5771162bf505a7` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-08 (80d ago) |
| **Strength** | 90% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-grants-accelerated-approval-new-breast-cancer-treatment) |
| **Suggested `factor.slug`** | `new_breast_cancer_treatment` |
| **Suggested `outcome.slug`** | `advanced_breast_cancer` |

**Summary.** The FDA has granted accelerated approval to a new treatment for adult patients with advanced breast cancer. This expands available options for patients who need new therapies.

**Why it matters.** Patients with advanced breast cancer now have access to a newly approved treatment option.

**Seed direction.** Search PubMed for `new_breast_cancer_treatment advanced_breast_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_df5771162bf505a7"`

---

### 91. GSK's new cancer drug gets potential approval

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_4eacac3f70c777ec` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-26 (62d ago) |
| **Strength** | 90% |
| **Source** | [STAT News](https://www.statnews.com/2026/10/26/gsk-cancer-esmo-adcs-jemperli/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `gsk_cancer_drug` |
| **Suggested `outcome.slug`** | `cancer_approval` |

**Summary.** GSK may soon receive approval for its sixth cancer drug. The company, once out of oncology, is now seeing its return pay off.

**Why it matters.** This could expand treatment options for cancer patients, especially those with hard-to-treat forms.

**Seed direction.** Search PubMed for `gsk_cancer_drug cancer_approval` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_4eacac3f70c777ec"`

---

### 92. New guidelines expand BRCA genetic testing to more families

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b332cc58f359e454` |
| **Stage** | Guideline |
| **Published** | 2026-10-27 (61d ago) |
| **Strength** | 90% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42945506/) |
| **Suggested `factor.slug`** | `cascade_genetic_testing` |
| **Suggested `outcome.slug`** | `brca1_brca2_pathogenic_variants` |

**Summary.** A new guideline recommends cascade genetic testing for BRCA1/2 variants beyond academic settings. It aims to identify at-risk relatives in real-world clinical practice.

**Why it matters.** If you have a family history of breast or ovarian cancer, ask your doctor about genetic testing for you and your relatives.

**Seed direction.** Search PubMed for `cascade_genetic_testing brca1_brca2_pathogenic_variants` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_b332cc58f359e454"`

---

### 93. SABR radiotherapy works as well as surgery for early lung cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c2061ee3520c82b4` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-02 (55d ago) |
| **Strength** | 90% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42970669/) |
| **Suggested `factor.slug`** | `sabrtreatment` |
| **Suggested `outcome.slug`** | `lungcancer` |

**Summary.** This study found that stereotactic ablative radiotherapy (SABR) was as effective as surgery for early-stage lung cancer in patients eligible for either treatment. The results were based on an emulated target trial comparing real-world outcomes.

**Why it matters.** If you or a loved one has early-stage lung cancer, SABR may be a safe and effective alternative to surgery.

**Seed direction.** Search PubMed for `sabrtreatment lungcancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_c2061ee3520c82b4"`

---

### 94. New chemoimmunotherapy shows promise in high-risk childhood cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_25726cf89cd9b65a` |
| **Stage** | Phase 2 |
| **Published** | 2026-11-03 (54d ago) |
| **Strength** | 90% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42976306/) |
| **Suggested `factor.slug`** | `chemoimmunotherapy` |
| **Suggested `outcome.slug`** | `event_free_survival` |

**Summary.** A combination of chemotherapy and anti-GD2 antibody therapy was safely given during early treatment for high-risk neuroblastoma. It led to improved event-free survival in children with this aggressive cancer.

**Why it matters.** This treatment approach may offer better outcomes for children with high-risk neuroblastoma, a rare and serious childhood cancer.

**Seed direction.** Search PubMed for `chemoimmunotherapy event_free_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_25726cf89cd9b65a"`

---

### 95. Blood test identifies high-risk Ewing sarcoma patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_00910fa16c5ae75f` |
| **Stage** | Phase 2 |
| **Published** | 2026-11-04 (53d ago) |
| **Strength** | 90% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42981545/) |
| **Suggested `factor.slug`** | `ctdna_profiling` |
| **Suggested `outcome.slug`** | `ewing_sarcoma_outcome` |

**Summary.** Circulating tumor DNA profiling in Ewing sarcoma patients revealed that alterations in TP53, STAG2, and CDKN2A are linked to higher risk. These genetic changes were detectable in blood samples and associated with worse outcomes.

**Why it matters.** This blood test may help identify high-risk patients earlier, guiding more personalized treatment decisions.

**Seed direction.** Search PubMed for `ctdna_profiling ewing_sarcoma_outcome` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_00910fa16c5ae75f"`

---

### 96. New dosing schedule reduces side effects of leukemia drug

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_515fc43c35aa763c` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-13 (44d ago) |
| **Strength** | 90% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43024850/) |
| **Suggested `factor.slug`** | `dasatinib_intermittent_dosing` |
| **Suggested `outcome.slug`** | `major_molecular_remission` |

**Summary.** A study found that taking a leukemia drug five days on, two days off improved tolerability without reducing effectiveness. At 24 months, major molecular remission rates were similar between the two dosing schedules.

**Why it matters.** Patients on this intermittent schedule may experience fewer side effects while still achieving the same treatment goals.

**Seed direction.** Search PubMed for `dasatinib_intermittent_dosing major_molecular_remission` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_515fc43c35aa763c"`

---

### 97. New tool predicts response to blood cancer therapy

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_50cbacb8d9ba8ad0` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-13 (44d ago) |
| **Strength** | 90% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43024836/) |
| **Suggested `factor.slug`** | `bispecific_t_cell_engager` |
| **Suggested `outcome.slug`** | `progression_free_survival` |

**Summary.** A new model accurately predicts how long patients with relapsed multiple myeloma will respond to a type of immunotherapy. It uses clinical and biological factors to estimate progression-free survival.

**Why it matters.** Patients and doctors can use this tool to better plan treatment and set realistic expectations.

**Seed direction.** Search PubMed for `bispecific_t_cell_engager progression_free_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_50cbacb8d9ba8ad0"`

---

### 98. Multidisciplinary program reduces fatigue in lymphoma survivors

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_fa57ebca46347cc3` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-20 (37d ago) |
| **Strength** | 90% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43063370/) |
| **Suggested `factor.slug`** | `multidisciplinary_intervention` |
| **Suggested `outcome.slug`** | `fatigue` |

**Summary.** A 12-week multidisciplinary program improved fatigue in lymphoma survivors with persistent fatigue. The intervention included education, exercise, and cognitive-behavioral therapy.

**Why it matters.** Survivors with long-term fatigue may benefit from a structured program combining exercise and therapy.

**Seed direction.** Search PubMed for `multidisciplinary_intervention fatigue` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_fa57ebca46347cc3"`

---

### 99. New antibody-drug conjugate shows promise in advanced gastric cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_ccc85ccb75215de9` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-20 (37d ago) |
| **Strength** | 90% |
| **Source** | [Endpoints News](https://endpoints.news/merck-gets-another-phase-3-win-for-sac-tmt-this-time-in-gastric-cancer/) |
| **Suggested `factor.slug`** | `antibody_drug_conjugate` |
| **Suggested `outcome.slug`** | `gastric_cancer` |

**Summary.** A new antibody-drug conjugate demonstrated positive results in a Phase 3 trial for advanced gastric cancer. The study met its primary endpoint, showing improved outcomes compared to standard treatment.

**Why it matters.** This treatment may offer a new option for patients with advanced gastric cancer, potentially improving survival and quality of life.

**Seed direction.** Search PubMed for `antibody_drug_conjugate gastric_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_ccc85ccb75215de9"`

---

### 100. Adding local treatment to lung cancer therapy improves survival

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_7b2ead08492f6dfa` |
| **Stage** | Phase 2 |
| **Published** | 2026-11-23 (34d ago) |
| **Strength** | 90% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43071915/) |
| **Suggested `factor.slug`** | `local_consolidative_therapy` |
| **Suggested `outcome.slug`** | `overall_survival` |

**Summary.** In patients with limited metastatic lung cancer, adding radiation or surgery to ongoing systemic therapy improved outcomes. The trial included those with up to three remaining metastatic sites after initial treatment.

**Why it matters.** If you or a loved one has limited-stage metastatic lung cancer, ask your doctor about local treatments to improve survival.

**Seed direction.** Search PubMed for `local_consolidative_therapy overall_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_7b2ead08492f6dfa"`

---

### 101. New breast cancer pill approved for early-stage disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_dbb56aa52ab1f50b` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-23 (34d ago) |
| **Strength** | 90% |
| **Source** | [Endpoints News](https://endpoints.news/roche-wins-second-fda-approval-for-breast-cancer-pill-opening-up-bigger-market/) |
| **Suggested `factor.slug`** | `giredestrant` |
| **Suggested `outcome.slug`** | `breast_cancer` |

**Summary.** The FDA has approved giredestrant for early-stage breast cancer, expanding its use beyond advanced cases. This approval opens access to a larger patient population.

**Why it matters.** People with early-stage breast cancer now have a new treatment option that may improve outcomes.

**Seed direction.** Search PubMed for `giredestrant breast_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_dbb56aa52ab1f50b"`

---

### 102. New lung cancer drug outperforms Keytruda in global trial

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f38056aa611d7287` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-30 (27d ago) |
| **Strength** | 90% |
| **Source** | [Endpoints News](https://endpoints.news/in-a-first-summit-says-ivonescimab-beat-keytruda-in-global-lung-cancer-trial/) |
| **Suggested `factor.slug`** | `ivonescimab` |
| **Suggested `outcome.slug`** | `lung_cancer_survival` |

**Summary.** In a head-to-head trial, the experimental drug ivonescimab showed better results than Keytruda in treating advanced lung cancer. The study was the first of its kind to directly compare the two drugs globally.

**Why it matters.** This trial offers new hope for lung cancer patients, suggesting a potentially better treatment option than the current standard.

**Seed direction.** Search PubMed for `ivonescimab lung_cancer_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_f38056aa611d7287"`

---

### 103. New drug shows promise for breast cancer that spreads to the brain

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_45e8ed79feedc160` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-09 (18d ago) |
| **Strength** | 90% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43158273/) |
| **Suggested `factor.slug`** | `trastuzumab_deruxtecan` |
| **Suggested `outcome.slug`** | `brain_metastases` |

**Summary.** In a phase II trial, a drug showed meaningful activity in treating brain metastases from HER2-low breast cancer. The study included patients with active brain tumors and demonstrated clinical benefit.

**Why it matters.** People with HER2-low breast cancer and brain metastases now have a new treatment option to discuss with their doctor.

**Seed direction.** Search PubMed for `trastuzumab_deruxtecan brain_metastases` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_45e8ed79feedc160"`

---

### 104. New combination therapy shows promise in first-line mantle cell lymphoma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b1766f355ff602ca` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-12 (15d ago) |
| **Strength** | 90% |
| **Source** | [Endpoints News](https://endpoints.news/ash26-beone-outlines-phase-3-win-for-brukinsa-in-mantle-cell-lymphoma/) |
| **Suggested `factor.slug`** | `brukinsa_combination` |
| **Suggested `outcome.slug`** | `mantle_cell_lymphoma` |

**Summary.** A Phase 3 trial showed improved outcomes with a new combination therapy in patients with mantle cell lymphoma who are not eligible for stem cell transplant. Results support potential approval for this treatment approach.

**Why it matters.** Patients with this type of lymphoma now have a promising new treatment option that may improve survival without requiring aggressive transplant therapy.

**Seed direction.** Search PubMed for `brukinsa_combination mantle_cell_lymphoma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_b1766f355ff602ca"`

---

### 105. Stopping bone drugs after 2 years safe for some cancer patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e7f7d57ac40616b0` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-15 (12d ago) |
| **Strength** | 90% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43191931/) |
| **Suggested `factor.slug`** | `bone_modifying_agent` |
| **Suggested `outcome.slug`** | `symptomatic_skeletal_events` |

**Summary.** A trial found that stopping bone-modifying drugs after two years did not increase bone fractures in breast or prostate cancer patients with bone metastases. The results support reducing treatment intensity without worsening outcomes.

**Why it matters.** Patients with advanced cancer may be able to safely reduce or stop long-term bone drugs, lowering side effects and treatment burden.

**Seed direction.** Search PubMed for `bone_modifying_agent symptomatic_skeletal_events` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_e7f7d57ac40616b0"`

---

### 106. New cell therapy approved for multiple myeloma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_db608d18aa042a3d` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-22 (5d ago) |
| **Strength** | 90% |
| **Source** | [Endpoints News](https://endpoints.news/gileads-car-t-approval-sets-up-battle-with-carvykti-in-multiple-myeloma/) |
| **Suggested `factor.slug`** | `cell_therapy` |
| **Suggested `outcome.slug`** | `multiple_myeloma` |

**Summary.** The FDA has approved a new cell therapy for multiple myeloma. It is expected to compete with an existing market-leading treatment.

**Why it matters.** This approval offers a new treatment option for patients with multiple myeloma, potentially expanding access to advanced therapies.

**Seed direction.** Search PubMed for `cell_therapy multiple_myeloma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_db608d18aa042a3d"`

---

### 107. New blood test detects key melanoma mutation with high accuracy

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_8b59994355c8587d` |
| **Stage** | Phase 2 |
| **Published** | 2026-10-14 (74d ago) |
| **Strength** | 85% |
| **Source** | [ClinicalTrials.gov](https://clinicaltrials.gov/study/NCT07870265?aggFilters=studyType%3Aint) |
| **Suggested `factor.slug`** | `crispr_cas12a_blood_test` |
| **Suggested `outcome.slug`** | `braf_v600e_mutation` |

**Summary.** A new CRISPR-based blood test accurately detected the BRAF V600E mutation in patients with metastatic melanoma. The test was compared to standard genetic tests using blood samples collected over time.

**Why it matters.** This non-invasive test could help monitor melanoma treatment and detect resistance earlier, improving care for patients.

**Seed direction.** Search PubMed for `crispr_cas12a_blood_test braf_v600e_mutation` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_8b59994355c8587d"`

---

### 108. New drug extends survival in bile duct cancer patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b785128912d46da3` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-25 (63d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/esmo26-akeso-details-ivonescimabs-biliary-cancer-success-drawing-keytruda-comparisons/) |
| **Suggested `factor.slug`** | `ivonescimab` |
| **Suggested `outcome.slug`** | `overall_survival` |

**Summary.** In a late-stage Chinese study, the drug improved survival in patients with biliary tract cancer. Results showed a significant benefit compared to standard treatment.

**Why it matters.** This treatment offers new hope for patients with a hard-to-treat form of bile duct cancer.

**Seed direction.** Search PubMed for `ivonescimab overall_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_b785128912d46da3"`

---

### 109. New combo therapy delays resistance in lung cancer patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_cf8ebbccfa0911b7` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-25 (63d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/esmo26-astrazenecas-tagrisso-orpathys-combo-may-extend-tagrissos-life-in-lung-cancer/) |
| **Suggested `factor.slug`** | `tagrisso_orpathys_combo` |
| **Suggested `outcome.slug`** | `treatment_resistance_delay` |

**Summary.** A combination of two drugs helped patients with mutant non-small cell lung cancer continue treatment longer after resistance developed. The results suggest a potential extension of effective treatment duration.

**Why it matters.** Patients with certain lung cancers may now have a longer window of effective treatment options.

**Seed direction.** Search PubMed for `tagrisso_orpathys_combo treatment_resistance_delay` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_cf8ebbccfa0911b7"`

---

### 110. New drug combo extends survival in advanced eye cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f04805981e1ea4ce` |
| **Stage** | Phase 2 |
| **Published** | 2026-10-28 (60d ago) |
| **Strength** | 85% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42950186/) |
| **Suggested `factor.slug`** | `pkc_met_inhibitor_combo` |
| **Suggested `outcome.slug`** | `overall_survival_mum` |

**Summary.** In a phase 2 trial, a combination of two drugs improved survival in patients with metastatic uveal melanoma. The treatment showed promising results with a median overall survival not yet reached after follow-up.

**Why it matters.** People with advanced eye cancer now have a new treatment option that may extend life, offering hope where options were limited.

**Seed direction.** Search PubMed for `pkc_met_inhibitor_combo overall_survival_mum` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_f04805981e1ea4ce"`

---

### 111. Methylphenidate reduces fatigue in blood cancer patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e4c39e0370354466` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-30 (58d ago) |
| **Strength** | 85% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42962158/) |
| **Suggested `factor.slug`** | `methylphenidate` |
| **Suggested `outcome.slug`** | `cancer_related_fatigue` |

**Summary.** In a trial of 152 adults with blood cancer and severe fatigue, methylphenidate reduced fatigue symptoms compared to placebo over six weeks.

**Why it matters.** If you have blood cancer and feel constantly tired, this treatment may help improve your daily energy levels.

**Seed direction.** Search PubMed for `methylphenidate cancer_related_fatigue` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_e4c39e0370354466"`

---

### 112. New combo therapy improves survival in advanced pancreatic cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_80d45c5a1e8dcfb0` |
| **Stage** | Phase 2 |
| **Published** | 2026-11-02 (55d ago) |
| **Strength** | 85% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42970668/) |
| **Suggested `factor.slug`** | `pd1_inhibitor_plus_chemotherapy` |
| **Suggested `outcome.slug`** | `progression_free_survival` |

**Summary.** In a phase II trial, adding a PD-1 inhibitor to modified FOLFIRINOX improved outcomes for patients with borderline resectable or locally advanced pancreatic cancer. Results showed a significant benefit in progression-free survival compared to chemotherapy alone.

**Why it matters.** People with advanced pancreatic cancer may now have a more effective treatment option to extend survival and delay disease progression.

**Seed direction.** Search PubMed for `pd1_inhibitor_plus_chemotherapy progression_free_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_80d45c5a1e8dcfb0"`

---

### 113. New imaging method improves colon cancer prognosis prediction

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_3fc9cd1edeec971b` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-06 (51d ago) |
| **Strength** | 85% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/42993920/) |
| **Suggested `factor.slug`** | `image_based_cms_subtyping` |
| **Suggested `outcome.slug`** | `overall_survival` |

**Summary.** A new image-based method using routine pathology scans accurately classified colon cancer subtypes. It predicted survival better than current methods in stage II/III patients.

**Why it matters.** This could help doctors better predict outcomes and tailor treatment for colon cancer patients.

**Seed direction.** Search PubMed for `image_based_cms_subtyping overall_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_3fc9cd1edeec971b"`

---

### 114. New combination therapy shows promise in advanced eye cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_00cf5a85686d1275` |
| **Stage** | Phase 2 |
| **Published** | 2026-11-06 (51d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/sitc26-immunocore-reports-early-data-for-brenetafusp-plus-kimmtrak-in-uveal-melanoma/) |
| **Suggested `factor.slug`** | `t_cell_engager_combination` |
| **Suggested `outcome.slug`** | `overall_survival_in_uveal_melanoma` |

**Summary.** In early testing, about 70% of certain uveal melanoma patients were alive after two years. The treatment uses two T cell-engaging drugs combined for the first time in a solid tumor.

**Why it matters.** People with advanced eye cancer may now have a new treatment option showing longer survival in early trials.

**Seed direction.** Search PubMed for `t_cell_engager_combination overall_survival_in_uveal_melanoma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_00cf5a85686d1275"`

---

### 115. California's fertility coverage law boosts access for young cancer patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_9984c362909c8ac5` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-20 (37d ago) |
| **Strength** | 85% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43063371/) |
| **Suggested `factor.slug`** | `insurance_coverage` |
| **Suggested `outcome.slug`** | `fertility_preservation` |

**Summary.** The law increased access to fertility preservation for young cancer patients in California. Disparities in eligibility remained linked to social determinants of health.

**Why it matters.** Young cancer patients in California are more likely to preserve fertility thanks to insurance coverage — but equity gaps still exist.

**Seed direction.** Search PubMed for `insurance_coverage fertility_preservation` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_9984c362909c8ac5"`

---

### 116. Alectinib before surgery shrinks lung tumors in ALK-positive patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_6ad162964e77477d` |
| **Stage** | Phase 2 |
| **Published** | 2026-11-20 (37d ago) |
| **Strength** | 85% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43063368/) |
| **Suggested `factor.slug`** | `alectinib` |
| **Suggested `outcome.slug`** | `resectable_lung_cancer` |

**Summary.** In a phase II trial, alectinib given before surgery reduced tumor size in patients with stage III ALK-positive lung cancer. The treatment was well-tolerated with no major safety concerns.

**Why it matters.** Patients with this type of lung cancer may now have a better chance of surgery after taking this targeted drug first.

**Seed direction.** Search PubMed for `alectinib resectable_lung_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_6ad162964e77477d"`

---

### 117. New injection therapy shrinks skin tumors in advanced cases

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f3c9fd4a9e072c4f` |
| **Stage** | Phase 2 |
| **Published** | 2026-11-30 (27d ago) |
| **Strength** | 85% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43112535/) |
| **Suggested `factor.slug`** | `intratumoral_immunocytokine` |
| **Suggested `outcome.slug`** | `basal_cell_carcinoma_response` |

**Summary.** In a phase II trial, intratumoral therapy reduced tumor size in patients with advanced basal cell carcinoma who couldn't have surgery. The treatment was well-tolerated with no severe side effects reported.

**Why it matters.** People with advanced skin cancer who can't undergo surgery now have a promising new treatment option to consider.

**Seed direction.** Search PubMed for `intratumoral_immunocytokine basal_cell_carcinoma_response` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_f3c9fd4a9e072c4f"`

---

### 118. New lung cancer drug outperforms Keytruda in global trial

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_99a6ec5349fe9fcc` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-30 (27d ago) |
| **Strength** | 85% |
| **Source** | [STAT News](https://www.statnews.com/2026/11/30/summit-therapeutics-drug-lung-cancer-keytruda-results/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `ivonescimab` |
| **Suggested `outcome.slug`** | `lung_cancer_survival` |

**Summary.** In a head-to-head trial outside China, the experimental drug showed better results than Keytruda in treating lung cancer. The study was the first to directly compare the two drugs in this setting.

**Why it matters.** This trial offers new hope for lung cancer patients, showing a potential alternative to a widely used treatment.

**Seed direction.** Search PubMed for `ivonescimab lung_cancer_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_99a6ec5349fe9fcc"`

---

### 119. New treatment improves survival for children with relapsed neuroblastoma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_148ef49da4e48826` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-01 (26d ago) |
| **Strength** | 85% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43118390/) |
| **Suggested `factor.slug`** | `dinutuximab_beta_with_scil2` |
| **Suggested `outcome.slug`** | `neuroblastoma_survival` |

**Summary.** In a phase II trial, a long-term infusion of a monoclonal antibody with subcutaneous interleukin-2 improved outcomes in children with relapsed or refractory high-risk neuroblastoma. The study also identified immune markers linked to better survival.

**Why it matters.** This treatment offers new hope for children with aggressive neuroblastoma who have not responded to standard therapies.

**Seed direction.** Search PubMed for `dinutuximab_beta_with_scil2 neuroblastoma_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_148ef49da4e48826"`

---

### 120. New tool predicts melanoma recurrence after immunotherapy

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_61babb3973d762cd` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-07 (20d ago) |
| **Strength** | 85% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43148110/) |
| **Suggested `factor.slug`** | `neoadjuvant_immunotherapy` |
| **Suggested `outcome.slug`** | `recurrence_free_survival` |

**Summary.** A new model helps predict recurrence risk in melanoma patients after neoadjuvant immunotherapy. It improves on current methods by combining clinical and pathological factors.

**Why it matters.** Patients with stage III melanoma can now better understand their recurrence risk and plan follow-up care.

**Seed direction.** Search PubMed for `neoadjuvant_immunotherapy recurrence_free_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_61babb3973d762cd"`

---

### 121. New therapy shows strong results in advanced multiple myeloma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_bfb875621e8acfce` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-12 (15d ago) |
| **Strength** | 85% |
| **Source** | [STAT News](https://www.statnews.com/2026/12/12/sickle-cell-beam-lymphoma-beone-myeloma-gilead-cure/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `new_myeloma_therapy` |
| **Suggested `outcome.slug`** | `multiple_myeloma_progression` |

**Summary.** In a late-stage trial, a new treatment significantly improved outcomes for patients with advanced multiple myeloma. Results showed a high rate of response and extended progression-free survival.

**Why it matters.** People with advanced multiple myeloma should discuss this new option with their doctor as it may offer longer disease control.

**Seed direction.** Search PubMed for `new_myeloma_therapy multiple_myeloma_progression` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_bfb875621e8acfce"`

---

### 122. New drug shows promise in earlier-stage multiple myeloma

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c67904d13741935b` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-13 (14d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/ash26-pfizer-chases-jj-with-phase-3-elrexfio-wins-in-earlier-line-multiple-myeloma/) |
| **Suggested `factor.slug`** | `elrexfio` |
| **Suggested `outcome.slug`** | `multiple_myeloma_progression_free_survival` |

**Summary.** In a Phase 3 trial, the drug significantly improved progression-free survival in patients with earlier-line multiple myeloma. It showed comparable results to an existing treatment, though that treatment had a slight edge in efficacy.

**Why it matters.** This offers a new treatment option for patients with earlier-stage multiple myeloma, potentially improving outcomes without major side effects.

**Seed direction.** Search PubMed for `elrexfio multiple_myeloma_progression_free_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_c67904d13741935b"`

---

### 123. Fecal microbiota capsules reduce severe graft-vs-host disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_617ac8ab60686baf` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-13 (14d ago) |
| **Strength** | 85% |
| **Source** | [STAT News](https://www.statnews.com/2026/12/13/blood-cancer-fecal-microbiota-capsules-graft-v-host-ash-meeting/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `fecal_microbiota_capsules` |
| **Suggested `outcome.slug`** | `severe_graft_vs_host_disease` |

**Summary.** Patients receiving blood cell transplants who took fecal microbiota capsules for a week had fewer cases of severe graft vs. host disease. The study was presented at the ASH meeting.

**Why it matters.** If confirmed, this could help reduce a serious complication in blood cancer treatment.

**Seed direction.** Search PubMed for `fecal_microbiota_capsules severe_graft_vs_host_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_617ac8ab60686baf"`

---

### 124. New antibody-drug treatment shows promise in lung cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_5c0c4723ac687d1f` |
| **Stage** | Phase 1 |
| **Published** | 2026-12-17 (10d ago) |
| **Strength** | 85% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43204792/) |
| **Suggested `factor.slug`** | `telisotuzumab_adizutecan` |
| **Suggested `outcome.slug`** | `non_small_cell_lung_cancer` |

**Summary.** In a phase I trial, a new antibody-drug conjugate showed activity in patients with advanced non-small cell lung cancer. The treatment targeted c-Met and was tested in patients with EGFR-wildtype, nonsquamous disease.

**Why it matters.** This treatment offers a potential new option for certain lung cancer patients who haven't responded to standard therapies.

**Seed direction.** Search PubMed for `telisotuzumab_adizutecan non_small_cell_lung_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_5c0c4723ac687d1f"`

---

### 125. Engineered viruses train immune cells to fight cancer inside the body

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_1092d527459e6c7d` |
| **Stage** | Phase 1 |
| **Published** | 2026-12-17 (10d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/ash26-engineered-viruses-from-umoja-and-legend-fight-cancer-from-the-inside/) |
| **Suggested `factor.slug`** | `engineered_virus_car_t` |
| **Suggested `outcome.slug`** | `cancer_response` |

**Summary.** In a small study, four out of six patients responded to an experimental treatment using engineered viruses to reprogram immune cells. The approach is being tested as a new way to treat cancer from within the body.

**Why it matters.** This new method could offer a less invasive option for treating certain cancers by harnessing the body's own immune system.

**Seed direction.** Search PubMed for `engineered_virus_car_t cancer_response` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_1092d527459e6c7d"`

---

### 126. mRNA vaccine shows early promise against bladder cancer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c6cc124c5b4c14ce` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-17 (10d ago) |
| **Strength** | 85% |
| **Source** | [STAT News](https://www.statnews.com/pharmalot/2026/12/17/mrna-cancer-vaccine-bladder-results-betting-on-clinical-trials/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `mrna_cancer_vaccine` |
| **Suggested `outcome.slug`** | `bladder_cancer_progression` |

**Summary.** Preliminary results show the mRNA cancer vaccine reduced the risk of cancer progression or death in patients with advanced bladder cancer. The trial included a small group of patients with limited treatment options.

**Why it matters.** This early data offers hope for new treatment options in bladder cancer, especially for those who haven't responded to standard therapies.

**Seed direction.** Search PubMed for `mrna_cancer_vaccine bladder_cancer_progression` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_c6cc124c5b4c14ce"`

---

### 127. mRNA vaccine shows promise in preventing bladder cancer recurrence

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_99d6621e17bef493` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-17 (10d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/merck-moderna-push-mrna-vaccine-further-into-bladder-cancer/) |
| **Suggested `factor.slug`** | `mrna_cancer_vaccine` |
| **Suggested `outcome.slug`** | `disease_free_survival` |

**Summary.** In a mid-stage trial, the mRNA vaccine reduced the risk of cancer returning in patients with bladder cancer. The treatment met the interim efficacy threshold for disease-free survival.

**Why it matters.** People with bladder cancer may benefit from a new vaccine that helps prevent the disease from coming back.

**Seed direction.** Search PubMed for `mrna_cancer_vaccine disease_free_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_99d6621e17bef493"`

---

### 128. Continuing targeted therapy with chemo after cancer spread improves outcomes

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_bac1dde9d1260db2` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-21 (6d ago) |
| **Strength** | 85% |
| **Source** | [JCO](https://pubmed.ncbi.nlm.nih.gov/43222645/) |
| **Suggested `factor.slug`** | `osimertinib_platinum_pemetrexed` |
| **Suggested `outcome.slug`** | `progression_free_survival` |

**Summary.** In patients with EGFR-mutant lung cancer and controlled brain metastases, continuing treatment with targeted therapy and chemotherapy after cancer spread outside the brain improved outcomes. The study was a randomized phase II trial.

**Why it matters.** If you or a loved one has this type of lung cancer, ask your doctor about continuing treatment after cancer spreads outside the brain.

**Seed direction.** Search PubMed for `osimertinib_platinum_pemetrexed progression_free_survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_bac1dde9d1260db2"`

---

### 129. New guideline adds blood test option for colorectal cancer screening

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e5887844999f1e27` |
| **Stage** | Guideline |
| **Published** | 2026-09-08 (110d ago) |
| **Strength** | 80% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2853040) |
| **Suggested `factor.slug`** | `blood_test` |
| **Suggested `outcome.slug`** | `colorectal_cancer` |

**Summary.** The American Cancer Society now includes a blood test as a screening choice for colorectal cancer. This expands options beyond colonoscopy and stool tests.

**Why it matters.** Ask your doctor if a blood test is a good screening option for you—it's less invasive than colonoscopy and may increase screening rates.

**Seed direction.** Search PubMed for `blood_test colorectal_cancer` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_e5887844999f1e27"`

---


## Cardiovascular  ·  94 candidates
### 130. First heart valve designed to grow with children gets FDA approval

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e2b180179d60aa40` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-07 (81d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-heart-valve-designed-grow-children) |
| **Suggested `factor.slug`** | `size_adjustable_heart_valve` |
| **Suggested `outcome.slug`** | `congenital_pulmonary_valve_disease` |

**Summary.** The Autus Size-Adjustable Valve is approved for pediatric patients with congenital pulmonary valve disease. It is the first surgically implanted heart valve designed to grow with children.

**Why it matters.** Children with this condition may avoid repeated surgeries as the valve can adapt to their growth.

**Seed direction.** Search PubMed for `size_adjustable_heart_valve congenital_pulmonary_valve_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_e2b180179d60aa40"`

---

### 131. Faster heart attack testing in ER cuts wait time

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_d87a7da25b387c45` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-19 (69d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42895015/) |
| **Suggested `factor.slug`** | `point_of_care_hs_cTn` |
| **Suggested `outcome.slug`** | `ed_length_of_stay` |

**Summary.** Point-of-care high-sensitivity troponin testing reduced emergency department length of stay. Results were available faster without compromising safety.

**Why it matters.** If you have chest pain, faster testing could mean quicker diagnosis and treatment in the ER.

**Seed direction.** Search PubMed for `point_of_care_hs_cTn ed_length_of_stay` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_d87a7da25b387c45"`

---

### 132. New maps reveal how KCNQ1 gene changes affect heart rhythm

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_8dd51b66db1f37ac` |
| **Stage** | Preclinical |
| **Published** | 2026-10-20 (68d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42899351/) |
| **Suggested `factor.slug`** | `kcnq1_variant` |
| **Suggested `outcome.slug`** | `long_qt_syndrome` |

**Summary.** Researchers created detailed maps of KCNQ1 gene variants linked to long QT syndrome. These maps help predict which variants cause dangerous heart rhythms.

**Why it matters.** This improves genetic testing accuracy and helps doctors assess heart risk in patients with unexplained arrhythmias.

**Seed direction.** Search PubMed for `kcnq1_variant long_qt_syndrome` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_8dd51b66db1f37ac"`

---

### 133. Heart health starts in childhood for women

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f5e3c847c767b9e1` |
| **Stage** | Guideline |
| **Published** | 2026-10-26 (62d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42929150/) |
| **Suggested `factor.slug`** | `childhood_lifestyle` |
| **Suggested `outcome.slug`** | `cardiovascular_disease` |

**Summary.** A new guideline emphasizes that cardiovascular health in women begins in childhood. Early lifestyle habits significantly influence lifelong heart disease risk.

**Why it matters.** Girls should adopt heart-healthy habits early to reduce heart disease risk later in life.

**Seed direction.** Search PubMed for `childhood_lifestyle cardiovascular_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_f5e3c847c767b9e1"`

---

### 134. New guidelines address heart health in women across life stages

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_29df9fe3456cd421` |
| **Stage** | Guideline |
| **Published** | 2026-10-26 (62d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42929102/) |
| **Suggested `factor.slug`** | `sex_specific_prevention` |
| **Suggested `outcome.slug`** | `cardiovascular_disease` |

**Summary.** A major new guideline from leading medical groups outlines sex-specific strategies for preventing and managing heart disease in girls and women. It emphasizes integrating hormonal, psychosocial, and cardiovascular health across the lifespan.

**Why it matters.** Women should discuss their heart health with providers using these updated guidelines to reduce long-term risk.

**Seed direction.** Search PubMed for `sex_specific_prevention cardiovascular_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_29df9fe3456cd421"`

---

### 135. Heart defect subtype affects survival in newborns

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_191301b0cdd81fca` |
| **Stage** | research |
| **Published** | 2026-10-27 (61d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42934200/) |
| **Suggested `factor.slug`** | `hlhs_subtype` |
| **Suggested `outcome.slug`** | `mortality` |

**Summary.** Newborns with hypoplastic left heart syndrome and ventriculocoronary connections had higher mortality. The MS/AA subtype was linked to worse outcomes.

**Why it matters.** Parents of babies with this heart condition should know that subtype and connections affect survival chances.

**Seed direction.** Search PubMed for `hlhs_subtype mortality` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_191301b0cdd81fca"`

---

### 136. New blood thinner reduces bleeding after heart attack treatment

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_ea304db15aca35a9` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-31 (57d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42965935/) |
| **Suggested `factor.slug`** | `bivalirudin_infusion` |
| **Suggested `outcome.slug`** | `bleeding_and_death_after_heart_attack` |

**Summary.** In patients with heart attacks treated with emergency stenting, a new blood thinner plus a high-dose infusion reduced serious bleeding and death at 30 days compared to standard heparin. The benefit was seen primarily in reducing severe bleeding events.

**Why it matters.** If you or a loved one has a heart attack, this treatment may lower the risk of dangerous bleeding during recovery.

**Seed direction.** Search PubMed for `bivalirudin_infusion bleeding_and_death_after_heart_attack` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_ea304db15aca35a9"`

---

### 137. TAVR reduces death and hospitalization in severe aortic regurgitation

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f02b91a996c8e6a2` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-31 (57d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42965504/) |
| **Suggested `factor.slug`** | `tavr` |
| **Suggested `outcome.slug`** | `aortic_regurgitation_outcomes` |

**Summary.** In high-risk patients with severe pure aortic regurgitation, TAVR reduced death and hospitalization compared to medical therapy alone. The SEASON-AR trial showed a significant improvement in outcomes with transfemoral TAVR.

**Why it matters.** If you have severe aortic regurgitation and are high-risk for surgery, TAVR may offer a life-saving option.

**Seed direction.** Search PubMed for `tavr aortic_regurgitation_outcomes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_f02b91a996c8e6a2"`

---

### 138. New treatment reduces death and heart events in rare heart disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_73cc2659a926e2d2` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-03 (54d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42974684/) |
| **Suggested `factor.slug`** | `vutrisiran` |
| **Suggested `outcome.slug`** | `all_cause_mortality_and_cardiovascular_events` |

**Summary.** After 33 to 36 months, the treatment reduced the risk of death and heart problems in people with a rare form of heart disease caused by abnormal protein buildup. It also slowed disease progression.

**Why it matters.** If you or a loved one has this rare heart condition, this treatment may help extend life and reduce serious heart events.

**Seed direction.** Search PubMed for `vutrisiran all_cause_mortality_and_cardiovascular_events` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_73cc2659a926e2d2"`

---

### 139. Heart failure linked to fluid buildup resolved by blood flow restoration

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a447c54f16fc8e4e` |
| **Stage** | case_report |
| **Published** | 2026-11-06 (51d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42990081/) |
| **Suggested `factor.slug`** | `revascularization` |
| **Suggested `outcome.slug`** | `chylothorax_chylous_ascites` |

**Summary.** A patient with heart failure and dangerous fluid accumulation in the chest and abdomen saw both conditions resolve after treatment to improve blood flow to the heart. This rare case suggests that poor heart circulation may cause these fluid issues.

**Why it matters.** If you have heart failure and unexplained fluid buildup, talk to your doctor about blood flow issues.

**Seed direction.** Search PubMed for `revascularization chylothorax_chylous_ascites` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_a447c54f16fc8e4e"`

---

### 140. New drug improves heart and lung function in heart failure patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_42490699359b9960` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-08 (49d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42999959/) |
| **Suggested `factor.slug`** | `sotatercept` |
| **Suggested `outcome.slug`** | `combined_post_and_precapillary_ph pulmonary_hypertension` |

**Summary.** In patients with heart failure and preserved ejection fraction, the drug improved heart and lung function. It reduced pulmonary artery pressure and improved exercise capacity.

**Why it matters.** If you have heart failure with preserved ejection fraction, this treatment may help reduce symptoms and improve daily function.

**Seed direction.** Search PubMed for `sotatercept combined_post_and_precapillary_ph pulmonary_hypertension` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_42490699359b9960"`

---

### 141. New Bayer drug reduces stroke recurrence without raising bleeding risk

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e324b71361db0843` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-09 (48d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/11/09/cardiovascular-stroke-recurrence-bayer-drug-fda-approval/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `bayer_antithrombotic_drug` |
| **Suggested `outcome.slug`** | `stroke_recurrence` |

**Summary.** Bayer's new drug is the first in a novel class designed to prevent blood clots without increasing bleeding risk. It has been approved by the FDA for reducing stroke recurrence.

**Why it matters.** If you've had a stroke, this drug may help prevent another one with less bleeding risk than older treatments.

**Seed direction.** Search PubMed for `bayer_antithrombotic_drug stroke_recurrence` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_e324b71361db0843"`

---

### 142. New therapy reduces heart amyloid buildup in rare heart disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_03d0c8145e461063` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-09 (48d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43002382/) |
| **Suggested `factor.slug`** | `eplontersen` |
| **Suggested `outcome.slug`** | `attr_cmr` |

**Summary.** In a study of patients with a rare heart condition, sustained treatment reduced amyloid deposits in the heart. Changes were seen in heart structure and function over time.

**Why it matters.** If you have this type of heart disease, new treatments may slow or reverse heart damage.

**Seed direction.** Search PubMed for `eplontersen attr_cmr` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_03d0c8145e461063"`

---

### 143. New blood thinner may reduce stroke risk after mild stroke

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_75235c37d759a797` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-10 (47d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-factor-xla-inhibitor-help-prevent-stroke-certain-adults-high-risk) |
| **Suggested `factor.slug`** | `factor_xia_inhibitor` |
| **Suggested `outcome.slug`** | `stroke_prevention` |

**Summary.** Sunharbo (asundexian) is approved to help prevent stroke in adults who recently had a mild-to-moderate non-cardioembolic ischemic stroke or high-risk TIA. It is used with antiplatelet therapy.

**Why it matters.** If you've had a recent mild stroke or TIA, ask your doctor if this new option could help lower your future stroke risk.

**Seed direction.** Search PubMed for `factor_xia_inhibitor stroke_prevention` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_75235c37d759a797"`

---

### 144. Post-PCI FFR levels predict long-term heart outcomes

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_7442e0e107536157` |
| **Stage** | Guideline |
| **Published** | 2026-11-17 (40d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43042474/) |
| **Suggested `factor.slug`** | `post_pci_ffr` |
| **Suggested `outcome.slug`** | `long_term_cardiac_outcomes` |

**Summary.** Higher fractional flow reserve after stent placement is linked to better long-term outcomes. The study found consistent prognostic value over 5 years across different heart vessels.

**Why it matters.** Doctors may use post-PCI FFR results to better predict a patient’s long-term heart health and guide follow-up care.

**Seed direction.** Search PubMed for `post_pci_ffr long_term_cardiac_outcomes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_7442e0e107536157"`

---

### 145. MRI vs echo for spotting heart scar in arrhythmia patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_99de9432c299893f` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-18 (39d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43046959/) |
| **Suggested `factor.slug`** | `late_gadolinium_enhanced_mri` |
| **Suggested `outcome.slug`** | `nonischemic_myocardial_scar` |

**Summary.** Late gadolinium enhanced cardiac MRI detected nonischemic myocardial scar more accurately than intracardiac echocardiography in patients with ventricular arrhythmias. MRI showed higher sensitivity and specificity in identifying scar tissue.

**Why it matters.** This helps doctors better target ablation therapy in heart rhythm disorders, improving treatment success.

**Seed direction.** Search PubMed for `late_gadolinium_enhanced_mri nonischemic_myocardial_scar` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_99de9432c299893f"`

---

### 146. New ablation method shows better safety for afib patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_17fd51fee9267a16` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-23 (34d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43070203/) |
| **Suggested `factor.slug`** | `pulsed_field_ablation` |
| **Suggested `outcome.slug`** | `atrial_fibrillation_recurrence` |

**Summary.** Pulsed field ablation was safer than thermal ablation in treating paroxysmal atrial fibrillation, with lower rates of complications. It also showed comparable effectiveness in preventing afib recurrence.

**Why it matters.** Patients with afib may have a safer, more effective treatment option available now.

**Seed direction.** Search PubMed for `pulsed_field_ablation atrial_fibrillation_recurrence` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_17fd51fee9267a16"`

---

### 147. Lowering blood pressure more tightly cuts heart risk in kidney disease patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a51af718cb05be1a` |
| **Stage** | Guideline |
| **Published** | 2026-11-24 (33d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2856275) |
| **Suggested `factor.slug`** | `intensive_blood_pressure_lowering` |
| **Suggested `outcome.slug`** | `major_cardiovascular_events` |

**Summary.** Intensive blood pressure control reduced major cardiovascular events in adults with chronic kidney disease. The benefit was seen in both those with and without CKD.

**Why it matters.** If you have kidney disease, tighter blood pressure control may significantly lower your risk of heart attack or stroke.

**Seed direction.** Search PubMed for `intensive_blood_pressure_lowering major_cardiovascular_events` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_a51af718cb05be1a"`

---

### 148. AI analyzes ECG to flag heart amyloid risk

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_3e83141cb3b2b022` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-24 (33d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2853388) |
| **Suggested `factor.slug`** | `ai_ecg_analysis` |
| **Suggested `outcome.slug`** | `transthyretin_amyloid_cardiomyopathy` |

**Summary.** A new AI system uses routine ECGs to identify patients who may have transthyretin amyloid cardiomyopathy. It was validated and can be used locally to prioritize further testing.

**Why it matters.** If you have heart symptoms, this AI tool could help catch a rare cause earlier through a simple ECG.

**Seed direction.** Search PubMed for `ai_ecg_analysis transthyretin_amyloid_cardiomyopathy` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_3e83141cb3b2b022"`

---

### 149. Virtual heart rehab works as well as in-person

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c9e3646f3c496cfb` |
| **Stage** | Guideline |
| **Published** | 2026-11-30 (27d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43109217/) |
| **Suggested `factor.slug`** | `virtual_cardiac_rehabilitation` |
| **Suggested `outcome.slug`** | `cardiac_rehabilitation_outcomes` |

**Summary.** A new American Heart Association statement confirms virtual, remote, and hybrid cardiac rehabilitation are effective alternatives to in-person programs. These options improve access for people who can't attend facility-based sessions.

**Why it matters.** If you're recovering from heart disease, ask your doctor about virtual or remote rehab options.

**Seed direction.** Search PubMed for `virtual_cardiac_rehabilitation cardiac_rehabilitation_outcomes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_c9e3646f3c496cfb"`

---

### 150. Balloon angioplasty safely treats infant aortic coarctation

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_4ecdacf59a946919` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-30 (27d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43109199/) |
| **Suggested `factor.slug`** | `balloon_angioplasty` |
| **Suggested `outcome.slug`** | `aortic_coarctation_outcomes` |

**Summary.** In infants 3 to 12 months old, balloon angioplasty led to sustained improvement in blood flow with low complication rates over long-term follow-up. Most children maintained good outcomes without needing repeat procedures.

**Why it matters.** Parents of infants with aortic coarctation should know this treatment is safe and effective long-term.

**Seed direction.** Search PubMed for `balloon_angioplasty aortic_coarctation_outcomes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_4ecdacf59a946919"`

---

### 151. New blood thinner may reduce clot risk after heart valve surgery

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_4e8267040736abb0` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-01 (26d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2853400) |
| **Suggested `factor.slug`** | `anticoagulation_monotherapy` |
| **Suggested `outcome.slug`** | `leaflet_thrombosis` |

**Summary.** Anticoagulation monotherapy reduced leaflet thrombosis after TAVI compared to antiplatelet therapy, without increasing bleeding risk. The trial showed a significant benefit in preventing clots while maintaining safety.

**Why it matters.** Patients with artificial heart valves should discuss blood thinner options with their doctor to reduce clot risk.

**Seed direction.** Search PubMed for `anticoagulation_monotherapy leaflet_thrombosis` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_4e8267040736abb0"`

---

### 152. New scoring system predicts outcomes in children with lung vein narrowing

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b8d006de5a4a6e95` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-02 (25d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43122376/) |
| **Suggested `factor.slug`** | `invasive_pulmonary_vein_score` |
| **Suggested `outcome.slug`** | `pulmonary_vein_stenosis_outcomes` |

**Summary.** A standardized catheterization assessment called the Invasive Pulmonary Vein Score accurately predicted outcomes in children with pulmonary vein stenosis. The score was validated in a study and showed strong correlation with clinical outcomes.

**Why it matters.** This scoring system helps doctors better predict which children will need more aggressive treatment.

**Seed direction.** Search PubMed for `invasive_pulmonary_vein_score pulmonary_vein_stenosis_outcomes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_b8d006de5a4a6e95"`

---

### 153. Atherosclerotic plaques show clonal coevolution via single-cell SNVs

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_7a3ac79494c5fcc7` |
| **Stage** | Preclinical |
| **Published** | 2026-12-07 (20d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43147910/) |
| **Suggested `factor.slug`** | `somatic_snvs` |
| **Suggested `outcome.slug`** | `atherosclerotic_plaque_progression` |

**Summary.** Single-cell analysis of human atherosclerotic plaques revealed intercellular plasticity and clonal coevolution using somatic mutations as natural barcodes. These findings suggest that plaque cells evolve together over time, potentially influencing disease progression.

**Why it matters.** This insight into plaque evolution may help identify new targets for preventing heart attacks and strokes.

**Seed direction.** Search PubMed for `somatic_snvs atherosclerotic_plaque_progression` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_7a3ac79494c5fcc7"`

---

### 154. New drug improves heart energy and blood flow in HCM patients in 12 weeks

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_305fbef84bf51c32` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-07 (20d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43147899/) |
| **Suggested `factor.slug`** | `aficamten` |
| **Suggested `outcome.slug`** | `myocardial_energetics` |

**Summary.** In a 12-week study, patients with obstructive hypertrophic cardiomyopathy showed improved heart energy use, blood flow, and oxygen levels. These changes were measured using advanced imaging techniques.

**Why it matters.** If you have HCM, this treatment may help your heart work better and reduce symptoms like shortness of breath.

**Seed direction.** Search PubMed for `aficamten myocardial_energetics` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_305fbef84bf51c32"`

---

### 155. AI analysis of CT scans predicts survival after heart valve surgery

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_10442f41c99ac22c` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-07 (20d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43146453/) |
| **Suggested `factor.slug`** | `ai_ct_body_composition_analysis` |
| **Suggested `outcome.slug`** | `mortality_after_tavr` |

**Summary.** Deep learning models using 3D CT scans accurately predicted mortality in patients undergoing transcatheter aortic valve replacement. The tool identified body composition as a key factor linked to survival outcomes.

**Why it matters.** This AI tool could help doctors better assess patient risk before heart valve surgery.

**Seed direction.** Search PubMed for `ai_ct_body_composition_analysis mortality_after_tavr` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_10442f41c99ac22c"`

---

### 156. Heart disease prevention starts before birth and lasts a lifetime

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_0cbfc2780abd765c` |
| **Stage** | Guideline |
| **Published** | 2026-12-10 (17d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/12/10/new-cardiovascular-disease-prevention-guidelines-infancy-to-old-age/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `lifelong_prevention` |
| **Suggested `outcome.slug`** | `cardiovascular_disease` |

**Summary.** New guidelines recommend starting heart disease prevention from before birth and continuing into old age. The approach emphasizes lifelong lifestyle and medical management.

**Why it matters.** Start protecting your heart early—healthy habits from infancy to old age can significantly reduce risk.

**Seed direction.** Search PubMed for `lifelong_prevention cardiovascular_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_0cbfc2780abd765c"`

---

### 157. New heart disease prevention guidelines update recommendations for all ages

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_96fee01e29160f66` |
| **Stage** | Guideline |
| **Published** | 2026-12-10 (17d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43165698/) |
| **Suggested `factor.slug`** | `cardiovascular_prevention` |
| **Suggested `outcome.slug`** | `cardiovascular_disease` |

**Summary.** The 2026 guidelines replace the 2019 version with updated strategies for preventing cardiovascular disease across all age groups, from children to adults.

**Why it matters.** Clinicians should use these updated guidelines to help patients of all ages achieve better heart health and prevent disease.

**Seed direction.** Search PubMed for `cardiovascular_prevention cardiovascular_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_96fee01e29160f66"`

---

### 158. Start heart health early to prevent disease across life

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_542f69488d754763` |
| **Stage** | Guideline |
| **Published** | 2026-12-10 (17d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43165632/) |
| **Suggested `factor.slug`** | `early_intervention` |
| **Suggested `outcome.slug`** | `cardiovascular_disease` |

**Summary.** The 2026 ACC/AHA guideline recommends beginning cardiovascular prevention in childhood and during pregnancy. It emphasizes teamwork among doctors across specialties for lifelong risk management.

**Why it matters.** Talk to your doctor about heart health starting in childhood and during pregnancy to reduce long-term risk.

**Seed direction.** Search PubMed for `early_intervention cardiovascular_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_542f69488d754763"`

---

### 159. Larger left atrial size linked to higher AF risk after surgery

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_ba98ebe6e794afd7` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-10 (17d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43164092/) |
| **Suggested `factor.slug`** | `left_atrial_volume_index` |
| **Suggested `outcome.slug`** | `new_onset_atrial_fibrillation` |

**Summary.** Patients with a higher left atrial volume index had a significantly increased risk of developing atrial fibrillation after noncardiac surgery. The study found this measure improved prediction beyond traditional risk factors.

**Why it matters.** If you're having noncardiac surgery, knowing your heart's size may help predict AF risk and guide care.

**Seed direction.** Search PubMed for `left_atrial_volume_index new_onset_atrial_fibrillation` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_ba98ebe6e794afd7"`

---

### 160. New guidelines update care for hypertrophic cardiomyopathy

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_0ee0a94b7e6b8154` |
| **Stage** | Guideline |
| **Published** | 2026-12-14 (13d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43186068/) |
| **Suggested `factor.slug`** | `hypertrophic_cardiomyopathy_management` |
| **Suggested `outcome.slug`** | `hypertrophic_cardiomyopathy` |

**Summary.** The 2026 AHA/ACC guidelines provide updated recommendations for managing hypertrophic cardiomyopathy based on the latest evidence. They aim to improve diagnosis, treatment, and long-term outcomes for patients.

**Why it matters.** Know that updated guidelines now offer clearer, evidence-based care for this inherited heart condition.

**Seed direction.** Search PubMed for `hypertrophic_cardiomyopathy_management hypertrophic_cardiomyopathy` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_0ee0a94b7e6b8154"`

---

### 161. New imaging marker detects early heart changes in HCM gene carriers

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_10d179e75b482aab` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-15 (12d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43191827/) |
| **Suggested `factor.slug`** | `myocardial_sheetlet_abnormality` |
| **Suggested `outcome.slug`** | `sarcomere_dysfunction_in_hcm` |

**Summary.** A new MRI-based marker called myocardial sheetlet abnormality can detect early sarcomere dysfunction in people with genetic variants linked to hypertrophic cardiomyopathy, even before heart thickening appears.

**Why it matters.** Carriers of HCM gene variants may now be monitored earlier, enabling timely intervention before symptoms develop.

**Seed direction.** Search PubMed for `myocardial_sheetlet_abnormality sarcomere_dysfunction_in_hcm` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_10d179e75b482aab"`

---

### 162. New pacing method may reduce heart failure risk

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f50712df7c7848f5` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-15 (12d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2855972) |
| **Suggested `factor.slug`** | `left_bundle_branch_area_pacing` |
| **Suggested `outcome.slug`** | `heart_failure_hospitalization` |

**Summary.** In patients with heart block and normal heart function, left bundle-branch area pacing reduced heart failure hospitalizations compared to traditional pacing over 24 months.

**Why it matters.** If you have a pacemaker, ask your doctor if left bundle-branch area pacing could help protect your heart.

**Seed direction.** Search PubMed for `left_bundle_branch_area_pacing heart_failure_hospitalization` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_f50712df7c7848f5"`

---

### 163. New MRI method detects hidden heart disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_111ed6e0d8e89bf6` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-21 (6d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43222527/) |
| **Suggested `factor.slug`** | `cvmr` |
| **Suggested `outcome.slug`** | `cardiac_histiocytosis` |

**Summary.** Cardiovascular MRI identified previously undetected cardiac histiocytosis in patients with unexplained heart issues. The technique revealed abnormal tissue buildup in the heart muscle not visible with standard imaging.

**Why it matters.** If you have unexplained heart symptoms, ask your doctor about advanced MRI scans.

**Seed direction.** Search PubMed for `cvmr cardiac_histiocytosis` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_111ed6e0d8e89bf6"`

---

### 164. New heart health guidelines for women across life stages

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f7e6937445306caf` |
| **Stage** | Guideline |
| **Published** | 2026-12-22 (5d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2857194) |
| **Suggested `factor.slug`** | `life_course_framework` |
| **Suggested `outcome.slug`** | `cardiovascular_disease` |

**Summary.** A new framework from major medical groups recommends tracking heart health in women and girls from childhood through menopause. The guidance emphasizes prevention and early intervention throughout life.

**Why it matters.** Women should discuss heart health with their doctors starting in childhood and continue monitoring through pregnancy and menopause.

**Seed direction.** Search PubMed for `life_course_framework cardiovascular_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_f7e6937445306caf"`

---

### 165. Personalized heart monitoring reduces complications in major surgery

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c6680c729ac28831` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-22 (5d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2855713) |
| **Suggested `factor.slug`** | `cardiac_index_guided_therapy` |
| **Suggested `outcome.slug`** | `postoperative_complications` |

**Summary.** In high-risk patients having major abdominal surgery, individualized cardiac index-guided therapy reduced complications compared to standard care. The trial showed a significant improvement in outcomes with this tailored approach.

**Why it matters.** If you're facing major surgery, ask your care team about personalized heart monitoring to lower your risk.

**Seed direction.** Search PubMed for `cardiac_index_guided_therapy postoperative_complications` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_c6680c729ac28831"`

---

### 166. CMR scan may spare some sarcoidosis patients from defibrillator

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_723c3c92dd913e90` |
| **Stage** | Guideline |
| **Published** | 2026-12-23 (4d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43231245/) |
| **Suggested `factor.slug`** | `cmr_lge` |
| **Suggested `outcome.slug`** | `arrhythmic_events` |

**Summary.** Patients with sarcoidosis and high-grade heart block who show no scar on CMR scans have very low risk of dangerous arrhythmias. This suggests some patients may not need a defibrillator despite current guidelines.

**Why it matters.** If you have sarcoidosis and heart block, a CMR scan could help avoid an unnecessary defibrillator implant.

**Seed direction.** Search PubMed for `cmr_lge arrhythmic_events` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_723c3c92dd913e90"`

---

### 167. Residual leak after mitral valve repair varies by cause

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_792d4d1166aa2c00` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-03 (24d ago) |
| **Strength** | 92% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43128289/) |
| **Suggested `factor.slug`** | `transcatheter_edge_to_edge_repair` |
| **Suggested `outcome.slug`** | `all_cause_mortality` |

**Summary.** After transcatheter edge-to-edge repair, residual mitral regurgitation had different long-term outcomes depending on the underlying cause. Patients with degenerative MR had worse 5-year survival compared to those with functional MR.

**Why it matters.** If you have mitral regurgitation, knowing the cause helps predict long-term outcomes and guide treatment decisions.

**Seed direction.** Search PubMed for `transcatheter_edge_to_edge_repair all_cause_mortality` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_792d4d1166aa2c00"`

---

### 168. Updated Heart Disease Guidelines for Older Adults

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_99b0c6b66be5ad72` |
| **Stage** | Guideline |
| **Published** | 2026-09-22 (96d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2853628) |
| **Suggested `factor.slug`** | `age_inclusive_care` |
| **Suggested `outcome.slug`** | `cvd` |

**Summary.** The American College of Cardiology released new guidelines for heart disease care in older adults. These emphasize age-specific treatment adjustments for better outcomes.

**Why it matters.** Older adults with heart disease should ask their doctor about age-appropriate care plans, as new guidelines now standardize personalized treatment approaches.

**Seed direction.** Search PubMed for `age_inclusive_care cvd` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_99b0c6b66be5ad72"`

---

### 169. Microplastics Found in Blood of Heart Attack Patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_8b0f91e34d087299` |
| **Stage** | Preclinical |
| **Published** | 2026-10-06 (82d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854235) |
| **Suggested `factor.slug`** | `microplastics` |
| **Suggested `outcome.slug`** | `myocardial_infarction` |

**Summary.** More microplastics and nanoplastics were detected in the coronary blood of patients having heart attacks compared to healthy individuals or those with chronic heart conditions.

**Why it matters.** This suggests environmental pollutants may play a role in heart disease—consider reducing plastic use to protect heart health.

**Seed direction.** Search PubMed for `microplastics myocardial_infarction` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_8b0f91e34d087299"`

---

### 170. Cold-stored platelets work as well as room-temp ones in heart surgery

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_503518f8e1f10207` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-13 (75d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2852951) |
| **Suggested `factor.slug`** | `cold_stored_platelets` |
| **Suggested `outcome.slug`** | `bleeding_during_cardiac_surgery` |

**Summary.** In patients bleeding during heart surgery, platelets stored cold for up to 21 days were as safe and effective as those stored at room temperature for 5 to 7 days.

**Why it matters.** This could extend platelet supply and reduce waste, improving availability for critical surgeries.

**Seed direction.** Search PubMed for `cold_stored_platelets bleeding_during_cardiac_surgery` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_503518f8e1f10207"`

---

### 171. AI-Enhanced CT Scans Predict Survival After Heart Valve Surgery

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_cef237f25f838825` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-20 (68d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42899353/) |
| **Suggested `factor.slug`** | `ai_ct_body_composition` |
| **Suggested `outcome.slug`** | `mortality_after_tavr` |

**Summary.** Deep learning analysis of 3D CT scans showed that body composition is linked to survival after transcatheter aortic valve replacement. Patients with lower muscle mass had higher mortality rates.

**Why it matters.** This AI tool could help doctors identify high-risk patients before heart valve surgery.

**Seed direction.** Search PubMed for `ai_ct_body_composition mortality_after_tavr` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_cef237f25f838825"`

---

### 172. Genetic testing predicts survival in children with heart failure

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a008d7471196e03f` |
| **Stage** | research |
| **Published** | 2026-10-27 (61d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42935448/) |
| **Suggested `factor.slug`** | `genetic_variant` |
| **Suggested `outcome.slug`** | `survival` |

**Summary.** Children with dilated cardiomyopathy and pathogenic gene variants had worse survival. The study found a significant association between genetic causes and disease severity.

**Why it matters.** If your child has heart failure, genetic testing may help predict outcomes and guide care.

**Seed direction.** Search PubMed for `genetic_variant survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_a008d7471196e03f"`

---

### 173. New insight into heart failure in children with small left heart

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_5d93b72ae78b66c1` |
| **Stage** | Preclinical |
| **Published** | 2026-10-28 (60d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42948889/) |
| **Suggested `factor.slug`** | `diastolic_dysfunction` |
| **Suggested `outcome.slug`** | `left_ventricular_dysfunction` |

**Summary.** Pressure-volume loop analysis in 13 children with borderline left heart showed diastolic dysfunction is due to impaired active relaxation, not stiffness. This clarifies the underlying mechanism in a high-risk group.

**Why it matters.** Understanding the cause helps guide future treatments for children with congenital heart defects affecting heart filling.

**Seed direction.** Search PubMed for `diastolic_dysfunction left_ventricular_dysfunction` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_5d93b72ae78b66c1"`

---

### 174. New method reduces heart risks in dialysis patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_fe97cbfed6f1788a` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-02 (55d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42971570/) |
| **Suggested `factor.slug`** | `orbital_atherectomy` |
| **Suggested `outcome.slug`** | `adverse_events_after_stent` |

**Summary.** In patients with severe artery calcification and kidney disease, orbital atherectomy led to better outcomes than balloon angioplasty before stent placement. The study included 2,001 patients and showed improved results with the newer technique.

**Why it matters.** If you have kidney disease and heart artery blockages, ask your doctor about this safer stent method.

**Seed direction.** Search PubMed for `orbital_atherectomy adverse_events_after_stent` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_fe97cbfed6f1788a"`

---

### 175. New tool predicts heart failure risk in veterans

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_1f2cdd36b6eba89b` |
| **Stage** | Guideline |
| **Published** | 2026-11-02 (55d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42969140/) |
| **Suggested `factor.slug`** | `prevent_hf_risk_equation` |
| **Suggested `outcome.slug`** | `heart_failure` |

**Summary.** The PREVENT-HF risk equation accurately predicted heart failure in U.S. veterans. It showed strong performance across diverse groups in the validation study.

**Why it matters.** Veterans and their doctors can use this tool to identify high-risk individuals early and take preventive steps.

**Seed direction.** Search PubMed for `prevent_hf_risk_equation heart_failure` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_1f2cdd36b6eba89b"`

---

### 176. Digital tool improves heart failure care after hospital discharge

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_ee4683160cf6c01e` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-06 (51d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42993694/) |
| **Suggested `factor.slug`** | `digital_health_intervention` |
| **Suggested `outcome.slug`** | `heart_failure_management` |

**Summary.** A digital health intervention helped patients in Brazil follow heart failure treatment guidelines more consistently after hospital discharge. It led to better medication use and improved outcomes compared to standard care.

**Why it matters.** If you or a loved one has heart failure, using a digital tool after hospitalization may help manage treatment more effectively.

**Seed direction.** Search PubMed for `digital_health_intervention heart_failure_management` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_ee4683160cf6c01e"`

---

### 177. Digital tool helps heart failure patients get optimal meds after hospital

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_30eb32a4cc2d118c` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-08 (49d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42999997/) |
| **Suggested `factor.slug`** | `digital_health_intervention` |
| **Suggested `outcome.slug`** | `medication_optimization` |

**Summary.** A digital health intervention improved guideline-directed medical therapy titration in heart failure patients after hospital discharge. The trial showed meaningful improvements in medication optimization compared to standard care.

**Why it matters.** If you or a loved one has heart failure, ask your doctor about digital tools to help manage medications after hospitalization.

**Seed direction.** Search PubMed for `digital_health_intervention medication_optimization` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_30eb32a4cc2d118c"`

---

### 178. New imaging method improves heart treatment decisions in amyloidosis

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_7e37489865e3a664` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-09 (48d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43002392/) |
| **Suggested `factor.slug`** | `multimodal_imaging` |
| **Suggested `outcome.slug`** | `attr_cm` |

**Summary.** Multimodal imaging helps doctors better understand treatment response and guide patient discussions in transthyretin amyloid cardiomyopathy. It enables earlier detection and more personalized care.

**Why it matters.** Patients with this heart condition can now get more accurate treatment plans using advanced imaging.

**Seed direction.** Search PubMed for `multimodal_imaging attr_cm` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_7e37489865e3a664"`

---

### 179. New method grows heart cells with adult-like metabolism

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_ebfa684b8c5d1849` |
| **Stage** | Preclinical |
| **Published** | 2026-11-10 (47d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43006183/) |
| **Suggested `factor.slug`** | `chemically_defined_medium` |
| **Suggested `outcome.slug`** | `mitochondrial_disease_modeling` |

**Summary.** Scientists developed a chemical method to turn stem cells into heart cells with adult-like metabolism. This improves modeling of mitochondrial diseases like Friedreich ataxia-related heart damage.

**Why it matters.** Better lab models may lead to improved treatments for inherited heart conditions linked to mitochondrial dysfunction.

**Seed direction.** Search PubMed for `chemically_defined_medium mitochondrial_disease_modeling` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_ebfa684b8c5d1849"`

---

### 180. Biatrial ablation may reduce AF recurrence after valve surgery

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b3c5506aecc81c08` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-16 (41d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43038430/) |
| **Suggested `factor.slug`** | `biatrial_maze_ablation` |
| **Suggested `outcome.slug`** | `atrial_fibrillation_recurrence` |

**Summary.** In patients with persistent atrial fibrillation undergoing valve surgery, biatrial maze ablation led to lower AF recurrence compared to left atrial ablation alone. The trial showed a significant improvement in long-term rhythm control.

**Why it matters.** If you have persistent AF and need valve surgery, ask your doctor about biatrial ablation for better long-term results.

**Seed direction.** Search PubMed for `biatrial_maze_ablation atrial_fibrillation_recurrence` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_b3c5506aecc81c08"`

---

### 181. New heart surgery method offers safer option for HCM patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_10cdaa76d3bf4398` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-16 (41d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43038427/) |
| **Suggested `factor.slug`** | `transapical_beating_heart_septal_myectomy` |
| **Suggested `outcome.slug`** | `obstructive_hypertrophic_cardiomyopathy` |

**Summary.** A new transapical beating-heart septal myectomy technique has been developed for obstructive hypertrophic cardiomyopathy. It may improve access to this life-saving surgery beyond specialized centers.

**Why it matters.** This advance could make a critical treatment more available to patients with severe heart muscle thickening.

**Seed direction.** Search PubMed for `transapical_beating_heart_septal_myectomy obstructive_hypertrophic_cardiomyopathy` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_10cdaa76d3bf4398"`

---

### 182. New echo method detects heart fibrosis in boys with DMD

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f3e17bb84cd9d26c` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-16 (41d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43036894/) |
| **Suggested `factor.slug`** | `myocardial_work_analysis` |
| **Suggested `outcome.slug`** | `myocardial_fibrosis` |

**Summary.** A new echocardiographic method called myocardial work can detect early heart fibrosis in boys with Duchenne muscular dystrophy, even when heart function appears normal. The study included 242 boys aged 6–18 with genetically confirmed DMD.

**Why it matters.** This test could help catch heart damage earlier in DMD, allowing for timely treatment to protect heart function.

**Seed direction.** Search PubMed for `myocardial_work_analysis myocardial_fibrosis` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_f3e17bb84cd9d26c"`

---

### 183. New guidelines for treating stubborn high blood pressure

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f83ab564bc8f87cc` |
| **Stage** | Guideline |
| **Published** | 2026-11-17 (40d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2855965) |
| **Suggested `factor.slug`** | `resistant_hypertension_guideline` |
| **Suggested `outcome.slug`** | `hypertension` |

**Summary.** The American College of Cardiology released updated guidance for managing resistant hypertension. The recommendations focus on lifestyle changes, medication adjustments, and identifying underlying causes.

**Why it matters.** If you have high blood pressure that doesn’t respond to standard treatment, talk to your doctor about these new guidelines.

**Seed direction.** Search PubMed for `resistant_hypertension_guideline hypertension` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_f83ab564bc8f87cc"`

---

### 184. New method detects heart rhythm changes in early LMNA cardiomyopathy

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_0ed1d8be0a1d0ada` |
| **Stage** | Preclinical |
| **Published** | 2026-11-18 (39d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43046972/) |
| **Suggested `factor.slug`** | `multiscale_rr_analysis` |
| **Suggested `outcome.slug`** | `lmna_cardiomyopathy` |

**Summary.** Researchers found that analyzing heart rate variability across multiple time scales can detect early electrical abnormalities in people with LMNA cardiomyopathy before symptoms appear. This approach may allow earlier diagnosis and intervention.

**Why it matters.** People with LMNA gene mutations should consider early cardiac monitoring to catch heart issues before they become serious.

**Seed direction.** Search PubMed for `multiscale_rr_analysis lmna_cardiomyopathy` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_0ed1d8be0a1d0ada"`

---

### 185. New MRI method predicts heart failure risk in cardiomyopathy

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e3195f2213b68e84` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-18 (39d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43046969/) |
| **Suggested `factor.slug`** | `4d_flow_cmr` |
| **Suggested `outcome.slug`** | `adverse_cardiac_outcomes` |

**Summary.** In a study of 675 patients with dilated cardiomyopathy, 4D flow CMR detected left ventricular kinetic energy levels that predicted future heart failure or death. Higher kinetic energy was linked to worse outcomes.

**Why it matters.** People with heart muscle disease may benefit from early risk assessment using advanced MRI scans.

**Seed direction.** Search PubMed for `4d_flow_cmr adverse_cardiac_outcomes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_e3195f2213b68e84"`

---

### 186. RV shape and valve leaks affect heart function during exercise

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_2e4ef3ecc57ca2b7` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-18 (39d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43046954/) |
| **Suggested `factor.slug`** | `ventricular_morphology` |
| **Suggested `outcome.slug`** | `exercise_hemodynamics` |

**Summary.** In adults who had Fontan surgery, right ventricular dominance and atrioventricular valve regurgitation were linked to worse exercise hemodynamics. The study included 108 patients assessed with invasive and semi-invasive exercise testing.

**Why it matters.** If you had Fontan surgery as a child, talk to your doctor about how heart function during activity may affect long-term health.

**Seed direction.** Search PubMed for `ventricular_morphology exercise_hemodynamics` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_2e4ef3ecc57ca2b7"`

---

### 187. New heart procedure improves symptoms in severe tricuspid regurgitation

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e429b30182a87aef` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-24 (33d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43074159/) |
| **Suggested `factor.slug`** | `transcatheter_edge_to_edge_repair` |
| **Suggested `outcome.slug`** | `tricuspid_regurgitation` |

**Summary.** After 1 year, patients with severe tricuspid regurgitation had better symptoms and health status with transcatheter edge-to-edge repair plus medication compared to medication alone. Long-term outcomes beyond 1 year remain under study.

**Why it matters.** If you have severe tricuspid regurgitation, this procedure may improve your quality of life over time.

**Seed direction.** Search PubMed for `transcatheter_edge_to_edge_repair tricuspid_regurgitation` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_e429b30182a87aef"`

---

### 188. Starting this cholesterol drug before heart attack treatment improves outcomes

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f939b129b543d145` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-01 (26d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2853273) |
| **Suggested `factor.slug`** | `evolocumab` |
| **Suggested `outcome.slug`** | `acute_myocardial_infarction_outcomes` |

**Summary.** Patients who started evolocumab before heart attack treatment achieved lower LDL cholesterol levels. This was linked to better clinical outcomes after the procedure.

**Why it matters.** If you're at high risk for a heart attack, ask your doctor if early cholesterol-lowering therapy could help reduce complications.

**Seed direction.** Search PubMed for `evolocumab acute_myocardial_infarction_outcomes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_f939b129b543d145"`

---

### 189. A protein linked to heart disease triggers aging and inflammation

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_af29a7fb7dcf4100` |
| **Stage** | Preclinical |
| **Published** | 2026-12-08 (19d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43152214/) |
| **Suggested `factor.slug`** | `acbp` |
| **Suggested `outcome.slug`** | `atherosclerotic_risk` |

**Summary.** High levels of ACBP in the blood are tied to atherosclerosis, even when cholesterol is controlled. This protein connects inflammation and cellular aging in blood vessels.

**Why it matters.** People with heart disease may face higher risk if ACBP levels are high, even with normal cholesterol.

**Seed direction.** Search PubMed for `acbp atherosclerotic_risk` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_af29a7fb7dcf4100"`

---

### 190. Stent treatment improves leg quality of life in clot patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b3301e6b2a4a730d` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-08 (19d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43152202/) |
| **Suggested `factor.slug`** | `iliac_vein_stent` |
| **Suggested `outcome.slug`** | `postthrombotic_syndrome_quality_of_life` |

**Summary.** In a 24-month trial, patients with postthrombotic syndrome who received iliac vein stents reported significantly better quality of life and symptom relief compared to those who did not. The treatment was safe and showed lasting benefits.

**Why it matters.** If you have lasting leg pain after a blood clot, stent treatment may improve your daily life and reduce discomfort.

**Seed direction.** Search PubMed for `iliac_vein_stent postthrombotic_syndrome_quality_of_life` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_b3301e6b2a4a730d"`

---

### 191. Fat around the heart increases in heart failure patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_da591cb58dccc381` |
| **Stage** | Preclinical |
| **Published** | 2026-12-15 (12d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43190330/) |
| **Suggested `factor.slug`** | `epicardial_adipose_tissue` |
| **Suggested `outcome.slug`** | `heart_failure` |

**Summary.** Epicardial fat tissue was found to expand and infiltrate heart muscle in patients with heart failure. The study compared 12 healthy donors to 32 patients with dilated cardiomyopathy.

**Why it matters.** Excess fat around the heart may worsen heart failure—maintaining a healthy weight could help protect heart function.

**Seed direction.** Search PubMed for `epicardial_adipose_tissue heart_failure` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_da591cb58dccc381"`

---

### 192. DTI detects early heart changes in gene carriers

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_2fca457b59ae2a7e` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-15 (12d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43191825/) |
| **Suggested `factor.slug`** | `diffusion_tensor_imaging` |
| **Suggested `outcome.slug`** | `subclinical_hcm` |

**Summary.** Diffusion tensor imaging found subtle heart changes in people with a sarcomere gene mutation before symptoms appear. These changes were detectable even in those with normal heart function.

**Why it matters.** People with a family history of HCM may benefit from early detection using advanced imaging.

**Seed direction.** Search PubMed for `diffusion_tensor_imaging subclinical_hcm` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_2fca457b59ae2a7e"`

---

### 193. Invasive testing finds cause of chest pain in 30-50% of patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_97033740ffc36069` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-17 (10d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43202367/) |
| **Suggested `factor.slug`** | `invasive_coronary_function_testing` |
| **Suggested `outcome.slug`** | `ischemia_with_nonobstructive_coronary_arteries` |

**Summary.** Up to half of patients with chest pain and normal coronary arteries have abnormal blood flow. Invasive testing identified the cause in most cases, with no serious safety issues.

**Why it matters.** If you have chest pain but normal arteries, ask your doctor about functional testing to find the real cause.

**Seed direction.** Search PubMed for `invasive_coronary_function_testing ischemia_with_nonobstructive_coronary_arteries` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_97033740ffc36069"`

---

### 194. Overactive carotid body linked to breathing issues in heart failure

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b16fb90f928847f6` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-24 (3d ago) |
| **Strength** | 90% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43237134/) |
| **Suggested `factor.slug`** | `carotid_body_hyperexcitability` |
| **Suggested `outcome.slug`** | `exercise_ventilatory_dysfunction` |

**Summary.** People with heart failure with preserved ejection fraction often have trouble breathing during exercise. This study found that an overactive carotid body may be causing abnormal breathing control.

**Why it matters.** If confirmed, targeting the carotid body could help improve exercise tolerance in heart failure patients.

**Seed direction.** Search PubMed for `carotid_body_hyperexcitability exercise_ventilatory_dysfunction` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_b16fb90f928847f6"`

---

### 195. Nearly 80% of young adults with metabolic syndrome show early artery damage

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_98d9e89377de3985` |
| **Stage** | research |
| **Published** | 2026-10-06 (82d ago) |
| **Strength** | 85% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854233) |
| **Suggested `factor.slug`** | `ckm_syndrome` |
| **Suggested `outcome.slug`** | `artery_damage` |

**Summary.** A study found that nearly 80% of young adults with cardiovascular-kidney-metabolic (CKM) syndrome had early signs of artery damage. This condition is linked to worse cardiovascular health.

**Why it matters.** Young adults with metabolic issues should get heart health checked early to prevent future problems.

**Seed direction.** Search PubMed for `ckm_syndrome artery_damage` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_98d9e89377de3985"`

---

### 196. Both high and low testosterone linked to higher AF risk in men

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_5e13d4948f96bd0c` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-20 (68d ago) |
| **Strength** | 85% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854681) |
| **Suggested `factor.slug`** | `testosterone_level` |
| **Suggested `outcome.slug`** | `atrial_fibrillation` |

**Summary.** Men with either high or low testosterone levels had a higher risk of developing atrial fibrillation. The study found a U-shaped association between testosterone levels and AF risk.

**Why it matters.** Men with extreme testosterone levels should talk to their doctor about heart health risks.

**Seed direction.** Search PubMed for `testosterone_level atrial_fibrillation` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_5e13d4948f96bd0c"`

---

### 197. AI tool improves risk prediction in TAVR patients using CT scans

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_1809b0a003003d3b` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-23 (65d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42910413/) |
| **Suggested `factor.slug`** | `ct_ai_body_composition` |
| **Suggested `outcome.slug`** | `tavr_complications` |

**Summary.** A new AI-based method analyzes CT scans to assess body composition and predict risks in patients undergoing transcatheter aortic valve replacement (TAVR). The tool identified patients at higher risk for complications with greater accuracy than traditional methods.

**Why it matters.** Doctors may use this AI tool to better assess patient risk before TAVR, leading to more personalized care.

**Seed direction.** Search PubMed for `ct_ai_body_composition tavr_complications` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_1809b0a003003d3b"`

---

### 198. New study finds one blood thinner better than another for heart patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a91e655b58b42fca` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-29 (59d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42953942/) |
| **Suggested `factor.slug`** | `clopidogrel` |
| **Suggested `outcome.slug`** | `major_adverse_cardiac_events` |

**Summary.** After stopping dual therapy following heart stent placement, patients with higher atherothrombotic risk had better outcomes with clopidogrel alone than with aspirin alone. The benefit was more pronounced in those with greater overall risk.

**Why it matters.** If you've had a stent, ask your doctor if switching to clopidogrel may be better based on your risk level.

**Seed direction.** Search PubMed for `clopidogrel major_adverse_cardiac_events` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_a91e655b58b42fca"`

---

### 199. New pump method improves heart function during ECMO

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_88d14f7cd2aacbb1` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-31 (57d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42966011/) |
| **Suggested `factor.slug`** | `micro_axial_flow_pump` |
| **Suggested `outcome.slug`** | `cardiac_recovery` |

**Summary.** In patients on ECMO for heart failure, a micro-pump reduced heart strain better than a balloon pump. This may improve recovery chances.

**Why it matters.** For patients on ECMO for heart failure, better heart unloading may lead to improved recovery and outcomes.

**Seed direction.** Search PubMed for `micro_axial_flow_pump cardiac_recovery` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_88d14f7cd2aacbb1"`

---

### 200. Polygenic score for HCM works across diverse populations

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c51cc9de764aaafc` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-03 (54d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42974673/) |
| **Suggested `factor.slug`** | `polygenic_score` |
| **Suggested `outcome.slug`** | `hypertrophic_cardiomyopathy` |

**Summary.** A polygenic score for hypertrophic cardiomyopathy showed consistent accuracy across diverse US populations. The score maintained predictive power in individuals of African, Hispanic, and Asian ancestry.

**Why it matters.** This means genetic risk scores can be used more broadly in clinical care, improving early detection across racial groups.

**Seed direction.** Search PubMed for `polygenic_score hypertrophic_cardiomyopathy` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_c51cc9de764aaafc"`

---

### 201. Digital reminders boost statin refill rates in at-risk patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_88f73904e11ee1ce` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-03 (54d ago) |
| **Strength** | 85% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2853391) |
| **Suggested `factor.slug`** | `digital_outreach` |
| **Suggested `outcome.slug`** | `statin_refill` |

**Summary.** Adaptive digital outreach improved short-term statin refills compared to usual communication. The study included adults with high risk for heart disease and recent nonadherence.

**Why it matters.** If you're on statins, ask your doctor about digital reminders to stay on track.

**Seed direction.** Search PubMed for `digital_outreach statin_refill` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_88f73904e11ee1ce"`

---

### 202. New blood test may detect early heart disease in low-risk people

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_28d2c930133806e3` |
| **Stage** | Phase 2 |
| **Published** | 2026-11-05 (52d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42985773/) |
| **Suggested `factor.slug`** | `metabolomic_signature` |
| **Suggested `outcome.slug`** | `subclinical_atherosclerosis` |

**Summary.** A new metabolomic test identified 54 metabolites linked to early atherosclerosis in adults without traditional risk factors. The study included 1,212 adults undergoing screening.

**Why it matters.** People without known heart risks may still have early disease—this test could help catch it earlier.

**Seed direction.** Search PubMed for `metabolomic_signature subclinical_atherosclerosis` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_28d2c930133806e3"`

---

### 203. New heart procedure reduces leakage and improves symptoms

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_892b7a22437cb719` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-11 (46d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43012111/) |
| **Suggested `factor.slug`** | `transcatheter_mitral_cerclage` |
| **Suggested `outcome.slug`** | `functional_mitral_regurgitation` |

**Summary.** A new catheter-based procedure reduced mitral regurgitation and improved heart failure symptoms in patients with functional mitral regurgitation. Five-year outcomes showed sustained benefits in ventricular shape and function.

**Why it matters.** If you have heart failure with leaking valves, this procedure may offer long-term symptom relief and better heart function.

**Seed direction.** Search PubMed for `transcatheter_mitral_cerclage functional_mitral_regurgitation` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_892b7a22437cb719"`

---

### 204. AI tool improves diastolic mechanics analysis in Takotsubo syndrome

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_9f7f93afc49a54cd` |
| **Stage** | Preclinical |
| **Published** | 2026-11-11 (46d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43012108/) |
| **Suggested `factor.slug`** | `motion_informed_neural_network` |
| **Suggested `outcome.slug`** | `diastolic_mechanics` |

**Summary.** A new AI model analyzed echocardiograms from 1,142 patients to better understand diastolic function in Takotsubo syndrome. It used data from both TTS and heart attack patients to improve diagnostic accuracy.

**Why it matters.** This AI tool may help doctors more accurately diagnose and monitor heart function in Takotsubo syndrome patients.

**Seed direction.** Search PubMed for `motion_informed_neural_network diastolic_mechanics` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_9f7f93afc49a54cd"`

---

### 205. New treatment reduces heart rate in POTS patients by 11.4 beats per minute

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b2ed2cb7d79e396e` |
| **Stage** | Phase 2 |
| **Published** | 2026-11-13 (44d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/regeneron-posts-mid-stage-pots-data-kyverna-completes-car-t-filing/) |
| **Suggested `factor.slug`** | `monoclonal_antibody` |
| **Suggested `outcome.slug`** | `heart_rate_reduction` |

**Summary.** In a mid-stage trial, a monoclonal antibody reduced heart rate by an average of 11.4 beats per minute in patients with POTS. The treatment was administered at a dose of 450 mg.

**Why it matters.** People with POTS may see meaningful symptom relief with this new treatment option.

**Seed direction.** Search PubMed for `monoclonal_antibody heart_rate_reduction` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_b2ed2cb7d79e396e"`

---

### 206. Immersive reality improves surgical training for heart and lung procedures

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c87d90083fe0a498` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-16 (41d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43038436/) |
| **Suggested `factor.slug`** | `immersive_reality` |
| **Suggested `outcome.slug`** | `surgical_skill` |

**Summary.** Virtual and augmented reality are enhancing how cardiothoracic surgeons learn complex anatomy and practice procedures. These tools help trainees rehearse rare intraoperative crises in a safe, 3D environment.

**Why it matters.** Surgeons-in-training can now practice high-risk procedures in immersive simulations, improving real-world performance and patient safety.

**Seed direction.** Search PubMed for `immersive_reality surgical_skill` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_c87d90083fe0a498"`

---

### 207. New heart surgery helps severe nonobstructive HCM patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_d593fde10ea86fde` |
| **Stage** | Phase 2 |
| **Published** | 2026-11-16 (41d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43038431/) |
| **Suggested `factor.slug`** | `transapical_beating_heart_septal_myectomy` |
| **Suggested `outcome.slug`** | `symptomatic_nonobstructive_hypertrophic_cardiomyopathy` |

**Summary.** Transapical beating-heart septal myectomy improved symptoms in patients with drug-resistant nonobstructive hypertrophic cardiomyopathy. The procedure was safe and effective in this initial clinical experience.

**Why it matters.** If you have severe HCM and medications aren't helping, a new surgery may offer relief.

**Seed direction.** Search PubMed for `transapical_beating_heart_septal_myectomy symptomatic_nonobstructive_hypertrophic_cardiomyopathy` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_d593fde10ea86fde"`

---

### 208. New imaging method links heart plaque risk to tissue structure

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c3717fb1a286b189` |
| **Stage** | Preclinical |
| **Published** | 2026-11-17 (40d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43043987/) |
| **Suggested `factor.slug`** | `polarimetric_imaging` |
| **Suggested `outcome.slug`** | `coronary_events` |

**Summary.** A new imaging technique shows that high-risk coronary plaques seen on CT scans have specific tissue structures and lipid buildup. This helps explain why some plaques are more likely to cause heart attacks.

**Why it matters.** Understanding plaque structure may help identify patients at higher risk for heart attacks earlier.

**Seed direction.** Search PubMed for `polarimetric_imaging coronary_events` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_c3717fb1a286b189"`

---

### 209. His bundle pacing improves heart function and blood flow

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e18756e7716191f8` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-18 (39d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43046970/) |
| **Suggested `factor.slug`** | `his_bundle_pacing` |
| **Suggested `outcome.slug`** | `myocardial_perfusion` |

**Summary.** Patients with His bundle pacing showed better heart function and blood flow compared to traditional pacing methods. The study included 104 patients over short and long terms.

**Why it matters.** If you have a pacemaker, ask your doctor about His bundle pacing for better heart health.

**Seed direction.** Search PubMed for `his_bundle_pacing myocardial_perfusion` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_e18756e7716191f8"`

---

### 210. New treatment improves heart function in pulmonary hypertension

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e397d9b16f81be99` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-23 (34d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43071796/) |
| **Suggested `factor.slug`** | `sotatercept` |
| **Suggested `outcome.slug`** | `right_ventricular_function` |

**Summary.** In a study of 28 patients, a new therapy improved right heart function without reducing lung pressure. The treatment helped the heart pump more efficiently, even without easing lung blood flow.

**Why it matters.** People with pulmonary hypertension may see better heart function and symptom relief with this treatment.

**Seed direction.** Search PubMed for `sotatercept right_ventricular_function` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_e397d9b16f81be99"`

---

### 211. New system identifies heart rhythm triggers during normal rhythm

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_d6f5660d77c06371` |
| **Stage** | Phase 1 |
| **Published** | 2026-11-23 (34d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43070192/) |
| **Suggested `factor.slug`** | `tau20_retromapping_system` |
| **Suggested `outcome.slug`** | `atrial_fibrillation` |

**Summary.** A new mapping system successfully identified ectopy-triggering ganglionated plexuses in the left atrium during sinus rhythm. This approach may help guide ablation for atrial fibrillation patients who don't respond to pulmonary vein isolation.

**Why it matters.** Patients with persistent AF may benefit from targeted ablation of non-pulmonary vein triggers identified during normal heart rhythm.

**Seed direction.** Search PubMed for `tau20_retromapping_system atrial_fibrillation` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_d6f5660d77c06371"`

---

### 212. LVAD heart pump weaning linked to long-term recovery in heart failure patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f5352f21a04bb10c` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-24 (33d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43074161/) |
| **Suggested `factor.slug`** | `lvad_weaning` |
| **Suggested `outcome.slug`** | `myocardial_recovery` |

**Summary.** Patients with advanced heart failure who had their left ventricular assist device (LVAD) removed showed sustained heart function improvement. Long-term follow-up confirmed lasting recovery in carefully selected individuals.

**Why it matters.** Some heart failure patients may recover enough to safely remove their heart pump—talk to your doctor about eligibility.

**Seed direction.** Search PubMed for `lvad_weaning myocardial_recovery` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_f5352f21a04bb10c"`

---

### 213. Noninvasive heart scan guides stent placement with high accuracy

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_ca614ff7f241e199` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-02 (25d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43122377/) |
| **Suggested `factor.slug`** | `ccta` |
| **Suggested `outcome.slug`** | `stent_expansion` |

**Summary.** CCTA scans matched OCT-guided stent sizing in real-world patients with chronic coronary syndrome. The noninvasive method accurately predicted stent expansion after placement.

**Why it matters.** This means heart procedures may soon rely less on invasive imaging, reducing patient risk and recovery time.

**Seed direction.** Search PubMed for `ccta stent_expansion` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_ca614ff7f241e199"`

---

### 214. Preoperative protein levels predict heart rhythm risk after repair

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_64be49d1e7dccf42` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-04 (23d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43134127/) |
| **Suggested `factor.slug`** | `calcium_handling_proteins` |
| **Suggested `outcome.slug`** | `junctional_ectopic_tachycardia` |

**Summary.** In infants with Tetralogy of Fallot, preoperative levels of calcium-handling proteins and specific ECG patterns predicted postoperative junctional ectopic tachycardia. The study included 37 infants and identified measurable biomarkers before surgery.

**Why it matters.** Doctors may use blood tests and ECGs before surgery to identify babies at higher risk for dangerous heart rhythms.

**Seed direction.** Search PubMed for `calcium_handling_proteins junctional_ectopic_tachycardia` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_64be49d1e7dccf42"`

---

### 215. New ablation technique reduces AF recurrence in persistent cases

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_82dde90d4b93f344` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-08 (19d ago) |
| **Strength** | 85% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2853389) |
| **Suggested `factor.slug`** | `pulsed_field_ablation_with_posterior_wall_isolation` |
| **Suggested `outcome.slug`** | `atrial_tachyarrhythmia_recurrence` |

**Summary.** Adding posterior wall isolation to pulsed field ablation lowered atrial tachyarrhythmia recurrence in patients with persistent atrial fibrillation. The study found a significant reduction in recurrence rates compared to pulsed field ablation alone.

**Why it matters.** If you have persistent atrial fibrillation, this may offer a more effective treatment option with fewer side effects.

**Seed direction.** Search PubMed for `pulsed_field_ablation_with_posterior_wall_isolation atrial_tachyarrhythmia_recurrence` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_82dde90d4b93f344"`

---

### 216. HIV patients show hidden heart vessel damage despite treatment

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_5661122da8a77c5f` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-10 (17d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43164095/) |
| **Suggested `factor.slug`** | `hiv` |
| **Suggested `outcome.slug`** | `coronary_endothelial_dysfunction` |

**Summary.** People with HIV on effective treatment still have impaired coronary blood vessel function. This damage is linked to early signs of heart tissue changes.

**Why it matters.** Even with controlled HIV, regular heart checks may be needed to catch early damage.

**Seed direction.** Search PubMed for `hiv coronary_endothelial_dysfunction` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_5661122da8a77c5f"`

---

### 217. New test may predict heart risk in angina patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_441b093fda4dfb6a` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-16 (11d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43196194/) |
| **Suggested `factor.slug`** | `acetylcholine_testing` |
| **Suggested `outcome.slug`** | `coronary_microvascular_dysfunction` |

**Summary.** Measuring blood flow changes during acetylcholine testing helps identify heart disease in patients with chest pain but no blocked arteries. This approach offers better prediction of future heart events than symptoms alone.

**Why it matters.** If you have chest pain without blocked arteries, this test could help your doctor assess your heart risk more accurately.

**Seed direction.** Search PubMed for `acetylcholine_testing coronary_microvascular_dysfunction` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_441b093fda4dfb6a"`

---

### 218. Blocking SDF-1/CXCR4 may reduce AF in heart failure patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_bf86517ee2e31e8f` |
| **Stage** | Preclinical |
| **Published** | 2026-12-21 (6d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43222523/) |
| **Suggested `factor.slug`** | `sdf1_cxcr4_signaling` |
| **Suggested `outcome.slug`** | `atrial_fibrillation` |

**Summary.** Researchers found that SDF-1/CXCR4 signaling contributes to atrial fibrillation in heart failure patients with preserved ejection fraction. This pathway may be a new target for treating irregular heartbeats in this group.

**Why it matters.** People with heart failure and normal pumping ability may benefit from future treatments targeting this pathway to reduce stroke risk from irregular heart rhythms.

**Seed direction.** Search PubMed for `sdf1_cxcr4_signaling atrial_fibrillation` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_bf86517ee2e31e8f"`

---

### 219. Passive heart monitoring at home shows high adherence

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e5d7edb4e1ef8ce4` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-21 (6d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43222548/) |
| **Suggested `factor.slug`** | `passive_bed_based_ballistocardiograph` |
| **Suggested `outcome.slug`** | `remote_patient_monitoring_adherence` |

**Summary.** In a study of 114 heart failure patients, 100 completed six months of remote monitoring using a bed-based sensor. The system required no daily patient action and maintained high data collection rates.

**Why it matters.** This passive monitoring method could help heart failure patients stay on track without daily effort, improving long-term care.

**Seed direction.** Search PubMed for `passive_bed_based_ballistocardiograph remote_patient_monitoring_adherence` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_e5d7edb4e1ef8ce4"`

---

### 220. New oral drug reduces heart risk in mid-stage trial

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_8600368f0eda3e39` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-22 (5d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/bioage-meets-cardio-endpoint-but-stock-falls-incyte-skin-data-are-uneven/) |
| **Suggested `factor.slug`** | `nlrp3_inhibitor` |
| **Suggested `outcome.slug`** | `cardiovascular_events` |

**Summary.** A Phase 2 trial showed the drug significantly reduced cardiovascular events. The study met its primary endpoint.

**Why it matters.** This suggests a promising new option for lowering heart disease risk, potentially benefiting millions.

**Seed direction.** Search PubMed for `nlrp3_inhibitor cardiovascular_events` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_8600368f0eda3e39"`

---

### 221. New heart pump device helps patients in shock

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_4325018cc5d9d9d5` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-23 (4d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43230696/) |
| **Suggested `factor.slug`** | `elevate_lvad` |
| **Suggested `outcome.slug`** | `cardiogenic_shock` |

**Summary.** The Elevate percutaneous left ventricular assist device was used for the first time in a patient with cardiogenic shock. The device stabilized heart function within hours of implantation.

**Why it matters.** This device may offer a lifeline for people with severe heart failure who don't respond to standard treatments.

**Seed direction.** Search PubMed for `elevate_lvad cardiogenic_shock` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_4325018cc5d9d9d5"`

---

### 222. Early-career doctors safely help in heart valve surgery teams

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_93ee450ed116d58b` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-24 (3d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43237126/) |
| **Suggested `factor.slug`** | `early_career_operator_involvement` |
| **Suggested `outcome.slug`** | `tavr_complication_rate` |

**Summary.** In a study of transcatheter aortic valve replacement, teams including early-career operators had similar outcomes to experienced teams. The approach was safe and effective, with no significant increase in complications.

**Why it matters.** This supports training new doctors in complex heart procedures under expert supervision.

**Seed direction.** Search PubMed for `early_career_operator_involvement tavr_complication_rate` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_93ee450ed116d58b"`

---

### 223. New MRI measure predicts heart attack recovery better than old one

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b0982ed5832f052e` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-24 (3d ago) |
| **Strength** | 85% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43237121/) |
| **Suggested `factor.slug`** | `epicardial_surface_area` |
| **Suggested `outcome.slug`** | `postinfarct_composite_outcome` |

**Summary.** A new MRI-based measurement called EpiSA was linked to worse outcomes in heart attack patients. Those with EpiSA ≥6% of the left ventricle had higher risk of major cardiac events.

**Why it matters.** This test may help doctors predict heart attack recovery more accurately and guide treatment decisions.

**Seed direction.** Search PubMed for `epicardial_surface_area postinfarct_composite_outcome` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_b0982ed5832f052e"`

---


## Metabolic  ·  31 candidates
### 224. First gene therapy approved for children with Sanfilippo syndrome

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f1c1f2dc90e24b4d` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-08 (80d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-gene-therapy-pediatric-patients-sanfilippo-syndrome-type) |
| **Suggested `factor.slug`** | `gene_therapy` |
| **Suggested `outcome.slug`** | `sanfilippo_syndrome_type_a` |

**Summary.** The FDA has approved the first gene therapy for children with Sanfilippo syndrome type A, a rare inherited metabolic disorder. This treatment offers a new option for a condition that previously had no approved therapy.

**Why it matters.** Families of children with this rare disease now have access to a treatment that may slow progression and improve quality of life.

**Seed direction.** Search PubMed for `gene_therapy sanfilippo_syndrome_type_a` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_f1c1f2dc90e24b4d"`

---

### 225. New once-weekly insulin approved for kids with type 2 diabetes

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_1c2a4463c14f3bb3` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-24 (64d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/news-events-human-drugs/fda-approves-first-once-weekly-insulin-type-2-diabetes-mellitus-pediatric-patients) |
| **Suggested `factor.slug`** | `once_weekly_insulin` |
| **Suggested `outcome.slug`** | `type_2_diabetes` |

**Summary.** The FDA has approved the first once-weekly insulin for children and teens with type 2 diabetes. This is the first such treatment specifically approved for this age group.

**Why it matters.** Kids with type 2 diabetes now have a less frequent insulin option that may improve treatment adherence.

**Seed direction.** Search PubMed for `once_weekly_insulin type_2_diabetes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_1c2a4463c14f3bb3"`

---

### 226. First wearable device to continuously track ketones in diabetes

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_cb73288d61fec98a` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-03 (54d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2855345) |
| **Suggested `factor.slug`** | `continuous_ketone_monitor` |
| **Suggested `outcome.slug`** | `diabetic_ketoacidosis` |

**Summary.** The FDA has approved the first wearable device that continuously monitors ketone levels in people with type 1 diabetes. This allows real-time tracking to help prevent diabetic ketoacidosis.

**Why it matters.** People with type 1 diabetes can now monitor ketones continuously to reduce the risk of dangerous ketoacidosis.

**Seed direction.** Search PubMed for `continuous_ketone_monitor diabetic_ketoacidosis` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_cb73288d61fec98a"`

---

### 227. FDA approves new drug for sickle cell disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_2eccb20ed1f46876` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-10 (47d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/cancer-approvals/fda-approves-voxelotor-sickle-cell-disease) |
| **Suggested `factor.slug`** | `voxelotor` |
| **Suggested `outcome.slug`** | `sickle_cell_disease` |

**Summary.** The FDA has approved a new treatment for sickle cell disease. It reduces hemoglobin damage and may lower the need for blood transfusions.

**Why it matters.** People with sickle cell disease now have a new treatment option that may reduce symptoms and complications.

**Seed direction.** Search PubMed for `voxelotor sickle_cell_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_2eccb20ed1f46876"`

---

### 228. WHO Releases First Global Guidelines for Childhood Obesity

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b27a74f510f3aa63` |
| **Stage** | Guideline |
| **Published** | 2026-11-17 (40d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2855963) |
| **Suggested `factor.slug`** | `lifestyle_interventions` |
| **Suggested `outcome.slug`** | `childhood_obesity` |

**Summary.** The World Health Organization has published its first comprehensive guidelines for managing obesity in children and adolescents. The guidelines provide evidence-based recommendations for healthcare providers worldwide.

**Why it matters.** Parents and caregivers should know these guidelines offer clear, science-backed steps to support healthy weight in kids.

**Seed direction.** Search PubMed for `lifestyle_interventions childhood_obesity` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_b27a74f510f3aa63"`

---

### 229. New drug approved for brain symptoms of rare genetic disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a6bd5a33397900b5` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-19 (38d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/sanofis-infilbray-wins-first-approval-for-neurological-symptoms-of-gaucher/) |
| **Suggested `factor.slug`** | `infilbray` |
| **Suggested `outcome.slug`** | `gaucher_neurological_symptoms` |

**Summary.** Sanofi's Infilbray is the first drug approved in the U.S. to treat neurological symptoms of Gaucher disease. It crosses the blood-brain barrier to target the underlying cause.

**Why it matters.** People with this rare genetic disorder now have a treatment option for brain-related symptoms for the first time.

**Seed direction.** Search PubMed for `infilbray gaucher_neurological_symptoms` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_a6bd5a33397900b5"`

---

### 230. New drug approved for neurological symptoms of rare disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e8a5c33dbb40f9f5` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-20 (37d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-drug-treat-neurological-symptoms-type-3-gaucher-disease) |
| **Suggested `factor.slug`** | `venglustat` |
| **Suggested `outcome.slug`** | `neurological_symptoms_of_type_3_gaucher_disease` |

**Summary.** The FDA has approved venglustat for adults and children weighing at least 15 kg with Type 3 Gaucher disease. It is the first treatment approved specifically for the neurological symptoms of this condition.

**Why it matters.** People with Type 3 Gaucher disease now have their first approved treatment for brain-related symptoms.

**Seed direction.** Search PubMed for `venglustat neurological_symptoms_of_type_3_gaucher_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_e8a5c33dbb40f9f5"`

---

### 231. New drug shown to help children with rare brain disease live longer

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_6a738b763f3f1fd6` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-20 (37d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-drug-shown-help-patients-infantile-onset-niemann-pick-disease-type-c-live-longer) |
| **Suggested `factor.slug`** | `lembaz` |
| **Suggested `outcome.slug`** | `survival` |

**Summary.** Lembaz injection is the first treatment approved to extend life in infants with Niemann-Pick disease type C. It is the first drug shown to improve survival in this severe condition.

**Why it matters.** Families of children with this rare, fatal disease now have a treatment that can help them live longer.

**Seed direction.** Search PubMed for `lembaz survival` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_6a738b763f3f1fd6"`

---

### 232. New obesity drug shows better weight loss than Zepbound

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_1cf184c3aae51cb7` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-07 (20d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/12/07/biotech-news-lilly-triple-g-drug-beats-zepbound-head-to-head/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `retatrutide` |
| **Suggested `outcome.slug`** | `weight_loss` |

**Summary.** In a head-to-head trial, the drug retatrutide led to greater weight loss than Zepbound. Specific results were not provided in the summary.

**Why it matters.** People considering weight-loss drugs should know new options may offer better results than current treatments.

**Seed direction.** Search PubMed for `retatrutide weight_loss` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_1cf184c3aae51cb7"`

---

### 233. New type 2 diabetes care guidelines released

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b4ac0a448f8010aa` |
| **Stage** | Guideline |
| **Published** | 2026-12-08 (19d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2856884) |
| **Suggested `factor.slug`** | `personalized_treatment_approach` |
| **Suggested `outcome.slug`** | `type_2_diabetes_outcomes` |

**Summary.** The ADA and EASD updated their joint guidelines for type 2 diabetes care. The new guidance emphasizes personalized treatment and early use of certain medications.

**Why it matters.** People with type 2 diabetes should talk to their doctor about updated care options that may improve long-term outcomes.

**Seed direction.** Search PubMed for `personalized_treatment_approach type_2_diabetes_outcomes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_b4ac0a448f8010aa"`

---

### 234. FDA approves first treatment for rare metabolic disorder

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_9b32fcad8788cb2e` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-12 (15d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-treatment-primary-pyruvate-dehydrogenase-complex-deficiency) |
| **Suggested `factor.slug`** | `sodium_dichloroacetate` |
| **Suggested `outcome.slug`** | `primary_pyruvate_dehydrogenase_complex_deficiency` |

**Summary.** The FDA has approved sodium dichloroacetate for treating primary pyruvate dehydrogenase complex deficiency, a rare and life-threatening condition. This is the first therapy approved specifically for this disease.

**Why it matters.** People with this rare metabolic disorder now have their first approved treatment option.

**Seed direction.** Search PubMed for `sodium_dichloroacetate primary_pyruvate_dehydrogenase_complex_deficiency` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_9b32fcad8788cb2e"`

---

### 235. CRISPR therapy stops severe pain in sickle cell patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_5ae9ba7f028d2a6c` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-12 (15d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/12/12/beam-therapeutics-crispr-therapy-sickle-cell-disease/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `crispr_gene_editing` |
| **Suggested `outcome.slug`** | `sickle_cell_disease_pain_episodes` |

**Summary.** A one-time CRISPR-based treatment eliminated severe pain episodes in people with sickle cell disease in a key study. Results showed sustained improvement in symptoms.

**Why it matters.** This therapy offers hope for a lasting treatment that could free patients from recurring, debilitating pain.

**Seed direction.** Search PubMed for `crispr_gene_editing sickle_cell_disease_pain_episodes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_5ae9ba7f028d2a6c"`

---

### 236. New combo treatment approved for teens with Pompe disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_1bfd55577e2d1754` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-13 (14d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/news-events-human-drugs/fda-expands-approvals-two-treatments-used-together-adolescents-late-onset-pompe-disease) |
| **Suggested `factor.slug`** | `cipaglucosidase_alfa_atga_miglustat` |
| **Suggested `outcome.slug`** | `late_onset_pompe_disease` |

**Summary.** The FDA has approved a combination of two treatments for adolescents 12 and older with late-onset Pompe disease. The approval expands access to a therapy that helps manage this rare metabolic disorder.

**Why it matters.** Teens with late-onset Pompe disease now have a new treatment option approved by the FDA.

**Seed direction.** Search PubMed for `cipaglucosidase_alfa_atga_miglustat late_onset_pompe_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_1bfd55577e2d1754"`

---

### 237. New oral diabetes drug approved by FDA

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_8579d224b8574a40` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-13 (14d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/news-events-human-drugs/fda-approves-new-oral-glp-1-treatment-type-2-diabetes-mellitus) |
| **Suggested `factor.slug`** | `oral_glp1` |
| **Suggested `outcome.slug`** | `type_2_diabetes` |

**Summary.** The FDA has approved a new oral GLP-1 treatment for type 2 diabetes. It offers a pill option for patients who previously needed injections.

**Why it matters.** This new pill may make managing type 2 diabetes easier for millions who prefer not to inject.

**Seed direction.** Search PubMed for `oral_glp1 type_2_diabetes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_8579d224b8574a40"`

---

### 238. New GLP-1 pill approved for Type 2 diabetes

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_853609a3fd968756` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-14 (13d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/12/14/biotech-news-eli-lilly-glp-1-pill-wins-another-fda-approval/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `glp-1_pill` |
| **Suggested `outcome.slug`** | `type_2_diabetes` |

**Summary.** The FDA has approved a new oral GLP-1 pill for treating Type 2 diabetes. This approval expands access to a drug previously used for obesity.

**Why it matters.** People with Type 2 diabetes now have a new oral medication option that may help control blood sugar and weight.

**Seed direction.** Search PubMed for `glp-1_pill type_2_diabetes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_853609a3fd968756"`

---

### 239. Over 1 million Medicare patients received weight-loss drugs

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_7b52956ab9177a16` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-15 (12d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/more-than-1-million-medicare-users-got-glp-1s-under-us-weight-loss-access-program/) |
| **Suggested `factor.slug`** | `glp_1_weight_loss_drugs` |
| **Suggested `outcome.slug`** | `obesity_management` |

**Summary.** More than 1.1 million Medicare beneficiaries received prescriptions for weight-loss drugs in the first five months of a new federal program. The program provides access to medications from Eli Lilly and Novo Nordisk.

**Why it matters.** This program expands access to weight-loss treatments for millions of older adults, potentially improving long-term health outcomes.

**Seed direction.** Search PubMed for `glp_1_weight_loss_drugs obesity_management` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_7b52956ab9177a16"`

---

### 240. New weight loss drug approved with novel mechanism

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_26eba86a4eda43d9` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-17 (10d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/novo-wins-approval-for-cagrisema-first-in-new-class-of-weight-loss-drugs/) |
| **Suggested `factor.slug`** | `cagrisema` |
| **Suggested `outcome.slug`** | `weight_loss` |

**Summary.** The FDA has approved CagriSema, a new weight loss drug that works through a different mechanism than existing treatments. It will be sold under the brand name Glemway.

**Why it matters.** This approval offers a new option for people seeking medication-assisted weight management with a different approach.

**Seed direction.** Search PubMed for `cagrisema weight_loss` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_26eba86a4eda43d9"`

---

### 241. FDA approves new obesity drug targeting amylin hormone

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_5a65f26e653899e2` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-17 (10d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/12/17/fda-approves-cagrisema-weight-loss-treatment-glemway/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `amylin_targeting_treatment` |
| **Suggested `outcome.slug`** | `obesity_weight_loss` |

**Summary.** The FDA has approved a new weight loss treatment from Novo Nordisk that targets the amylin hormone. It is the first approved drug for obesity to use this mechanism.

**Why it matters.** This approval offers a new option for people managing obesity, with a mechanism distinct from existing treatments.

**Seed direction.** Search PubMed for `amylin_targeting_treatment obesity_weight_loss` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_5a65f26e653899e2"`

---

### 242. New injectable drug helps adults lose and keep weight off

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_2ecd823cd90ce406` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-18 (9d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/news-events-human-drugs/fda-approves-new-fixed-dose-combination-therapy-weight-reduction-and-long-term-maintenance) |
| **Suggested `factor.slug`** | `glemway` |
| **Suggested `outcome.slug`** | `weight_reduction` |

**Summary.** The FDA has approved a new fixed-dose injection for weight reduction and long-term maintenance in adults with obesity or overweight with related health conditions. It combines two drugs shown to help patients lose significant weight over time.

**Why it matters.** If you have obesity or overweight with a related health issue, talk to your doctor about this new option for lasting weight management.

**Seed direction.** Search PubMed for `glemway weight_reduction` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_2ecd823cd90ce406"`

---

### 243. New Novo Nordisk obesity drug gets U.S. approval

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_6b8077e3b227db2b` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-18 (9d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/pharmalot/2026/12/18/novo-new-obesity-pill-approved-340b-program-changes/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `novonordisk_obesity_drug` |
| **Suggested `outcome.slug`** | `obesity` |

**Summary.** A new weight-loss treatment from Novo Nordisk has received U.S. approval. The drug is intended to help people manage obesity.

**Why it matters.** This approval offers a new option for people seeking medical treatment for obesity.

**Seed direction.** Search PubMed for `novonordisk_obesity_drug obesity` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_6b8077e3b227db2b"`

---

### 244. New treatment reduces severe itching in rare liver disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a7242dab7528178a` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-12 (76d ago) |
| **Strength** | 90% |
| **Source** | [Endpoints News](https://endpoints.news/mirum-succeeds-in-rare-liver-disease-trial-first-tracks-delivers-in-celiac/) |
| **Suggested `factor.slug`** | `ileal_bile_acid_transporter_inhibitor` |
| **Suggested `outcome.slug`** | `cholestatic_pruritus` |

**Summary.** A new drug significantly reduced cholestatic pruritus in patients with rare liver diseases, including biliary atresia. The results were compared to placebo in a late-stage trial.

**Why it matters.** People with rare liver diseases may find relief from debilitating itching, improving their quality of life.

**Seed direction.** Search PubMed for `ileal_bile_acid_transporter_inhibitor cholestatic_pruritus` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_a7242dab7528178a"`

---

### 245. New base-edited therapy shows promise for sickle cell disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_5ed2f100928811c9` |
| **Stage** | Phase 2 |
| **Published** | 2026-11-10 (47d ago) |
| **Strength** | 90% |
| **Source** | [Endpoints News](https://endpoints.news/beam-says-base-edited-sickle-cell-therapy-succeeds-in-phase-1-2-study/) |
| **Suggested `factor.slug`** | `base_edited_therapy` |
| **Suggested `outcome.slug`** | `sickle_cell_disease` |

**Summary.** In a Phase 1/2 trial, a base-edited therapy reduced sickle cell disease symptoms in participants. Results suggest a potential third one-time treatment option may be available soon.

**Why it matters.** People with sickle cell disease may soon have access to another one-time treatment option that could reduce symptoms.

**Seed direction.** Search PubMed for `base_edited_therapy sickle_cell_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_5ed2f100928811c9"`

---

### 246. New standard for diagnosing iron deficiency aims to reduce missed cases

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_eec1cf49dafb5e0f` |
| **Stage** | Guideline |
| **Published** | 2026-11-17 (40d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2855968) |
| **Suggested `factor.slug`** | `ferritin_threshold_standardization` |
| **Suggested `outcome.slug`** | `iron_deficiency_diagnosis` |

**Summary.** The American Society of Hematology updated guidelines to standardize ferritin thresholds across patient groups, improving diagnosis accuracy. This change aims to reduce missed cases of iron deficiency.

**Why it matters.** If you have fatigue or anemia, ask your doctor if iron deficiency was ruled out using the new standard.

**Seed direction.** Search PubMed for `ferritin_threshold_standardization iron_deficiency_diagnosis` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_eec1cf49dafb5e0f"`

---

### 247. Normal-weight people can still have fatty liver disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_4512c806b7883e49` |
| **Stage** | Guideline |
| **Published** | 2026-11-17 (40d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854675) |
| **Suggested `factor.slug`** | `body_mass_index` |
| **Suggested `outcome.slug`** | `masld` |

**Summary.** A new study shows that some people with normal BMI still develop metabolic dysfunction–associated steatotic liver disease. This challenges the idea that only overweight individuals are at risk.

**Why it matters.** If you have normal weight but symptoms, talk to your doctor about liver health.

**Seed direction.** Search PubMed for `body_mass_index masld` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_4512c806b7883e49"`

---

### 248. New gene editing therapy shows early promise for rare liver disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_de670b9a6d2b380d` |
| **Stage** | Phase 2 |
| **Published** | 2026-10-13 (75d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/beam-proves-it-can-correct-mutation-pfizer-to-collaborate-with-enodia/) |
| **Suggested `factor.slug`** | `base_editing_therapy` |
| **Suggested `outcome.slug`** | `glycogen_storage_disease_type_ia` |

**Summary.** Beam Therapeutics shared initial data from a Phase 1/2 trial of a base editing therapy for glycogen storage disease type Ia. The therapy successfully corrected the underlying genetic mutation in patients.

**Why it matters.** This approach could offer a long-term treatment for a rare, severe liver condition caused by a single gene defect.

**Seed direction.** Search PubMed for `base_editing_therapy glycogen_storage_disease_type_ia` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_de670b9a6d2b380d"`

---

### 249. New study confirms drug works safely for all frailty levels

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_6b90467f56625e64` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-27 (61d ago) |
| **Strength** | 85% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854954) |
| **Suggested `factor.slug`** | `semaglutide` |
| **Suggested `outcome.slug`** | `frailty` |

**Summary.** A study in JAMA Cardiology found the drug worked safely and effectively in people with varying levels of frailty. Benefits were seen regardless of frailty status.

**Why it matters.** People of all fitness levels may benefit from this treatment, so discuss options with your doctor.

**Seed direction.** Search PubMed for `semaglutide frailty` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_6b90467f56625e64"`

---

### 250. Ketogenic diet may improve liver health in people with fatty liver

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_fa664b59238a5501` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-27 (61d ago) |
| **Strength** | 85% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854949) |
| **Suggested `factor.slug`** | `ketogenic_diet` |
| **Suggested `outcome.slug`** | `liver_health` |

**Summary.** A clinical trial found that a very low-carbohydrate ketogenic diet improved liver health more than a Mediterranean or plant-forward diet. After 10% weight loss, liver fat decreased significantly with the ketogenic diet.

**Why it matters.** If you have fatty liver, a low-carb diet may help improve your liver health more than other diets.

**Seed direction.** Search PubMed for `ketogenic_diet liver_health` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_fa664b59238a5501"`

---

### 251. New drug shows promise in treating fatty liver disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_2db94da07b3bb76f` |
| **Stage** | Phase 2 |
| **Published** | 2026-11-05 (52d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/aasld26-merck-unwraps-mash-biopsy-data-for-drug-it-got-from-south-koreas-hanmi/) |
| **Suggested `factor.slug`** | `glp1_glucagon_agonist` |
| **Suggested `outcome.slug`** | `mash` |

**Summary.** Merck's dual GLP-1/glucagon agonist met its primary endpoint in a mid-stage trial for MASH. Biopsy data showed significant improvement in liver health.

**Why it matters.** People with fatty liver disease may benefit from a new treatment option in the near future.

**Seed direction.** Search PubMed for `glp1_glucagon_agonist mash` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_2db94da07b3bb76f"`

---

### 252. New weekly insulin approved for type 2 diabetes

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_e7640fb6c75a7e02` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-10 (47d ago) |
| **Strength** | 85% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2855642) |
| **Suggested `factor.slug`** | `weekly_basal_insulin` |
| **Suggested `outcome.slug`** | `type_2_diabetes` |

**Summary.** The FDA has approved a new once-weekly basal insulin for adults with type 2 diabetes. It offers another option for managing blood sugar with less frequent injections.

**Why it matters.** People with type 2 diabetes now have a new, less frequent insulin option to help control blood sugar levels.

**Seed direction.** Search PubMed for `weekly_basal_insulin type_2_diabetes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_e7640fb6c75a7e02"`

---

### 253. New obesity diagnosis method could reclassify millions

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_d8e51e148800a3b1` |
| **Stage** | Guideline |
| **Published** | 2026-11-11 (46d ago) |
| **Strength** | 85% |
| **Source** | [STAT News](https://www.statnews.com/2026/11/11/obesity-diagnosis-bmi-lancet-commission-proposal-impact/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `bmi_alternative` |
| **Suggested `outcome.slug`** | `obesity_diagnosis` |

**Summary.** A proposed alternative to BMI could change obesity diagnoses for millions. The new approach aims to improve accuracy in identifying obesity.

**Why it matters.** This could lead to better, more personalized care for people currently misclassified by BMI.

**Seed direction.** Search PubMed for `bmi_alternative obesity_diagnosis` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_d8e51e148800a3b1"`

---

### 254. Bone health: 600 METs-min/week of walking/jogging, plus falls risk assessment.

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_7878d119f83dc7e0` |
| **Stage** | Guideline |
| **Published** | 2026-09-10 (108d ago) |
| **Strength** | 80% |
| **Source** | [BMJ](https://www.bmj.com/content/394/bmj-2026-100561/rr) |
| **Suggested `factor.slug`** | `walking_jogging` |
| **Suggested `outcome.slug`** | `bone_density` |

**Summary.** Aim for 600 METs-min/week of brisk walking or jogging to boost bone density. Assess falls risk alongside exercise to prevent fractures.

**Why it matters.** To protect your bones, do 600 METs-min/week of walking/jogging and talk to your doctor about fall prevention.

**Seed direction.** Search PubMed for `walking_jogging bone_density` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_7878d119f83dc7e0"`

---


## Neuro & Mental Health  ·  36 candidates
### 255. FDA Approves New ADHD Medication

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_33b0fdb6f0ab7d0b` |
| **Stage** | Approved / Label |
| **Published** | 2026-09-08 (110d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2853045) |
| **Suggested `factor.slug`** | `new_adhd_medication` |
| **Suggested `outcome.slug`** | `adhd` |

**Summary.** The FDA approved a new medication for ADHD treatment. This provides an additional option for patients who may not respond to existing therapies.

**Why it matters.** Patients with ADHD should discuss this new treatment option with their healthcare provider to determine if it's appropriate for their needs.

**Seed direction.** Search PubMed for `new_adhd_medication adhd` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_33b0fdb6f0ab7d0b"`

---

### 256. FDA approves first drug for Alexander disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_4d237501fc6e4ed3` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-08 (80d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-drug-treat-alexander-disease) |
| **Suggested `factor.slug`** | `zanvastro` |
| **Suggested `outcome.slug`** | `alexander_disease` |

**Summary.** The FDA has approved a new injection for treating Alexander disease in both children and adults. This is the first approved treatment for this rare neurological condition.

**Why it matters.** People with Alexander disease now have their first approved treatment option, offering new hope for managing the disease.

**Seed direction.** Search PubMed for `zanvastro alexander_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_4d237501fc6e4ed3"`

---

### 257. New blood tests can detect Alzheimer’s in adults as young as 40

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a6f0598da597fa67` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-13 (75d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854427) |
| **Suggested `factor.slug`** | `alzheimers_blood_test` |
| **Suggested `outcome.slug`** | `alzheimers_disease` |

**Summary.** The FDA has approved two blood tests to help detect Alzheimer’s disease in adults with cognitive symptoms. One test is approved for use in people as young as 40.

**Why it matters.** If you or a loved one has memory concerns, these tests may help identify Alzheimer’s earlier, enabling timely care and planning.

**Seed direction.** Search PubMed for `alzheimers_blood_test alzheimers_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_a6f0598da597fa67"`

---

### 258. Early, personalized rehab improves stroke recovery

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_68ce87171a47622f` |
| **Stage** | Guideline |
| **Published** | 2026-10-13 (75d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854424) |
| **Suggested `factor.slug`** | `early_rehabilitation` |
| **Suggested `outcome.slug`** | `stroke_recovery` |

**Summary.** New guidelines recommend starting stroke rehab as soon as possible. Care should address physical, cognitive, language, and emotional needs.

**Why it matters.** If you or a loved one has had a stroke, early, tailored rehab can significantly improve recovery.

**Seed direction.** Search PubMed for `early_rehabilitation stroke_recovery` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_68ce87171a47622f"`

---

### 259. New multiple sclerosis treatment reduces relapses by one-third

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_540bc97bc50946c7` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-23 (65d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/10/23/novartis-remibrutinib-multiple-sclerosis-trial-results/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `novartis_ms_treatment` |
| **Suggested `outcome.slug`** | `ms_relapse_rate` |

**Summary.** In a major trial, a new multiple sclerosis treatment cut relapse rates by one-third compared to standard care. The results show significant improvement in managing the disease.

**Why it matters.** People with MS should talk to their doctor about this new option that may help reduce flare-ups.

**Seed direction.** Search PubMed for `novartis_ms_treatment ms_relapse_rate` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_540bc97bc50946c7"`

---

### 260. Asymptomatic carotid stenosis surgery reduces stroke risk

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_5afd5d590347b2fc` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-27 (61d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854200) |
| **Suggested `factor.slug`** | `carotid_endarterectomy` |
| **Suggested `outcome.slug`** | `stroke` |

**Summary.** Carotid endarterectomy plus best medical therapy reduced stroke risk compared to medical therapy alone. The procedure did not improve cognitive outcomes.

**Why it matters.** If you have asymptomatic carotid stenosis, surgery may prevent stroke but won't help memory.

**Seed direction.** Search PubMed for `carotid_endarterectomy stroke` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_5afd5d590347b2fc"`

---

### 261. FDA to decide on gene therapy for Huntington’s by May 1

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_04ca03541b909cff` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-02 (55d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/uniqure-gets-review-date-and-adcomm-inovias-stock-surges-after-approval/) |
| **Suggested `factor.slug`** | `gene_therapy` |
| **Suggested `outcome.slug`** | `huntingtons_disease` |

**Summary.** The FDA has set a review date of May 1 for UniQure’s gene therapy for Huntington’s disease. The decision could lead to the first approved gene therapy for this condition.

**Why it matters.** People with Huntington’s disease may soon have access to a new treatment option if the FDA approves the therapy.

**Seed direction.** Search PubMed for `gene_therapy huntingtons_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_04ca03541b909cff"`

---

### 262. New drug approved to lower stroke risk after mild stroke

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_d82147e4dccfbc1a` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-10 (47d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/bayer-wins-fda-approval-for-stroke-prevention-drug-sunharbo/) |
| **Suggested `factor.slug`** | `asundexian` |
| **Suggested `outcome.slug`** | `stroke` |

**Summary.** The FDA has approved asundexian to reduce the risk of stroke in people who recently had a mild-to-moderate non-cardioembolic ischemic stroke or a high-risk transient ischemic attack.

**Why it matters.** If you've had a recent mild stroke or TIA, talk to your doctor about this new option to help prevent another stroke.

**Seed direction.** Search PubMed for `asundexian stroke` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_d82147e4dccfbc1a"`

---

### 263. FDA approves new siRNA therapy for myasthenia gravis

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_7334072d7adfdc21` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-19 (38d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/regeneron-enters-neurology-field-as-fda-approves-sirna-for-myasthenia-gravis/) |
| **Suggested `factor.slug`** | `cemdisiran` |
| **Suggested `outcome.slug`** | `myasthenia_gravis` |

**Summary.** The FDA has approved cemdisiran, now marketed as Livsayis, for treating myasthenia gravis. It is the second new drug approved for this condition within a week.

**Why it matters.** People with myasthenia gravis now have a new treatment option that targets the root cause of the disease.

**Seed direction.** Search PubMed for `cemdisiran myasthenia_gravis` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_7334072d7adfdc21"`

---

### 264. FDA approves new drug for limb-girdle muscular dystrophy

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_010998cdba0849c8` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-23 (34d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/fda-approves-bridgebio-rare-disease-drug-for-muscular-dystrophy/) |
| **Suggested `factor.slug`** | `bbp-418` |
| **Suggested `outcome.slug`** | `limb_girdle_muscular_dystrophy` |

**Summary.** The FDA has approved BBP-418 to treat patients with limb-girdle muscular dystrophy. This is the first of three expected drugs from BridgeBio Pharma.

**Why it matters.** People with this rare form of muscular dystrophy now have a new treatment option approved by the FDA.

**Seed direction.** Search PubMed for `bbp-418 limb_girdle_muscular_dystrophy` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_010998cdba0849c8"`

---

### 265. FDA approves first treatment for rare muscle disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_fb666164e8aca48f` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-24 (33d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-treatment-limb-girdle-muscular-dystrophy-type-2ir9) |
| **Suggested `factor.slug`** | `treatment_for_lgmd2ir9` |
| **Suggested `outcome.slug`** | `limb_girdle_muscular_dystrophy_type_2ir9` |

**Summary.** The FDA has approved the first treatment for limb-girdle muscular dystrophy type 2I/R9, a rare inherited muscle disorder. It is approved for adults and children weighing at least 30 kg.

**Why it matters.** This is the first approved therapy for a rare form of muscular dystrophy, offering new hope for patients and families affected by the condition.

**Seed direction.** Search PubMed for `treatment_for_lgmd2ir9 limb_girdle_muscular_dystrophy_type_2ir9` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_fb666164e8aca48f"`

---

### 266. New rule allows telehealth prescribing of certain controlled drugs

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_9e7d9e797678c342` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-01 (26d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/dea-permanently-eases-virtual-prescribing-of-controlled-substances/) |
| **Suggested `factor.slug`** | `telehealth_prescribing` |
| **Suggested `outcome.slug`** | `access_to_care` |

**Summary.** The DEA has permanently allowed certain providers to prescribe controlled substances via telehealth without an in-person visit. The change aims to improve access to care for patients in remote or underserved areas.

**Why it matters.** This rule makes it easier to get certain medications for pain or mental health conditions from home.

**Seed direction.** Search PubMed for `telehealth_prescribing access_to_care` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_9e7d9e797678c342"`

---

### 267. New guideline updates stroke treatment options

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a2df7fefc9cb0260` |
| **Stage** | Guideline |
| **Published** | 2026-12-14 (13d ago) |
| **Strength** | 95% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/43186063/) |
| **Suggested `factor.slug`** | `tenecteplase` |
| **Suggested `outcome.slug`** | `stroke_outcome` |

**Summary.** A new guideline recommends a different clot-busting drug as a standard option for acute ischemic stroke. It also extends the time window for treatment in some patients.

**Why it matters.** If you or someone you know has a stroke, knowing the updated treatment window could save time and improve recovery chances.

**Seed direction.** Search PubMed for `tenecteplase stroke_outcome` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_a2df7fefc9cb0260"`

---

### 268. 75% of deceased NFL players had brain disease linked to hits

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f000fad2ba14b397` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-15 (12d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2856879) |
| **Suggested `factor.slug`** | `repeated_head_impacts` |
| **Suggested `outcome.slug`** | `chronic_traumatic_encephalopathy` |

**Summary.** A study of former NFL players who died between 2008 and 2023 found that 75% had chronic traumatic encephalopathy (CTE). This highlights the long-term brain risks of repeated head impacts in football.

**Why it matters.** Players and families should know that repeated head injuries in football may lead to serious brain disease later in life.

**Seed direction.** Search PubMed for `repeated_head_impacts chronic_traumatic_encephalopathy` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_f000fad2ba14b397"`

---

### 269. Hospital delirium tied to faster cognitive decline

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_2596b803246487b6` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-22 (5d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2857199) |
| **Suggested `factor.slug`** | `delirium` |
| **Suggested `outcome.slug`** | `cognitive_decline` |

**Summary.** People who had delirium during hospitalization were at higher risk of developing mild cognitive impairment or dementia. The study found a strong link to faster cognitive decline over time.

**Why it matters.** If you or a loved one has delirium in the hospital, it may increase long-term brain health risks—talk to doctors about prevention.

**Seed direction.** Search PubMed for `delirium cognitive_decline` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_2596b803246487b6"`

---

### 270. Carotid stenting may help memory in stroke-prevention patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_3f96f6232f59b07e` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-27 (61d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854196) |
| **Suggested `factor.slug`** | `carotid_revascularization` |
| **Suggested `outcome.slug`** | `cognitive_outcome` |

**Summary.** In patients with no symptoms but poor blood flow in the brain, carotid stenting or surgery improved cognitive outcomes. The benefit was seen only in those with hemodynamic impairment at baseline.

**Why it matters.** If you have silent carotid stenosis and poor brain blood flow, treatment may help protect memory.

**Seed direction.** Search PubMed for `carotid_revascularization cognitive_outcome` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_3f96f6232f59b07e"`

---

### 271. Revascularization may improve thinking in stroke-prevention patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_4b93278d34ea040a` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-27 (61d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854192) |
| **Suggested `factor.slug`** | `revascularization` |
| **Suggested `outcome.slug`** | `cognitive_outcomes` |

**Summary.** In patients with no symptoms but severe carotid artery narrowing and poor brain blood flow, revascularization improved cognitive outcomes. The benefit was greater in those with worse hemodynamic impairment at baseline.

**Why it matters.** If you have silent carotid stenosis and memory issues, talk to your doctor about revascularization to protect brain function.

**Seed direction.** Search PubMed for `revascularization cognitive_outcomes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_4b93278d34ea040a"`

---

### 272. New epilepsy drug shows significant results in late-stage trial

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_10c5c80e6cfdbbf4` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-01 (26d ago) |
| **Strength** | 90% |
| **Source** | [Endpoints News](https://endpoints.news/lundbeck-scores-phase-3-win-for-epilepsy-drug-from-longboard/) |
| **Suggested `factor.slug`** | `epilepsy_drug` |
| **Suggested `outcome.slug`** | `seizure_control` |

**Summary.** Lundbeck's epilepsy drug, developed from Longboard Pharmaceuticals, met its primary endpoint in a Phase 3 trial. The trial included patients with specific epilepsy conditions.

**Why it matters.** People with epilepsy may benefit from a new treatment option if approved, offering hope for better seizure control.

**Seed direction.** Search PubMed for `epilepsy_drug seizure_control` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_10c5c80e6cfdbbf4"`

---

### 273. New drug reduces seizures in rare childhood epilepsy

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_92788a07dbca6b7e` |
| **Stage** | Phase 1 |
| **Published** | 2026-12-04 (23d ago) |
| **Strength** | 90% |
| **Source** | [STAT News](https://www.statnews.com/2026/12/04/jazz-pharmaceuticals-kcnt1-epilepsy-drug-phase-1-trial-results/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `kcnt1_inhibitor` |
| **Suggested `outcome.slug`** | `epilepsy_seizure_frequency` |

**Summary.** In a small trial, every child with a severe form of epilepsy saw at least a 50% drop in seizure frequency. The drug targets a specific genetic cause of the condition.

**Why it matters.** Families of children with rare epilepsy may find hope in a new treatment showing strong early results.

**Seed direction.** Search PubMed for `kcnt1_inhibitor epilepsy_seizure_frequency` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_92788a07dbca6b7e"`

---

### 274. 988 Lifeline linked to 11% drop in youth suicide deaths, study finds

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_3fbb4c6d2d44e3b8` |
| **Stage** | Approved / Label |
| **Published** | 2026-09-22 (96d ago) |
| **Strength** | 85% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2852956) |
| **Suggested `factor.slug`** | `988_lifeline` |
| **Suggested `outcome.slug`** | `suicide_mortality` |

**Summary.** A study found 11% fewer adolescent and young adult suicide deaths after 988 Lifeline launch. This equals 4,372 fewer deaths than expected.

**Why it matters.** Call or text 988 if you or someone you know is in crisis—this national service is linked to a significant reduction in youth suicides.

**Seed direction.** Search PubMed for `988_lifeline suicide_mortality` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_3fbb4c6d2d44e3b8"`

---

### 275. Optogenetics helps some people see again after retinitis pigmentosa

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_2e6814462d8b83c9` |
| **Stage** | Phase 1 |
| **Published** | 2026-10-07 (81d ago) |
| **Strength** | 85% |
| **Source** | [STAT News](https://www.statnews.com/2026/10/07/optogenetics-restores-some-vision-retinitis-pigmentosa/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `optogenetics` |
| **Suggested `outcome.slug`** | `retinitis_pigmentosa` |

**Summary.** In a small trial, about half of patients regained photosensitivity. The treatment uses light-sensitive proteins to restore some vision.

**Why it matters.** This early research offers hope for people with inherited vision loss, showing that restoring sight may be possible.

**Seed direction.** Search PubMed for `optogenetics retinitis_pigmentosa` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_2e6814462d8b83c9"`

---

### 276. Medications help treat opioid use disorder in primary care

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_26d30b09f68b4c8e` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-14 (74d ago) |
| **Strength** | 85% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/drug-safety-and-availability/prescribe-confidence) |
| **Suggested `factor.slug`** | `medications_for_opioid_use_disorder` |
| **Suggested `outcome.slug`** | `opioid_use_disorder` |

**Summary.** Primary care providers can safely and effectively manage opioid use disorder using approved medications. This approach improves patient outcomes and access to treatment.

**Why it matters.** Talk to your doctor about medication options if you or someone you know is struggling with opioid use.

**Seed direction.** Search PubMed for `medications_for_opioid_use_disorder opioid_use_disorder` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_26d30b09f68b4c8e"`

---

### 277. New injection lowers Alzheimer’s protein in early trial

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_13f75f02cb19bd27` |
| **Stage** | Phase 1 |
| **Published** | 2026-10-14 (74d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/arrowheads-brain-targeting-rna-drug-lowers-alzheimers-protein-in-early-study/) |
| **Suggested `factor.slug`** | `rna_drug` |
| **Suggested `outcome.slug`** | `tau_reduction` |

**Summary.** A subcutaneous injection reduced levels of tau, a protein linked to Alzheimer’s, in an early study. The treatment reached the brain and showed promising results.

**Why it matters.** This approach could lead to new ways to slow Alzheimer’s progression, offering hope for future treatments.

**Seed direction.** Search PubMed for `rna_drug tau_reduction` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_13f75f02cb19bd27"`

---

### 278. New oral drug shows promise for bipolar mania in phase 2 trial

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_0a14c1fb0a9a9545` |
| **Stage** | Phase 2 |
| **Published** | 2026-10-20 (68d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/rapport-says-drug-it-licensed-from-jj-clears-phase-2-bipolar-mania-study/) |
| **Suggested `factor.slug`** | `ampra_receptor_modulator` |
| **Suggested `outcome.slug`** | `bipolar_mania` |

**Summary.** A new oral drug targeting AMPA receptors successfully met its goals in a phase 2 trial for bipolar mania. The results support moving to larger, confirmatory studies next year.

**Why it matters.** This could lead to a new treatment option for people with bipolar mania, potentially offering a different approach than current medications.

**Seed direction.** Search PubMed for `ampra_receptor_modulator bipolar_mania` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_0a14c1fb0a9a9545"`

---

### 279. New weekly injection approved for myasthenia gravis

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a1609727616cb13f` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-16 (41d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/astrazeneca-alexions-mysathenia-gravis-treatment-enters-crowded-market/) |
| **Suggested `factor.slug`** | `gefurulimab` |
| **Suggested `outcome.slug`** | `generalized_myasthenia_gravis` |

**Summary.** Klygefa, a once-weekly injection, is approved for adults with generalized myasthenia gravis who have anti-acetylcholine receptor antibodies. It is self-administered and targets the underlying immune cause of the disease.

**Why it matters.** People with this rare autoimmune condition now have a new treatment option that can be given at home once a week.

**Seed direction.** Search PubMed for `gefurulimab generalized_myasthenia_gravis` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_a1609727616cb13f"`

---

### 280. New depression drug shows significant symptom improvement

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_55d5adf29945efd3` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-16 (41d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/helus-pharma-notches-successful-phase-3-depression-readout/) |
| **Suggested `factor.slug`** | `new_depression_drug` |
| **Suggested `outcome.slug`** | `depression_symptoms` |

**Summary.** A new drug for depression reduced symptoms more than placebo in a Phase 3 trial. Investors expressed concern over the safety profile.

**Why it matters.** This trial offers hope for a new treatment option for people with depression, though safety remains a key consideration.

**Seed direction.** Search PubMed for `new_depression_drug depression_symptoms` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_55d5adf29945efd3"`

---

### 281. New treatment shows strong results in rare nerve disorder

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_31ead1f5b46c8636` |
| **Stage** | Phase 3 |
| **Published** | 2026-12-02 (25d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/argenx-reports-phase-3-empasiprubart-data-in-multifocal-motor-neuropathy/) |
| **Suggested `factor.slug`** | `empasiprubart` |
| **Suggested `outcome.slug`** | `multifocal_motor_neuropathy` |

**Summary.** A Phase 3 trial showed significant improvement in muscle strength for people with multifocal motor neuropathy. The treatment led to meaningful clinical benefits compared to placebo.

**Why it matters.** People with this rare nerve condition may now have a new treatment option that improves movement and quality of life.

**Seed direction.** Search PubMed for `empasiprubart multifocal_motor_neuropathy` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_31ead1f5b46c8636"`

---

### 282. New epilepsy drug cuts seizures by half in early trial

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_082d75b58dcf36b3` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-04 (23d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/jazz-says-epilepsy-drug-achieved-profound-reduction-in-seizures-in-early-study/) |
| **Suggested `factor.slug`** | `new_epilepsy_drug` |
| **Suggested `outcome.slug`** | `seizure_frequency` |

**Summary.** In a small study, a new drug reduced seizure frequency by at least 50% in patients with a rare genetic form of epilepsy. Results came from the first 11 patients tested.

**Why it matters.** People with hard-to-treat epilepsy may benefit from this new treatment option in the future.

**Seed direction.** Search PubMed for `new_epilepsy_drug seizure_frequency` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_082d75b58dcf36b3"`

---

### 283. New drug shows promise in rare neurological disease trial

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_05eaa35b7a311ad1` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-07 (20d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/denali-to-seek-accelerated-approval-for-rare-disease-drug-after-phase-1-2-win/) |
| **Suggested `factor.slug`** | `zafinofusp_alfa` |
| **Suggested `outcome.slug`** | `rare_neurological_disease` |

**Summary.** An experimental drug for a rare neurological disease showed positive results in a small trial. Denali Therapeutics plans to seek accelerated FDA approval based on these findings.

**Why it matters.** People with this rare condition may have access to a new treatment sooner if the FDA approves it.

**Seed direction.** Search PubMed for `zafinofusp_alfa rare_neurological_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_05eaa35b7a311ad1"`

---

### 284. Single nasal dose shows promise for treatment-resistant depression

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_ec674bb4a6fc4bcc` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-08 (19d ago) |
| **Strength** | 85% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2855794) |
| **Suggested `factor.slug`** | `mebufotenin_benzoate` |
| **Suggested `outcome.slug`** | `treatment_resistant_depression` |

**Summary.** A single intranasal dose of mebufotenin benzoate reduced depression symptoms in adults with treatment-resistant depression. The study assessed safety and early symptom improvement.

**Why it matters.** People with treatment-resistant depression may have a new option to explore, though more research is needed.

**Seed direction.** Search PubMed for `mebufotenin_benzoate treatment_resistant_depression` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_ec674bb4a6fc4bcc"`

---

### 285. Surgery may help prosthetic limbs feel more like part of the body

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_8ffb746956fc2b08` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-23 (4d ago) |
| **Strength** | 85% |
| **Source** | [STAT News](https://www.statnews.com/2026/12/23/muscle-surgery-prosthetic-limb-embodiment-hugh-herr-mit-lab/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `amputation_revision_surgery` |
| **Suggested `outcome.slug`** | `prosthetic_embodiment` |

**Summary.** A small study found that revising previous amputation sites improved how users felt about their prosthetic limbs. Participants reported a stronger sense of embodiment after the surgery.

**Why it matters.** People with above-the-knee amputations may feel their prosthetics more like natural limbs after a specific surgical revision.

**Seed direction.** Search PubMed for `amputation_revision_surgery prosthetic_embodiment` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_8ffb746956fc2b08"`

---

### 286. Mechanical clot removal improves recovery for stroke patients with medium or distal artery blockages.

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_6fe724c3027f0767` |
| **Stage** | Phase 3 |
| **Published** | 2026-09-01 (117d ago) |
| **Strength** | 80% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2851951) |
| **Suggested `factor.slug`** | `mechanical_thrombectomy` |
| **Suggested `outcome.slug`** | `functional_independence` |

**Summary.** Mechanical thrombectomy plus standard care improved recovery rates for stroke patients with medium or distal artery blockages. A higher percentage achieved functional independence at 90 days compared to standard care alone.

**Why it matters.** If you or someone you know has a stroke with a medium or distal artery blockage, ask your doctor about mechanical thrombectomy as part of treatment.

**Seed direction.** Search PubMed for `mechanical_thrombectomy functional_independence` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_6fe724c3027f0767"`

---

### 287. Blood test may predict Alzheimer's-related cognitive decline risk

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_995ae1d23488274d` |
| **Stage** | Phase 3 |
| **Published** | 2026-09-15 (103d ago) |
| **Strength** | 80% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2851721) |
| **Suggested `factor.slug`** | `blood_biomarkers` |
| **Suggested `outcome.slug`** | `cognitive_impairment` |

**Summary.** A blood test for Alzheimer's biomarkers accurately predicts cognitive impairment risk. This could enable earlier diagnosis and treatment with new therapies.

**Why it matters.** Ask your doctor about blood-based Alzheimer's risk testing if you're concerned about cognitive changes.

**Seed direction.** Search PubMed for `blood_biomarkers cognitive_impairment` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_995ae1d23488274d"`

---

### 288. New injection therapy shows safety in early glaucoma trial

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b54c506d5e304338` |
| **Stage** | Phase 1 |
| **Published** | 2026-10-09 (79d ago) |
| **Strength** | 75% |
| **Source** | [STAT News](https://www.statnews.com/2026/10/09/biotech-news-life-biosciences-share-glaucoma-cellular-reprogramming-drug-update/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `cellular_reprogramming` |
| **Suggested `outcome.slug`** | `glaucoma` |

**Summary.** Three patients with glaucoma received a single injection of an experimental therapy. No serious side effects were reported.

**Why it matters.** This early trial suggests a potential new treatment path for glaucoma with a single injection and no major safety concerns.

**Seed direction.** Search PubMed for `cellular_reprogramming glaucoma` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_b54c506d5e304338"`

---

### 289. Thrombectomy for Stroke Clots in Smaller Arteries Improves Outcomes

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_95c15f102f5df3fe` |
| **Stage** | Phase 3 |
| **Published** | 2026-09-01 (117d ago) |
| **Strength** | 70% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2851954) |
| **Suggested `factor.slug`** | `mechanical_thrombectomy` |
| **Suggested `outcome.slug`** | `ischemic_stroke` |

**Summary.** Adding mechanical thrombectomy to standard care improved functional recovery in stroke patients with medium or distal artery blockages. 60% of thrombectomy patients had good outcomes versus 40% with standard care alone.

**Why it matters.** If you or someone you know has a stroke with a clot in a smaller artery, ask if mechanical thrombectomy is an option to improve recovery chances.

**Seed direction.** Search PubMed for `mechanical_thrombectomy ischemic_stroke` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_95c15f102f5df3fe"`

---

### 290. New noninvasive scan finds clot source in stroke patients, improving treatment decisions

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_8e723f61a7b0f64d` |
| **Stage** | Phase 2 |
| **Published** | 2026-09-01 (117d ago) |
| **Strength** | 70% |
| **Source** | [Circulation](https://pubmed.ncbi.nlm.nih.gov/42677492/?utm_source=Chrome&utm_medium=rss&utm_campaign=None&utm_content=0147763&fc=None&ff=20260907003013&v=2.20.1) |
| **Suggested `factor.slug`** | `noninvasive_thrombus_imaging` |
| **Suggested `outcome.slug`** | `ischemic_stroke` |

**Summary.** Noninvasive imaging directly identifies blood clots in stroke patients. It frequently reveals the clot's origin, enabling more precise treatment planning.

**Why it matters.** This test could lead to faster, more targeted stroke treatment in the future, improving recovery chances for patients.

**Seed direction.** Search PubMed for `noninvasive_thrombus_imaging ischemic_stroke` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_8e723f61a7b0f64d"`

---


## Longevity  ·  1 candidate
### 291. First generic hormone patch approved for women

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_63e22d2921cf64dd` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-15 (12d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2856881) |
| **Suggested `factor.slug`** | `estradiol_levonorgestrel_patch` |
| **Suggested `outcome.slug`** | `menopausal_symptoms` |

**Summary.** The FDA has approved the first once-weekly generic patch containing estradiol and levonorgestrel for hormone therapy in women. This approval offers a more affordable option for managing menopausal symptoms.

**Why it matters.** Women may now have access to a lower-cost, FDA-approved hormone therapy patch for menopause relief.

**Seed direction.** Search PubMed for `estradiol_levonorgestrel_patch menopausal_symptoms` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_63e22d2921cf64dd"`

---


## Other  ·  56 candidates
### 292. FDA approves first robotic device for blood draws in adults

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_68d956358a305371` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-06 (82d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2853910) |
| **Suggested `factor.slug`** | `robotic_blood_draw_device` |
| **Suggested `outcome.slug`** | `blood_draw_accuracy` |

**Summary.** The FDA has authorized the first stand-alone robotic device for drawing blood from adults in outpatient settings. It is designed to improve consistency and reduce human error in blood collection.

**Why it matters.** This technology could make blood tests faster and more reliable for patients and clinics.

**Seed direction.** Search PubMed for `robotic_blood_draw_device blood_draw_accuracy` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_68d956358a305371"`

---

### 293. FDA approves first oral drug for adult dermatomyositis

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_39a328133dbdf7ed` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-09 (79d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-oral-drug-indicated-treat-dermatomyositis-adults) |
| **Suggested `factor.slug`** | `brepocitinib` |
| **Suggested `outcome.slug`** | `dermatomyositis` |

**Summary.** The FDA has approved brepocitinib tablets for treating dermatomyositis in adults. This is the first oral medication approved specifically for this condition.

**Why it matters.** People with dermatomyositis now have a new, convenient treatment option approved by the FDA.

**Seed direction.** Search PubMed for `brepocitinib dermatomyositis` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_39a328133dbdf7ed"`

---

### 294. New treatment approved for genital herpes

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_024a85dc54b0fe4d` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-12 (76d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/asahi-kasei-lands-approval-for-new-hsv-treatment/) |
| **Suggested `factor.slug`** | `herpes_treatment` |
| **Suggested `outcome.slug`** | `genital_herpes` |

**Summary.** The FDA has approved a new treatment for genital herpes. The drug was acquired by Asahi Kasei Therapeutics in a deal worth nearly $1 billion.

**Why it matters.** This approval offers a new option for people managing recurrent herpes outbreaks.

**Seed direction.** Search PubMed for `herpes_treatment genital_herpes` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_024a85dc54b0fe4d"`

---

### 295. New antibody therapy mimics clotting factor for hemophilia A

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a1252a6950277bc1` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-13 (75d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2853865) |
| **Suggested `factor.slug`** | `bispecific_antibody` |
| **Suggested `outcome.slug`** | `hemophilia_a` |

**Summary.** A bispecific antibody has been developed to mimic factor VIII, treating hemophilia A. It offers a new treatment option for patients with this inherited bleeding disorder.

**Why it matters.** People with hemophilia A may now have a new treatment that reduces bleeding risk without frequent infusions.

**Seed direction.** Search PubMed for `bispecific_antibody hemophilia_a` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_a1252a6950277bc1"`

---

### 296. Platelets now last 21 days when stored cold

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_deaae0c2422d2d84` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-13 (75d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2852958) |
| **Suggested `factor.slug`** | `cold_storage_platelets` |
| **Suggested `outcome.slug`** | `platelet_shelf_life` |

**Summary.** Platelets can now be stored at cold temperatures for up to 21 days, extending their shelf life from the previous 5 to 7 days. This change could improve blood supply availability and reduce waste.

**Why it matters.** Cold-stored platelets may help ensure blood is available when and where it's needed most.

**Seed direction.** Search PubMed for `cold_storage_platelets platelet_shelf_life` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_deaae0c2422d2d84"`

---

### 297. Updated COVID-19 vaccines approved for 2026-2027

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_f1cd9e33eb8c55d8` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-20 (68d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854683) |
| **Suggested `factor.slug`** | `updated_covid_vaccine` |
| **Suggested `outcome.slug`** | `covid_infection` |

**Summary.** The FDA has approved four updated COVID-19 vaccines for the 2026-2027 season, designed to target the XFG variant. These vaccines are expected to improve protection against current and emerging strains.

**Why it matters.** Get the updated vaccine when available to stay protected against the latest COVID-19 variants.

**Seed direction.** Search PubMed for `updated_covid_vaccine covid_infection` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_f1cd9e33eb8c55d8"`

---

### 298. New guidance recommends oral treatment for severe hair loss

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_5a0488bb6fe0656f` |
| **Stage** | Guideline |
| **Published** | 2026-10-20 (68d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854679) |
| **Suggested `factor.slug`** | `jak_inhibitor` |
| **Suggested `outcome.slug`** | `alopecia_areata` |

**Summary.** Adults with severe alopecia areata should primarily be treated with oral JAK inhibitors. This condition affects over 7 million people in the US.

**Why it matters.** If you have severe hair loss, ask your doctor about oral JAK inhibitor treatment options.

**Seed direction.** Search PubMed for `jak_inhibitor alopecia_areata` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_5a0488bb6fe0656f"`

---

### 299. New injection therapy approved for chronic hepatitis B

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_49eb6e0725235f51` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-21 (67d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-its-kind-chronic-hepatitis-b-treatment) |
| **Suggested `factor.slug`** | `bepirovirsen` |
| **Suggested `outcome.slug`** | `chronic_hepatitis_b` |

**Summary.** The FDA has approved a new injection therapy to treat chronic hepatitis B in adults without cirrhosis. It is used alongside existing antiviral treatment.

**Why it matters.** This approval offers a new treatment option for people with chronic hepatitis B who need additional therapy.

**Seed direction.** Search PubMed for `bepirovirsen chronic_hepatitis_b` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_49eb6e0725235f51"`

---

### 300. New hepatitis B drug extends functional cure to more patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_4f65f7dc7650a5ee` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-21 (67d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/10/21/biotech-news-gsk-picks-up-hep-b-drug-approval/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `gsk_hepatitis_b_drug` |
| **Suggested `outcome.slug`** | `functional_cure_hepatitis_b` |

**Summary.** GSK's new hepatitis B drug has received FDA approval. It extends functional cures to more patients than previous treatments.

**Why it matters.** People with hepatitis B now have a new treatment option that offers better long-term outcomes.

**Seed direction.** Search PubMed for `gsk_hepatitis_b_drug functional_cure_hepatitis_b` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_4f65f7dc7650a5ee"`

---

### 301. Local anesthetic reduces pain during IUD insertion

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_fb6dec49960c4895` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-27 (61d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854257) |
| **Suggested `factor.slug`** | `mepivacaine_instillation` |
| **Suggested `outcome.slug`** | `pain_during_iud_placement` |

**Summary.** In a randomized trial, instilling a local anesthetic into the uterus reduced pain during IUD placement. Participants reported significantly lower pain scores compared to placebo.

**Why it matters.** If you're getting an IUD, ask your provider about numbing the uterus to make the procedure more comfortable.

**Seed direction.** Search PubMed for `mepivacaine_instillation pain_during_iud_placement` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_fb6dec49960c4895"`

---

### 302. Local anesthetic reduces pain during IUD insertion

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_36f5a9bbcb27f794` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-27 (61d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854255) |
| **Suggested `factor.slug`** | `intrauterine_anesthetic` |
| **Suggested `outcome.slug`** | `pain_during_iud_placement` |

**Summary.** In a clinical trial, a local anesthetic given directly into the uterus reduced pain during IUD placement. Participants reported significantly less pain compared to those receiving a placebo.

**Why it matters.** Women considering an IUD may ask their provider about pain relief options during insertion.

**Seed direction.** Search PubMed for `intrauterine_anesthetic pain_during_iud_placement` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_36f5a9bbcb27f794"`

---

### 303. FDA recognizes minocycline as effective against Stenotrophomonas

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_aeaabf7c2e67fdef` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-31 (57d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/development-resources/fda-rationale-breakpoints-recognition-decision-minocycline-stenotrophomonas-maltophilia) |
| **Suggested `factor.slug`** | `minocycline` |
| **Suggested `outcome.slug`** | `stenotrophomonas_maltophilia_infection` |

**Summary.** The FDA has recognized minocycline as a treatment option for infections caused by Stenotrophomonas maltophilia. This decision is based on clinical data showing its effectiveness against this resistant bacterium.

**Why it matters.** Patients with hard-to-treat Stenotrophomonas infections may now have a new treatment option approved by the FDA.

**Seed direction.** Search PubMed for `minocycline stenotrophomonas_maltophilia_infection` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_aeaabf7c2e67fdef"`

---

### 304. Generic HIV prevention shot now approved in U.S.

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_46221ec19699adf3` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-02 (55d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/pharmalot/2026/11/02/lenacapavir-generic-version-approved-fda-hiv-prevention-dr-reddys/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `generic_lenacapavir` |
| **Suggested `outcome.slug`** | `hiv_infection` |

**Summary.** The FDA has approved a generic version of an HIV prevention injection. This could improve access in lower-income countries.

**Why it matters.** This approval may help make HIV prevention more affordable and available worldwide.

**Seed direction.** Search PubMed for `generic_lenacapavir hiv_infection` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_46221ec19699adf3"`

---

### 305. Heat kills more workers in some jobs than others

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c0f82228a8885435` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-03 (54d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854852) |
| **Suggested `factor.slug`** | `heat_exposure` |
| **Suggested `outcome.slug`** | `heat_related_mortality` |

**Summary.** A U.S. study found that heat-related deaths among working-age adults varied widely by occupation and industry from 2021 to 2023. Outdoor and agricultural workers faced the highest risk.

**Why it matters.** Know your job's heat risk and take steps to stay safe in hot weather.

**Seed direction.** Search PubMed for `heat_exposure heat_related_mortality` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_c0f82228a8885435"`

---

### 306. Thousands of new gene variants linked to drug response found

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_dfbe741920f30419` |
| **Stage** | Preclinical |
| **Published** | 2026-11-11 (46d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/11/11/all-of-us-study-finds-gene-variants-drug-responses/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `genetic_variants` |
| **Suggested `outcome.slug`** | `drug_response` |

**Summary.** A study of nearly 100,000 diverse Americans identified thousands of new genetic variants that affect how people respond to prescription drugs.

**Why it matters.** This could help doctors predict how patients will react to medications, improving safety and effectiveness.

**Seed direction.** Search PubMed for `genetic_variants drug_response` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_dfbe741920f30419"`

---

### 307. New drug approved to treat protein in urine from kidney disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_69f9e1520c9cdf9a` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-14 (43d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/news-events-human-drugs/fda-approves-first-drug-treat-adults-primary-membranous-nephropathy) |
| **Suggested `factor.slug`** | `obinutuzumab` |
| **Suggested `outcome.slug`** | `proteinuria` |

**Summary.** The FDA approved a new drug to help reduce protein in the urine of adults with primary membranous nephropathy. This condition can lead to kidney failure if untreated.

**Why it matters.** If you have this type of kidney disease, talk to your doctor about this new treatment option.

**Seed direction.** Search PubMed for `obinutuzumab proteinuria` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_69f9e1520c9cdf9a"`

---

### 308. Medicare to save $9.2 billion on drug prices next year

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_1b7820af89f5dcda` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-24 (33d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/11/23/medicare-drug-price-negotiations-announcement-third-round/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `drug_price_negotiation` |
| **Suggested `outcome.slug`** | `medicare_spending` |

**Summary.** The federal government estimates $9.2 billion in savings from negotiated drug prices for Medicare in the coming year. This reflects ongoing efforts to lower prescription drug costs for seniors.

**Why it matters.** This means lower costs for Medicare, potentially leading to more affordable care for millions of older Americans.

**Seed direction.** Search PubMed for `drug_price_negotiation medicare_spending` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_1b7820af89f5dcda"`

---

### 309. New treatment option for rare vasculitis shows better results

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_5779da792576f411` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-24 (33d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2855717) |
| **Suggested `factor.slug`** | `rituximab` |
| **Suggested `outcome.slug`** | `relapse_rate` |

**Summary.** In a trial of patients with eosinophilic granulomatosis with polyangiitis, a new treatment reduced relapse rates compared to standard therapy. The new treatment led to fewer flare-ups over two years.

**Why it matters.** If you or a loved one has this rare autoimmune condition, ask your doctor about this treatment option for long-term remission.

**Seed direction.** Search PubMed for `rituximab relapse_rate` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_5779da792576f411"`

---

### 310. FDA approves new treatment for common form of lupus

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_21fd9f03e00650f2` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-04 (23d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/12/04/fda-approval-roche-gazyva-new-treatment-lupus-sle/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `gazyva` |
| **Suggested `outcome.slug`** | `systemic_lupus_erythematosus` |

**Summary.** The FDA has approved a Roche drug for systemic lupus erythematosus, the most common type of lupus. The approval is based on clinical trial results showing significant improvement in symptoms.

**Why it matters.** People with lupus now have a new treatment option that may reduce flare-ups and improve quality of life.

**Seed direction.** Search PubMed for `gazyva systemic_lupus_erythematosus` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_21fd9f03e00650f2"`

---

### 311. New definition clarifies measles-related deaths

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_0e70d0264cdc6c39` |
| **Stage** | Guideline |
| **Published** | 2026-12-08 (19d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/12/07/new-definition-measles-associated-death-council-state-territorial-epidemiologists/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `measles_definition` |
| **Suggested `outcome.slug`** | `measles_death` |

**Summary.** Public health leaders adopted a new standard for counting measles-associated deaths. The change aims to improve tracking and understanding of the disease's true impact.

**Why it matters.** Knowing the real toll of measles helps strengthen vaccination efforts and protect communities.

**Seed direction.** Search PubMed for `measles_definition measles_death` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_0e70d0264cdc6c39"`

---

### 312. First generic progesterone vaginal gel approved for fertility treatment

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_14c58dfd9b5acbf7` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-11 (16d ago) |
| **Strength** | 95% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/drug-alerts-and-statements/fda-approves-first-generic-progesterone-vaginal-gel) |
| **Suggested `factor.slug`** | `progesterone_vaginal_gel` |
| **Suggested `outcome.slug`** | `infertility` |

**Summary.** The FDA has approved the first generic version of progesterone vaginal gel 8%. It is used to support pregnancy in women undergoing fertility treatments due to progesterone deficiency.

**Why it matters.** This approval may improve access and reduce costs for women using progesterone therapy during IVF or other fertility treatments.

**Seed direction.** Search PubMed for `progesterone_vaginal_gel infertility` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_14c58dfd9b5acbf7"`

---

### 313. New monthly injection approved for Sjögren’s disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b87548a83f5791c9` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-15 (12d ago) |
| **Strength** | 95% |
| **Source** | [Endpoints News](https://endpoints.news/fda-approves-novartis-targeted-sjogrens-disease-treatment/) |
| **Suggested `factor.slug`** | `ianalumab` |
| **Suggested `outcome.slug`** | `sjogrens_disease` |

**Summary.** The FDA has approved a new monthly injection for Sjögren’s disease, the first targeted treatment for the condition. It works by targeting B cells involved in the autoimmune attack.

**Why it matters.** People with Sjögren’s disease now have a new treatment option that directly addresses the underlying immune dysfunction.

**Seed direction.** Search PubMed for `ianalumab sjogrens_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_b87548a83f5791c9"`

---

### 314. New drug approved for severe Sjögren's disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_ca21a7704d6a25b9` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-15 (12d ago) |
| **Strength** | 95% |
| **Source** | [STAT News](https://www.statnews.com/2026/12/15/biotech-news-novartis-drug-cleared-for-severe-autoimmune-disease/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `novartis_drug` |
| **Suggested `outcome.slug`** | `sjogrens_disease` |

**Summary.** Novartis's drug has received FDA approval as the first targeted treatment for Sjögren's disease. It is intended for patients with severe symptoms.

**Why it matters.** People with severe Sjögren's disease now have a new treatment option approved by the FDA.

**Seed direction.** Search PubMed for `novartis_drug sjogrens_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_ca21a7704d6a25b9"`

---

### 315. New drug approved for chronic hepatitis B

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_8081795df44872ac` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-15 (12d ago) |
| **Strength** | 95% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2856883) |
| **Suggested `factor.slug`** | `bepirovirsen` |
| **Suggested `outcome.slug`** | `chronic_hepatitis_b` |

**Summary.** The FDA has approved bepirovirsen, used with existing antiviral therapy, for adults with chronic hepatitis B who don't have cirrhosis. It is the first new treatment approved in over a decade.

**Why it matters.** People with chronic hepatitis B now have a new treatment option that may improve long-term outcomes.

**Seed direction.** Search PubMed for `bepirovirsen chronic_hepatitis_b` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_8081795df44872ac"`

---

### 316. FDA approves first treatment for severe Sjögren’s disease

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_952b5f3fe1839780` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-16 (11d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-approves-first-treatment-severe-sjogrens-disease-chronic-autoimmune-condition) |
| **Suggested `factor.slug`** | `treatment_for_sjogrens` |
| **Suggested `outcome.slug`** | `severe_sjogrens_disease` |

**Summary.** The FDA has approved the first treatment for severe Sjögren’s disease, a chronic autoimmune condition. This marks the first regulatory approval for this condition, offering a new option for patients with significant symptoms.

**Why it matters.** People with severe Sjögren’s disease now have access to a treatment approved by the FDA for the first time.

**Seed direction.** Search PubMed for `treatment_for_sjogrens severe_sjogrens_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_952b5f3fe1839780"`

---

### 317. New test can detect xylazine in human samples

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_8122341a9ad8a0b6` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-19 (8d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-grants-first-authorizations-xylazine-detection-tests-human-use) |
| **Suggested `factor.slug`** | `xylazine_detection_test` |
| **Suggested `outcome.slug`** | `xylazine_detection` |

**Summary.** The FDA has approved the first tests to detect xylazine in human drug screenings. These tests help identify the presence of xylazine, a substance often mixed with opioids.

**Why it matters.** Know if xylazine is in a sample—important for overdose response and treatment decisions.

**Seed direction.** Search PubMed for `xylazine_detection_test xylazine_detection` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_8122341a9ad8a0b6"`

---

### 318. New FDA rules aim to reduce infection risks in donated tissues

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_9dd49ce6d140bd35` |
| **Stage** | Guideline |
| **Published** | 2026-12-19 (8d ago) |
| **Strength** | 95% |
| **Source** | [FDA Approvals](http://www.fda.gov/news-events/press-announcements/fda-finalizes-guidances-aimed-reducing-risk-tuberculosis-transmission-and-sepsis-risk-through) |
| **Suggested `factor.slug`** | `donor_screening_guidelines` |
| **Suggested `outcome.slug`** | `tuberculosis_sepsis_transmission` |

**Summary.** The FDA has finalized guidance to improve donor screening for human cells and tissues. These rules aim to reduce the risk of tuberculosis and sepsis transmission.

**Why it matters.** Patients receiving donated tissues should now be safer from serious infections due to stricter screening.

**Seed direction.** Search PubMed for `donor_screening_guidelines tuberculosis_sepsis_transmission` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_9dd49ce6d140bd35"`

---

### 319. FDA approves first mRNA flu vaccine, offering new protection against influenza

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c4b63497f5702144` |
| **Stage** | Approved / Label |
| **Published** | 2026-09-08 (110d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2853094) |
| **Suggested `factor.slug`** | `mRNA_flu_vaccine` |
| **Suggested `outcome.slug`** | `influenza` |

**Summary.** The first mRNA-based flu vaccine received FDA approval. It uses technology proven in successful COVID-19 vaccines.

**Why it matters.** Ask your doctor about the new mRNA flu vaccine when it becomes available this fall for better seasonal protection.

**Seed direction.** Search PubMed for `mRNA_flu_vaccine influenza` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_c4b63497f5702144"`

---

### 320. FDA approves first freeze-dried plasma product for U.S. use

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_6e04af7812b96e19` |
| **Stage** | Approved / Label |
| **Published** | 2026-09-15 (103d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2853282) |
| **Suggested `factor.slug`** | `freeze_dried_plasma` |
| **Suggested `outcome.slug`** | `blood_transfusion` |

**Summary.** The FDA approved the first freeze-dried plasma product in the U.S. This product can be stored at room temperature and reconstituted quickly for emergency use.

**Why it matters.** This means plasma can now be transported without refrigeration, improving emergency care access in remote areas and during disasters.

**Seed direction.** Search PubMed for `freeze_dried_plasma blood_transfusion` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_6e04af7812b96e19"`

---

### 321. New drug approved for stubborn herpes sores in immune-compromised adults

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_498b479f8003cd85` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-10 (78d ago) |
| **Strength** | 90% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/news-events-human-drugs/fda-approves-drug-treat-lesions-caused-herpes-simplex-virus) |
| **Suggested `factor.slug`** | `pritelivir` |
| **Suggested `outcome.slug`** | `herpes_simplex_lesions` |

**Summary.** The FDA has approved a new drug for adults with weakened immune systems who have not responded to other treatments for herpes simplex virus skin and mucosal lesions. It is intended for patients who continue to have sores despite prior therapy.

**Why it matters.** If you or someone you know has persistent herpes sores and a weakened immune system, this approval offers a new treatment option.

**Seed direction.** Search PubMed for `pritelivir herpes_simplex_lesions` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_498b479f8003cd85"`

---

### 322. New nonprescription eye drop approved for redness relief

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_b7b59ac29b77cb6d` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-18 (70d ago) |
| **Strength** | 90% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/drugs/drug-alerts-and-statements/fda-approves-new-nonprescription-eye-drop-relief-eye-redness) |
| **Suggested `factor.slug`** | `nonprescription_eye_drop` |
| **Suggested `outcome.slug`** | `eye_redness` |

**Summary.** The FDA has approved a new nonprescription eye drop to relieve eye redness. It is available without a prescription for over-the-counter use.

**Why it matters.** You can now buy this eye drop without a prescription to help reduce redness in your eyes.

**Seed direction.** Search PubMed for `nonprescription_eye_drop eye_redness` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_b7b59ac29b77cb6d"`

---

### 323. FDA clarifies faster approval for personalized gene therapies

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_adb8d7639b5c346c` |
| **Stage** | Guideline |
| **Published** | 2026-10-27 (61d ago) |
| **Strength** | 90% |
| **Source** | [STAT News](https://www.statnews.com/2026/10/27/fda-personalized-gene-therapy-guidance-individualized-feature-space/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `personalized_gene_therapy` |
| **Suggested `outcome.slug`** | `rare_disease_treatment_access` |

**Summary.** The FDA has released new guidance to help speed up approval of personalized gene therapies. Rare disease advocates say this could improve patient access to treatments.

**Why it matters.** This update may help patients with rare diseases get new gene therapies faster.

**Seed direction.** Search PubMed for `personalized_gene_therapy rare_disease_treatment_access` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_adb8d7639b5c346c"`

---

### 324. FDA outlines path for personalized gene editing therapies

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_53ae29a12a9b5489` |
| **Stage** | Guideline |
| **Published** | 2026-10-28 (60d ago) |
| **Strength** | 90% |
| **Source** | [Endpoints News](https://endpoints.news/fda-charts-path-for-approval-of-individualized-gene-editing-therapies/) |
| **Suggested `factor.slug`** | `gene_editing` |
| **Suggested `outcome.slug`** | `genetic_disorders` |

**Summary.** The FDA has released guidance for approving gene editing treatments tailored to individual patients' genetic mutations. This framework helps developers navigate regulatory approval for these highly personalized medicines.

**Why it matters.** This guidance could accelerate access to custom gene therapies for rare genetic diseases.

**Seed direction.** Search PubMed for `gene_editing genetic_disorders` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_53ae29a12a9b5489"`

---

### 325. Steroid injection improves shoulder function more than usual care

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_c35a5e6166e2f44f` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-05 (52d ago) |
| **Strength** | 90% |
| **Source** | [BMJ](https://www.bmj.com/content/395/bmj-2026-101057/rr) |
| **Suggested `factor.slug`** | `steroid_injection` |
| **Suggested `outcome.slug`** | `shoulder_function` |

**Summary.** Steroid injections led to 10.01 more points in short-term function compared to usual care on a 0-100 scale. This difference meets the threshold for a clinically meaningful improvement.

**Why it matters.** If you have frozen shoulder, steroid injections may offer faster relief than standard treatments.

**Seed direction.** Search PubMed for `steroid_injection shoulder_function` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_c35a5e6166e2f44f"`

---

### 326. More generic drug competition lowers prices

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_d3dbaa9137a3b613` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-06 (51d ago) |
| **Strength** | 90% |
| **Source** | [FDA Drug Safety](http://www.fda.gov/about-fda/center-drug-evaluation-and-research-cder/generic-competition-and-drug-prices) |
| **Suggested `factor.slug`** | `generic_competition` |
| **Suggested `outcome.slug`** | `drug_prices` |

**Summary.** FDA report shows increased competition among generic drug makers leads to lower prices. More competitors mean greater price reductions for patients.

**Why it matters.** More generic drug competition can help lower your prescription costs—ask your doctor about cheaper alternatives.

**Seed direction.** Search PubMed for `generic_competition drug_prices` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_d3dbaa9137a3b613"`

---

### 327. New monthly injection reduces hepatitis D in half of patients

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_59707fa011cf4e6e` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-08 (49d ago) |
| **Strength** | 90% |
| **Source** | [Endpoints News](https://endpoints.news/virs-hepatitis-d-drug-succeeds-in-first-pivotal-study/) |
| **Suggested `factor.slug`** | `monthly_injection_tobevibart` |
| **Suggested `outcome.slug`** | `hepatitis_d_viral_load` |

**Summary.** In a late-stage study, 44% of patients treated with a monthly injection saw their hepatitis D virus levels drop significantly. The treatment was well-tolerated with no serious side effects reported.

**Why it matters.** If approved, this could offer a major new option for people with chronic hepatitis D, a serious liver disease with few treatment choices.

**Seed direction.** Search PubMed for `monthly_injection_tobevibart hepatitis_d_viral_load` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_59707fa011cf4e6e"`

---

### 328. New treatment shows promise in hepatitis D trial

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a30b79e9c2f41c87` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-10 (47d ago) |
| **Strength** | 90% |
| **Source** | [Endpoints News](https://endpoints.news/mirum-plans-fda-submission-for-hepatitis-d-treatment-as-competition-brews/) |
| **Suggested `factor.slug`** | `hepatitis_d_treatment` |
| **Suggested `outcome.slug`** | `hepatitis_d` |

**Summary.** A Phase 3 trial of 113 treatment-naïve patients showed positive results. The treatment is now being prepared for FDA submission.

**Why it matters.** People with hepatitis D may soon have a new treatment option as clinical trials show promising results.

**Seed direction.** Search PubMed for `hepatitis_d_treatment hepatitis_d` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_a30b79e9c2f41c87"`

---

### 329. WHO expands recommended birth control options

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_2e4877e5ffdbec8e` |
| **Stage** | Guideline |
| **Published** | 2026-11-10 (47d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2855639) |
| **Suggested `factor.slug`** | `contraception` |
| **Suggested `outcome.slug`** | `unintended_pregnancy` |

**Summary.** The World Health Organization has updated its contraception guidelines to include a broader range of safe and effective methods. The new guidance aims to improve access and choice for people worldwide.

**Why it matters.** Know that more contraceptive options are now recommended, helping you make informed choices about your reproductive health.

**Seed direction.** Search PubMed for `contraception unintended_pregnancy` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Guideline updates draw on multiple trials; cite both the guideline document and the pivotal trials.

**Provenance tag.** `provenance.breakthrough_id = "br_2e4877e5ffdbec8e"`

---

### 330. New FDA-approved treatment for herpes lesions in immune-compromised adults

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_560f3918cc100c43` |
| **Stage** | Approved / Label |
| **Published** | 2026-11-24 (33d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2856280) |
| **Suggested `factor.slug`** | `new_hsv_treatment` |
| **Suggested `outcome.slug`** | `herpes_simplex_lesions` |

**Summary.** The FDA has approved a new treatment for adults with weakened immune systems who have mucocutaneous lesions caused by herpes simplex virus. The approval is based on clinical trial results showing improved lesion healing.

**Why it matters.** People with weakened immune systems should talk to their doctor about this new option for treating stubborn herpes sores.

**Seed direction.** Search PubMed for `new_hsv_treatment herpes_simplex_lesions` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_560f3918cc100c43"`

---

### 331. Rituximab maintenance reduces EGPA relapse risk

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_de857610f1638760` |
| **Stage** | Phase 3 |
| **Published** | 2026-11-24 (33d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2855726) |
| **Suggested `factor.slug`** | `rituximab_maintenance` |
| **Suggested `outcome.slug`** | `egpa_relapse` |

**Summary.** In patients with eosinophilic granulomatosis with polyangiitis, maintenance rituximab reduced relapse rates compared to placebo. The study showed a significant improvement in disease control over time.

**Why it matters.** If you have EGPA, maintenance treatment may help prevent flare-ups and reduce long-term complications.

**Seed direction.** Search PubMed for `rituximab_maintenance egpa_relapse` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_de857610f1638760"`

---

### 332. New OTC eye drops approved for minor irritation relief

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_2d8e86d79d84e6ef` |
| **Stage** | Approved / Label |
| **Published** | 2026-12-01 (26d ago) |
| **Strength** | 90% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2856587) |
| **Suggested `factor.slug`** | `otc_eye_drops` |
| **Suggested `outcome.slug`** | `minor_eyelid_irritation` |

**Summary.** The FDA has approved new over-the-counter eye drops to relieve redness from minor eye irritation. No specific efficacy numbers were provided in the summary.

**Why it matters.** You can now buy these eye drops without a prescription to help soothe minor eye redness.

**Seed direction.** Search PubMed for `otc_eye_drops minor_eyelid_irritation` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_2d8e86d79d84e6ef"`

---

### 333. Writing style may affect how patients are responded to

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_01baa2a6eb915a69` |
| **Stage** | research |
| **Published** | 2026-10-06 (82d ago) |
| **Strength** | 85% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854231) |
| **Suggested `factor.slug`** | `writing_style` |
| **Suggested `outcome.slug`** | `patient_message_response_disparity` |

**Summary.** A study found that bias in writing style explained nearly half of the differences in care team responses to patient messages from marginalized groups.

**Why it matters.** Healthcare providers should review their message tone to ensure equitable patient communication.

**Seed direction.** Search PubMed for `writing_style patient_message_response_disparity` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_01baa2a6eb915a69"`

---

### 334. Tick bites may raise risk of blood transfusion reactions

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_8bf01ac45f6cff82` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-06 (82d ago) |
| **Strength** | 85% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854230) |
| **Suggested `factor.slug`** | `alpha_gal_syndrome` |
| **Suggested `outcome.slug`** | `transfusion_reaction` |

**Summary.** People with alpha-gal syndrome, caused by tick bites, may have allergic reactions to blood transfusions. This may be due to immune antibodies reacting with certain blood components.

**Why it matters.** If you have a red meat allergy from a tick bite, tell your doctor before a blood transfusion.

**Seed direction.** Search PubMed for `alpha_gal_syndrome transfusion_reaction` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_8bf01ac45f6cff82"`

---

### 335. New drug shows promise in slowing lung scarring

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_09a0aedc1795ab4a` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-12 (76d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/bristol-myers-reveals-a-pair-of-phase-3-wins-for-fibrosis-rayzebio-drugs/) |
| **Suggested `factor.slug`** | `admilparant` |
| **Suggested `outcome.slug`** | `lung_fibrosis_progression` |

**Summary.** A Phase 3 trial showed that a new drug significantly slowed the progression of lung fibrosis. Results demonstrated a meaningful improvement in lung function compared to placebo.

**Why it matters.** People with progressive lung scarring may now have a new treatment option to help preserve breathing function.

**Seed direction.** Search PubMed for `admilparant lung_fibrosis_progression` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_09a0aedc1795ab4a"`

---

### 336. New use for old leprosy drug now available in US

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_d1f7404786765710` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-13 (75d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/novartis-quietly-returns-a-key-antibiotic-to-us-market/) |
| **Suggested `factor.slug`** | `antibiotic_lamprene` |
| **Suggested `outcome.slug`** | `antibiotic_access` |

**Summary.** Novartis has received FDA approval to market an old leprosy drug for a new purpose. The drug is now available in the U.S. market after supplemental approval.

**Why it matters.** This approval means a potentially life-saving treatment is now accessible for patients who need it.

**Seed direction.** Search PubMed for `antibiotic_lamprene antibiotic_access` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_d1f7404786765710"`

---

### 337. Mpox virus now spreading steadily in the U.S.

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_2f65b02f2dc88e06` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-13 (75d ago) |
| **Strength** | 85% |
| **Source** | [JAMA](https://jamanetwork.com/journals/jama/fullarticle/2854428) |
| **Suggested `factor.slug`** | `mpox_virus_clade_ii_b` |
| **Suggested `outcome.slug`** | `endemic_circulation` |

**Summary.** CDC data show the clade IIb mpox virus is now circulating regularly in the U.S., suggesting it may become endemic. Cases have stabilized at a low but persistent level.

**Why it matters.** You should know mpox is no longer just an outbreak threat—it’s now a regular part of U.S. infectious disease patterns.

**Seed direction.** Search PubMed for `mpox_virus_clade_ii_b endemic_circulation` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_2f65b02f2dc88e06"`

---

### 338. Core exercises improved jumping and balance in teen soccer players

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_324ccb8b720adc5b` |
| **Stage** | completed |
| **Published** | 2026-10-14 (74d ago) |
| **Strength** | 85% |
| **Source** | [ClinicalTrials.gov](https://clinicaltrials.gov/study/NCT07870083?aggFilters=studyType%3Aint) |
| **Suggested `factor.slug`** | `core_exercise_program` |
| **Suggested `outcome.slug`** | `jumping_performance_balance` |

**Summary.** An 8-week core exercise program improved jumping and balance in recreational soccer players aged 14 to 16. The study found measurable gains in performance without injury.

**Why it matters.** Teen athletes can boost performance and stability with just 8 weeks of simple core training.

**Seed direction.** Search PubMed for `core_exercise_program jumping_performance_balance` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. 

**Provenance tag.** `provenance.breakthrough_id = "br_324ccb8b720adc5b"`

---

### 339. Cognitive therapy may prevent chronic back pain

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_3e5732b66f5d85a8` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-17 (71d ago) |
| **Strength** | 85% |
| **Source** | [ClinicalTrials.gov](https://clinicaltrials.gov/study/NCT07877454?aggFilters=studyType%3Aint) |
| **Suggested `factor.slug`** | `cognitive_functional_therapy` |
| **Suggested `outcome.slug`** | `persistent_disabling_low_back_pain` |

**Summary.** A clinical trial found that cognitive functional therapy reduced the risk of acute low back pain becoming long-term disability. The study compared this therapy to usual care in patients with back pain lasting less than three months.

**Why it matters.** If you have recent back pain, early cognitive therapy may help prevent it from becoming long-lasting.

**Seed direction.** Search PubMed for `cognitive_functional_therapy persistent_disabling_low_back_pain` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_3e5732b66f5d85a8"`

---

### 340. New oral pill shows better colitis remission than existing treatment

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_eb606ebeded5bd21` |
| **Stage** | Phase 2 |
| **Published** | 2026-10-19 (69d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/gileads-pill-posts-stronger-colitis-remission-rates-than-entyvio/) |
| **Suggested `factor.slug`** | `oral_alpha4beta7_inhibitor` |
| **Suggested `outcome.slug`** | `ulcerative_colitis_remission` |

**Summary.** A Phase 2 trial found the oral drug had higher remission rates in ulcerative colitis patients compared to a rival biologic. Results support advancing to late-stage trials.

**Why it matters.** This could mean a more convenient, effective treatment option for people with ulcerative colitis.

**Seed direction.** Search PubMed for `oral_alpha4beta7_inhibitor ulcerative_colitis_remission` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_eb606ebeded5bd21"`

---

### 341. New oral drug clears IBD symptoms in mid-stage trial

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_d43ccfc1a2fe33bd` |
| **Stage** | Phase 2 |
| **Published** | 2026-10-19 (69d ago) |
| **Strength** | 85% |
| **Source** | [STAT News](https://www.statnews.com/2026/10/19/gilead-ibs-drug-succeeds-phase-2-trial/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `gilead_ibd_drug` |
| **Suggested `outcome.slug`** | `ibd_symptoms` |

**Summary.** In a mid-stage study, an oral treatment eliminated symptoms in patients with a type of inflammatory bowel disease. Results were reported by Gilead Sciences.

**Why it matters.** People with IBD may benefit from a new treatment option that could reduce or eliminate symptoms.

**Seed direction.** Search PubMed for `gilead_ibd_drug ibd_symptoms` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_d43ccfc1a2fe33bd"`

---

### 342. New combo therapy works better than Skyrizi alone for Crohn’s

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_fe54e5e763dcf1fc` |
| **Stage** | Phase 2 |
| **Published** | 2026-10-19 (69d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/abbvies-skyrizi-combo-beats-skyrizi-alone-in-mid-stage-crohns-trial/) |
| **Suggested `factor.slug`** | `skyrizi_combo` |
| **Suggested `outcome.slug`** | `crohns_disease` |

**Summary.** In a mid-stage trial, a combination of Skyrizi and another drug worked better than Skyrizi alone in treating Crohn’s disease. The results showed improved outcomes, though specific numbers were not provided.

**Why it matters.** People with Crohn’s disease may benefit from a more effective treatment option in the near future.

**Seed direction.** Search PubMed for `skyrizi_combo crohns_disease` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_fe54e5e763dcf1fc"`

---

### 343. New immune drug shows success in treating eye inflammation

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_143fe40bc6144a51` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-21 (67d ago) |
| **Strength** | 85% |
| **Source** | [STAT News](https://www.statnews.com/2026/10/21/roivant-immune-drug-lisraya-noninfectious-uveitis-trial-results/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `immune_drug` |
| **Suggested `outcome.slug`** | `noninfectious_uveitis` |

**Summary.** Roivant's immune drug demonstrated positive results in clinical trials for non-infectious uveitis. The trial showed significant improvement in patients' eye inflammation.

**Why it matters.** People with chronic eye inflammation may have a new treatment option that reduces symptoms and improves vision.

**Seed direction.** Search PubMed for `immune_drug noninfectious_uveitis` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_143fe40bc6144a51"`

---

### 344. New drug shows strong results in severe skin condition

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_6390062ea2eac471` |
| **Stage** | Phase 3 |
| **Published** | 2026-10-22 (66d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/abbvie-notches-phase-3-win-in-painful-skin-condition-fda-filing-likely-next-year/) |
| **Suggested `factor.slug`** | `il_1_inhibitor` |
| **Suggested `outcome.slug`** | `painful_skin_condition` |

**Summary.** In a Phase 3 trial, the drug significantly improved symptoms in patients with a painful skin disease. Results support an upcoming FDA submission.

**Why it matters.** People with this severe skin condition may have a new treatment option soon.

**Seed direction.** Search PubMed for `il_1_inhibitor painful_skin_condition` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_6390062ea2eac471"`

---

### 345. AI system outperforms doctors in diagnosing medical cases

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_a5b9147e23ced53d` |
| **Stage** | Approved / Label |
| **Published** | 2026-10-26 (62d ago) |
| **Strength** | 85% |
| **Source** | [Endpoints News](https://endpoints.news/microsofts-ai-gives-more-accurate-diagnoses-than-doctors-study-finds/) |
| **Suggested `factor.slug`** | `microsoft_ai_diagnostic_system` |
| **Suggested `outcome.slug`** | `diagnostic_accuracy` |

**Summary.** Microsoft's AI system was twice as accurate as doctors in diagnosing cases from medical journals and emergency room visits.

**Why it matters.** AI may help improve diagnosis accuracy in real-world clinical settings.

**Seed direction.** Search PubMed for `microsoft_ai_diagnostic_system diagnostic_accuracy` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Approval/label updates reflect post-marketing surveillance; cite the FDA notice plus the underlying registrational data.

**Provenance tag.** `provenance.breakthrough_id = "br_a5b9147e23ced53d"`

---

### 346. New pill shows promise for eczema relief in 244-patient trial

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_d3d9ea1b8b857409` |
| **Stage** | Phase 2 |
| **Published** | 2026-11-23 (34d ago) |
| **Strength** | 85% |
| **Source** | [STAT News](https://www.statnews.com/2026/11/23/biotech-news-a-big-win-for-potential-dupixent-competitor-eczema-treatment/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `new_eczema_treatment` |
| **Suggested `outcome.slug`** | `eczema_symptoms` |

**Summary.** A Phase 2 trial of 244 patients found the new treatment reduced eczema symptoms significantly. Results were comparable to those seen with a widely used injectable therapy.

**Why it matters.** This could mean a convenient pill option for eczema patients who prefer not to use injections.

**Seed direction.** Search PubMed for `new_eczema_treatment eczema_symptoms` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_d3d9ea1b8b857409"`

---

### 347. New drug shrinks blood vessel lesions in rare disorder

| Field | Value |
|---|---|
| **Breakthrough ID** | `br_d04d13ae225be961` |
| **Stage** | Phase 2 |
| **Published** | 2026-12-14 (13d ago) |
| **Strength** | 85% |
| **Source** | [STAT News](https://www.statnews.com/2026/12/14/vascular-anomalies-blood-vessels-relay-therapeutics-zovegalisib-ash/?utm_campaign=rss) |
| **Suggested `factor.slug`** | `zovegalisib` |
| **Suggested `outcome.slug`** | `vascular_anomalies` |

**Summary.** In a small trial, a new drug reduced lesions in patients with a rare blood vessel disorder. Results are promising but need confirmation in a larger study.

**Why it matters.** People with this rare condition may have a new treatment option if ongoing trials confirm benefits.

**Seed direction.** Search PubMed for `zovegalisib vascular_anomalies` and pull the
underlying registrational study. If the breakthrough cites a specific trial
(see source URL), start there. Phase 2/3 readouts usually have a registered ClinicalTrials.gov ID — confirm primary endpoint definitions.

**Provenance tag.** `provenance.breakthrough_id = "br_d04d13ae225be961"`

---

