# GPT-4o code transformations: corrected research package

Version **0.2.0**, updated 26 November 2026. The primary analysis now uses
**908 complete-source pairs**, and the historical instruction comparison uses
**99 complete-source pairs**. The package includes the observed M3/M6 follow-up
and the received M7 verification. The unpublished manuscript is excluded.

## Download and reproduce

- [Complete research package, 0.2.0](release_packages/0.2.0/MJCSC_Research_Package_0.2.0.zip)
- [Archive SHA-256](release_packages/0.2.0/SHA256SUMS.txt)
- [Verification report and readable tables](reports/revision_0.2.0/README.md)
- [Release changes](release_packages/0.2.0/CHANGELOG.md)

Extract the ZIP, then follow its `VERIFYING.md`. It contains source inputs,
generated code, frozen prompts and request indexes, observed responses,
measurement scripts, targeted execution cases, deidentified annotation labels,
figures, licences and an offline manifest checker. No API key or new model
generation is required to replay the reported results.

## Results covered by this update

| Analysis | Included observations |
|---|---|
| Corrected historical archive | 908 complete-source pairs; 592 originally documented; 169 complete losses |
| Historical instruction comparison | 99 complete-source pairs |
| M3/M6 observed batch | 2,072 requests; 2,061 usable, eight without an eligible function, three API failures |
| M3 complete comparisons | 582 functions; complete losses: 165 code-only, 94 neutral, 29 preservation |
| M6 complete repeated draws | 119 functions with three usable draws |
| Targeted execution | 76 purposive cases over ten selected pairs |
| M7 edit labels | 120 pairs, nine criteria, 1,080 complete matching judgments |

The M7 numerical check gives a defined unweighted Cohen kappa of 1.000 for each
criterion. This does not prove annotation independence, label validity or code
equivalence. Known source-audit concerns remain attached to the original labels.
The targeted execution cases do not estimate an overall correctness rate.

## Historical files and supersession

The existing root `data/`, `scripts/`, `notebooks/`, `figures/` and earlier
`reports/` preserve the 910-pair/100-input reproduction. They are **historical**;
use the 908-pair and 99-pair results inside the 0.2.0 ZIP for the corrected
primary analysis. No recovered full source was silently substituted beneath an
old generated output. Candidate upstream contents were matched, while the HEAD
commits of the original clones remain unknown.

## Zenodo

The [concept DOI](https://doi.org/10.5281/zenodo.23287971) represents all published
versions. The existing published record is
[0.1.2](https://doi.org/10.5281/zenodo.23288106); its older files do not contain
this update. Publication of the matching 0.2.0 ZIP on Zenodo is pending an
authenticated deposit update. The concept DOI is not evidence that 0.2.0 has
already been published there.

## Authors and affiliations

1. **Sura Salah** — Presidency of Al-Nahrain University, Baghdad, Iraq. Email: sura.salah89@nahrainuniv.edu.iq.
2. **Sama Hayder** — Administrative Technical College, Middle Technical University, Baghdad, Iraq. Email: sama.yaser91@gmail.com.
3. **Zaher Fadhil Raham** — College of Computing and Informatics, Universiti Tenaga Nasional (UNITEN), Selangor 43000, Malaysia; Biomass Department, Al-Nahrain Research Center for Renewable Energy, Al-Nahrain University, Baghdad, Iraq. ORCID: https://orcid.org/0009-0001-4728-806X.

**Corresponding author:** Zaher Fadhil Raham, pt21162@uniten.edu.my (alternative: zahir.raham@gmail.com).

## Rights and citation

The existing Zenodo deposit lists CC BY 4.0. Third-party source and derivative
snippets retain their upstream licence terms, and bundled dependencies retain
their own licences. The package's `THIRD_PARTY_NOTICES.md` identifies the
included notices. The deposit licence does not replace them.

See `CITATION.cff` for author metadata. Its DOI is the all-versions concept DOI;
a version-specific DOI will be recorded after the matching Zenodo update.
