# Submission Check

## Required deliverables

| Requirement | Evidence | Status |
|---|---|---|
| Documentation with installation and testing instructions | `README.md`, `CODE_MANUAL.md` | Complete |
| Complete dataset with a short description | `data/raw/`, `data/processed/monthly_integrated.csv`, `data/DATASET.md` | Complete |
| Jupyter notebook | `Team_04_Project_Final.ipynb` | Complete |
| Code manual | `CODE_MANUAL.md` | Complete |
| Visual material supporting interpretation | `outputs/figures/F1-F6`, `outputs/report.html`; supplied report files preserved separately | Complete |
| One extracted project folder containing all necessary components | This project root | Complete |
| Public GitHub URL containing the team project | https://github.com/OttO-Waao/cisc7204-Class_G-Team_04-FinalProjectArchive | Published |

## Content checks

- Hotel workbooks: 93.
- Visitor workbooks: 93.
- Quarterly spending workbooks: 29.
- Integrated panel: 93 unique months from 2019-01 to 2026-09.
- January 2025 hotel occupancy: 89.8%.
- Notebook code cells: 31; saved error outputs: 0.
- Notebook includes the F1-F6 Alberto Cairo five-question explanations.
- Generated tables: T1-T4 pipeline tables plus the four frozen reviewed tables (see README section "Result tables").
- Generated static figures: F1-F6.
- Interactive HTML: present.
- Supplied report PDF and DOCX: preserved unchanged.
- `src.pipeline.run_pipeline`: present and executed successfully.

## Final test commands

```bash
python -m pip install -r requirements.txt
python verification/verify_package.py
python -m pytest -q
```

Then open `Team_04_Project_Final.ipynb` and run all cells from top to bottom for a full raw-data reproduction.

The package is complete and published. The public repository is https://github.com/OttO-Waao/cisc7204-Class_G-Team_04-FinalProjectArchive; it mirrors every packaged file except `report/`, which stays in the Moodle archive because it carries student identifiers.
