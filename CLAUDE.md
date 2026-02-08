# CLAUDE.md - AI Assistant Guide for ECON628-01

## Project Overview

This is an **educational coursework repository** for Economics 628, Section 01. It contains financial data analysis, stock market modeling, social media (Twitter) sentiment analysis, and exam submissions. All work is done in Python via Jupyter Notebooks.

## Repository Structure

```
/
├── README.md                          # Minimal project title
├── CLAUDE.md                          # This file
├── Stock_Data.py                      # Python script to fetch S&P 500 data from Quandl API
├── Stock_Analysis.ipynb               # Main stock analysis (PCA, LDA, correlation)
├── Stock_Data_Analysis.ipynb          # Stock data exploration
├── stock_analysis_feeler.ipynb        # Exploratory stock analysis (iteration 1)
├── stock_analysis_feeler2.ipynb       # Exploratory stock analysis (iteration 2)
├── Beginning_Tweets_Analysis.ipynb    # Twitter sentiment analysis using Tweepy
└── exams/
    ├── mid_term/
    │   ├── MT_take_home.ipynb         # Midterm exam (main version)
    │   ├── Iowa_Liquor_Data.xlsx      # Exam dataset (~23 MB)
    │   └── Old_Stores.xlsx            # Exam dataset (~20 MB)
    └── midterm/
        └── take_home/
            └── MT_take_home.ipynb     # Midterm exam (alternate version)
```

## Technology Stack

- **Language:** Python 2 (uses `urllib2`, `print` without parentheses)
- **Primary format:** Jupyter Notebooks (`.ipynb`)
- **Key libraries:**
  - `pandas`, `numpy` - Data manipulation
  - `matplotlib`, `seaborn` - Visualization
  - `scikit-learn` - Machine learning (PCA, LDA)
  - `quandl` - Financial data API
  - `tweepy` - Twitter API
  - `BeautifulSoup` (bs4) - Web scraping

## Development Workflow

### No formal build/test/lint pipeline

This is a coursework project with no:
- `requirements.txt` or `pyproject.toml`
- Test suite or testing framework
- Linting or formatting configuration
- CI/CD pipeline
- Makefile or build automation

### Running the code

All analysis is in Jupyter Notebooks. To run:
```bash
jupyter notebook <notebook_name>.ipynb
```

The standalone script can be run with:
```bash
python Stock_Data.py
```

## File Naming Conventions

- **Notebooks:** Title_Case_With_Underscores (e.g., `Stock_Analysis.ipynb`)
- **Python scripts:** Title_Case (e.g., `Stock_Data.py`)
- **Variables in code:** Mixed camelCase and snake_case (no enforced standard)
- **"Feeler" notebooks** are exploratory/experimental iterations

## Git Conventions

- Commit messages follow the pattern: `<Category> - <Action> <filename>`
  - Examples: `Project 2 - Added Stock_Analysis.ipynb`, `Exam - Added MT_take_home.ipynb`
- Categories used: `Project 1`, `Project 2`, `Exam`
- Repository has 12 historical commits (Jan-May 2017)

## Security Warnings

**Hardcoded credentials exist in the repository:**
- Quandl API key in `Stock_Data.py` (line 6)
- Twitter API credentials (consumer key, consumer secret, access token, access secret) in `Beginning_Tweets_Analysis.ipynb`

Do NOT expose, copy, or log these credentials. If modifying these files, use environment variables or a `.env` file instead of hardcoded values.

## Key Considerations for AI Assistants

1. **Python version:** Code was written for Python 2. If making changes, be aware of Python 2 vs 3 incompatibilities (e.g., `urllib2` -> `urllib.request`, `print` statements -> `print()` functions).
2. **Large binary files:** Excel files (~43 MB total) are committed directly. Avoid adding more large binaries; suggest `.gitignore` or Git LFS if needed.
3. **No `.gitignore`:** The repository lacks a `.gitignore` file. Be careful not to commit temporary files, `__pycache__/`, `.ipynb_checkpoints/`, or `.env` files.
4. **Notebook outputs:** Notebooks contain embedded outputs (plots, data tables). Cell outputs can be large and inflate file sizes.
5. **No dependency management:** Dependencies must be inferred from import statements. If adding new dependencies, consider creating a `requirements.txt`.
6. **Educational context:** This is student coursework, not production code. Changes should preserve the educational intent and not over-engineer solutions.
