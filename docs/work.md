---
template: list.html
title: Work
# Curated, not complete: keep 3 to 5 entries per group and replace the weakest
# when something better comes along. Publications and talks hold the full record.
# Group names match the tags on the homepage.
groups:
  - label: Facility practice
    items:
      - { year: "Since 2022", title: "Self-documenting by design", text: "Redesigned how our facility analyzes and reports proteomics data: shared standards, notebook templates and the libraries behind them, plus a project setup app and a team knowledge hub.", url: "https://github.com/maxperutzlabs-ms/self-documenting-workflows" }
      - { year: "2026", title: "rawtrace-qc", text: "Interactive HTML reports from Thermo and Bruker raw files, for comparing runs and spotting problems. Built on a GUI prototype by Weiqiang Chen. Available on PyPI.", url: "https://github.com/maxperutzlabs-ms/rawtrace-qc" }
      - { year: "2024", title: "Facility contaminants database", text: "Took over our contaminant FASTA file, a custom file in a MaxQuant folder, and made it a public, versioned resource with automated validation and releases.", url: "https://github.com/maxperutzlabs-ms/perutz-ms-contaminants" }
      - { year: "2022", title: "msreport", text: "Python library for post-processing and analyzing quantitative proteomics results, the workhorse of our facility. Available on PyPI.", url: "https://github.com/hollenstein/msreport" }
      - { year: "2022", title: "xlsxreport", text: "Python library for template-driven, formatted Excel reports from data tables, used for our facility's deliverables to researchers. Available on PyPI.", url: "https://github.com/hollenstein/xlsxreport" }
  - label: Methods
    items:
      - { year: "2026", title: "High-throughput proteomics", text: "Co-led an evaluation of columns and methods for 60, 80 and 100 samples per day: peak width, overloading and intensity response in titrations, data points per peak on the Astral, and a realistic benchmark.", url: "" }
      - { year: "2023", title: "Reducing ligand co-digestion in AP-MS", text: "Co-developed a simple acetylation and two-step digestion protocol, recognized with the APMA Society Medal in 2024.", url: "https://doi.org/10.1021/acs.jproteome.3c00424" }
  - label: Instruments
    items:
      - { year: "2026", title: "Non-linear intensity response on the timsTOF", text: "Found in a titration that signal does not scale linearly with sample load, especially in MS1.", url: "" }
      - { year: "2025", title: "MS1 shifts on the Astral", text: "Helped characterize occasional massive shifts in MS1 scans on our instrument and reported them to Thermo.", url: "" }
      - { year: "2024", title: "FAIMS compensation voltage stability", text: "Found that FAIMS compensation voltage is not calibrated, and analyzed its stability over time and across units.", url: "" }
      - { year: "2023", title: "FAIMS mass shift on the Exploris", text: "Helped characterize a sudden mass shift in part of the precursors and reported it to Thermo, who fixed it.", url: "" }
  - label: Biology through proteomics
    items:
      - { year: "2026", title: "Desiccation tolerance in tardigrades", text: "Mass spectrometry data analysis and interpretation, plus help with visualization, in a study of the cellular basis of anhydrobiosis.", url: "https://doi.org/10.1038/s41586-026-11365-y" }
      - { year: "2025", title: "Phase separation in selective autophagy", text: "Mass spectrometry analysis, plus help with interpretation and visualization, in a study of how autophagy initiation hubs form on cargo.", url: "https://doi.org/10.1038/s41556-024-01572-y" }
      - { year: "2021", title: "A phosphatase-driven stress response", text: "Cells usually respond to stress by switching kinases on. We found a response in yeast that does the opposite: it switches a phosphatase off, and phosphorylation rises as a result.", url: "https://doi.org/10.15252/embr.202152476" }
      - { year: "2018", title: "Multi-site phosphorylation of Ste5", text: "Detailed phosphoproteomic characterization, with custom analysis to deal with technical issues and help interpret many sites in the same region.", url: "https://doi.org/10.1016/j.molcel.2018.02.018" }
  - label: Supervision
    items:
      - { year: "2026", title: "Jan Valasek, high-throughput project", text: "Co-led the project and co-supervised Jan's two-month PhD internship.", url: "" }
      - { year: "2022–2026", title: "Riccardo Babic, PhD student", text: "Informal mentor throughout the PhD, on every part of the project and beyond.", url: "" }
      - { year: "2022–2024", title: "Anuradha Bhattacharya, PhD student", text: "Co-supervised the final two years of her PhD and changed the direction of the Atg13 project, which led to the publication.", url: "https://doi.org/10.1038/s44319-023-00055-9" }
---

Selected projects, from data analysis and reporting to method evaluations, instrument investigations and biology. Most of the code is public, on the [facility's GitHub](https://github.com/maxperutzlabs-ms) and [my own](https://github.com/hollenstein).
