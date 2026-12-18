# Template Engine Application Bugs

This repository contains the replication package for our empirical study of bugs in template engine-based (TE) applications, including the curated bug datasets, coding guides, data analysis notebooks, prototype tools, and evaluation artifacts.

## 1. Repository Structure

```text
template-engine-bugs/
├── data/
├── DetectionAndRepair/
├── Extractor/
├── ToolEvaluation/
│   └── Github/
├── dataset_statistics.ipynb
├── relationship.ipynb
├── so_gh_comparison.ipynb
├── statistical_tests.ipynb
├── symptom-codebook.md
├── root cause-codebook.md
├── fix pattern-codebook.md
└── README.md
```

## 2. Datasets and Coding Guides

The `data/` directory contains the following datasets.

| File | Description |
| --- | --- |
| `so_questions.csv` | Stack Overflow questions used in the data collection process |
| `so_bugs.xlsx` | 1,004 manually characterized TE application bugs collected from Stack Overflow |
| `gh_bugs.xlsx` | 180 manually characterized TE application bugs collected from GitHub |
| `sample_368_from_8715_questions.xlsx` | 368 sampled questions used to examine the effects of the filtering criteria |

The following coding guides describe the categories, definitions, and labeling criteria used to characterize TE application bugs:

- [Symptom Codebook](symptom-codebook.md)
- [Root Cause Codebook](root%20cause-codebook.md)
- [Fix Pattern Codebook](fix%20pattern-codebook.md)

## 3. Reproducing the Data Analysis

### Environment Setup

Clone the repository and install the Python packages required for the data analysis:

```bash
git clone https://github.com/ROCK-SE/template-engine-bugs.git
cd template-engine-bugs

python -m pip install jupyter pandas numpy openpyxl
```

### Analysis Notebooks

| Notebook | Purpose |
| --- | --- |
| `dataset_statistics.ipynb` | Dataset statistics and descriptive analyses |
| `relationship.ipynb` | Analysis of relationships among symptoms, root causes, and fix patterns |
| `so_gh_comparison.ipynb` | Comparison of bug characteristics between the Stack Overflow and GitHub datasets |
| `statistical_tests.ipynb` | Statistical comparisons across template engines, host languages, data sources, and filtering criteria |

Launch Jupyter Notebook from the repository root:

```bash
jupyter notebook
```

Open the corresponding notebook and execute all cells sequentially to reproduce the analysis results. The notebooks load the datasets using paths relative to the repository root.

## 4. Jinja Syntax Error Detection and Repair Tool

The `DetectionAndRepair/` directory contains a rule-based prototype for detecting and repairing four types of Jinja syntax errors.

### Source Files

| File | Description |
| --- | --- |
| `detector.py` | Syntax error detection rules |
| `fixer.py` | Syntax error repair rules |
| `models.py` | Data structures used during detection and repair |
| `reporter.py` | Detection and repair result reporting |
| `main.py` | Tool entry point |
| `template_test/` | Example templates for testing the tool |

### Running the Tool

Navigate to the tool directory:

```bash
cd DetectionAndRepair
```

Set `J2_DIRECTORY_PATH` in `main.py` to the directory containing the Jinja templates to analyze. For example:

```python
J2_DIRECTORY_PATH = r"./template_test"
```

Run the tool:

```bash
python main.py
```

The tool processes `.j2` files in the specified directory and reports detected syntax errors and generated repairs.

## 5. Jinja Template Element Extractor

The `Extractor/` directory contains a static analysis-based prototype for extracting global variables, object schemas, tags, and filters from Jinja templates.

### Source Files

| File | Description |
| --- | --- |
| `analyzer.py` | Template analysis entry point |
| `variable_extractor.py` | Global variable and object schema extraction |
| `tag_extractor.py` | Template tag extraction |
| `filter_extractor.py` | Template filter extraction |
| `environment.py` | Template analysis environment |
| `source_elements.py` | Source-level template element analysis |
| `main.py` | Command-line interface |
| `metadata/` | Supporting metadata |
| `template_test/` | Example templates for testing the extractor |

### Running the Tool

From the repository root, install the dependencies:

```bash
python -m pip install -r Extractor/requirements.txt
```

Run the extractor on the example templates:

```bash
python -m Extractor.main Extractor/template_test \
    --output outputs/example
```

The extractor generates JSON files containing the extracted template elements and a `run_summary.json` file summarizing the analysis results.

The specified output directory must not already exist.

To view all supported command-line options:

```bash
python -m Extractor.main --help
```

## 6. Prototype Tool Evaluation

### Template Element Extractor Evaluation

The `ToolEvaluation/Github/` directory contains the real-world templates, manually established ground truth, and outputs of the three evaluated tools.

| File or Directory | Description |
| --- | --- |
| `sample_template/` | Templates collected from real-world GitHub projects |
| `gound_truth/` | Manually established ground truth |
| `extractor_outputs/` | Results generated by our extractor |
| `meta_outputs/` | Results generated by Jinja Meta API |
| `schema_outputs/` | Results generated by jinja2schema |
| `run_jinja_meta.py` | Batch evaluation script for Jinja Meta API |
| `run_jinja2schema.py` | Batch evaluation script for jinja2schema |

To run our extractor on the evaluation templates:

```bash
python -m Extractor.main ToolEvaluation/Github/sample_template \
    --output outputs/extractor_evaluation
```

To run the baseline tools:

```bash
python -m pip install jinja2schema

python ToolEvaluation/Github/run_jinja_meta.py \
    --output outputs/meta_evaluation

python ToolEvaluation/Github/run_jinja2schema.py \
    --output outputs/schema_evaluation
```

Use new output directories to preserve the original evaluation artifacts.

The generated outputs can be compared against the provided ground truth to examine the extraction results.
