<div align="center">
  👋 Hi, everyone!
    <br>
    We are <b>BEM Lab, Westlake University.</b>
</div>

<p align="center">
  You can get to know us better through the following channels👇
  <br>
  <a href="https://bem.lab.westlake.edu.cn/">
    <img src="https://img.shields.io/badge/Website-%231e37ff?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://www.apache.org/licenses/LICENSE-2.0">
    <img src="https://img.shields.io/badge/Apache License, Version 2.0-blue?style=for-the-badge"></a>
</p>

<div align="center">
  <img src="./README-materials/overview.png" alt="DES-DataAlchemy overview" height="400">
</div>

# DES-DataAlchemy: Extract the physicochemical property data of DES from the literature.

The toolkit consists of two independent yet composable modules:

- **`structured_data_extraction`** — a pipeline that screens PDFs, extracts DES formulations and properties (e.g., viscosity and temperature) into JSON, and exports them as clean tables.
- **`dataset_pretreatment`** — a data-cleaning pipeline that standardizes records, assigns canonical compound IDs and SMILES via PubChem, resolves missing values, and removes duplicates.

## Quick Start

### 1. Install dependencies

Python 3.11+ is required by the pinned dependencies (`pandas` and `numpy` require >=3.11); the project was developed and verified with Python 3.13.11.

```bash
python -m pip install -r requirements.txt
```

> Better to install a Jupyter frontend.

### 2. Put your API keys in `structured_data_extraction/.env`

Stage 1 needs three third-party API keys (Stage 2 needs no API key, only network access for PubChem). Fill in `structured_data_extraction/.env` (see [API Keys](#api-keys) for where to apply for each key):

```env
DEEPSEEK_API_KEY=your_deepseek_key
QWEN_API_KEY=your_qwen_key
VISION_AGENT_API_KEY=your_landingai_key
```

> The repository ships a `.env` with demo/test keys; replace them with your own and never commit real keys.

### 3. Configure the target property

Edit `structured_data_extraction/configs/config.yaml`. For the default viscosity/temperature workflow:

- Set `json_filter.targe_property`, `json_to_table.targe_property`, and `table_clean.targe_property` to the **same** property name present in `LLMprompt/extraction_schema.json` (e.g. `viscosity`).
- Set `json_filter.condition_vars` and `json_to_table.condition_vars` to the same list (e.g. `['temperature']`, or `[]` if the property has no condition variable).
- Note the key is literally `targe_property` (missing the `t`) — this typo is intentional; do not rename it.
- The bundled `config.yaml` defaults to `pi_star`, while the bundled schema and prompts target `viscosity` + `temperature`. Align them before running steps 02–10 (see [Switching the target property](#switching-the-target-property)).

### 4. Run Stage 1 (PDF → cleaned tables)

Place your PDFs in `structured_data_extraction/data/pdf-pool/`, then run the scripts in order:

```bash
python structured_data_extraction/src/00_rename_pdf_main.py   # DOI rename, move into data/input/
python structured_data_extraction/src/01_as_prescreening_main.py
python structured_data_extraction/src/02_si_screening_main.py
python structured_data_extraction/src/03_si_selector_main.py
python structured_data_extraction/src/04_main_screening_main.py
python structured_data_extraction/src/05_main_selector_main.py
python structured_data_extraction/src/06_mining_pdf_main.py
python structured_data_extraction/src/07_json_filter.py
# optional: review/correct extractions in the browser UI (http://127.0.0.1:7880)
python structured_data_extraction/src/08_visualizer_revisable.py
python structured_data_extraction/src/09_json_to_table_main.py
python structured_data_extraction/src/10_table_clean.py
```

Cleaned tables are written to `structured_data_extraction/data/output/`.

### 5. Run Stage 2 (cleaned tables → deduplicated dataset)

1. Edit `dataset_pretreatment/configs/pretreatment_config.json` (`RAW_DATASET_NAME`, `PROPERTY`, `STATE_VAR`, `REFERENCE`, `PROXY_URL`).
2. Copy the cleaned table (e.g. `viscosity_cleaned.xlsx`) into `dataset_pretreatment/data/input/`.
3. Run the notebooks `00` → `01` → `02` **on the same day** (filenames are timestamped with `%y%m%d`). Open `dataset_pretreatment/src/` in VS Code or JupyterLab with the `data_alchemy` environment selected, or install the CLI frontend (`python -m pip install notebook`) and launch:

```bash
jupyter notebook dataset_pretreatment/src/
```

The deduplicated dataset is written to `dataset_pretreatment/data/output/`.

## Repository Structure

```text
DES-DataAlchemy/
├── structured_data_extraction/     # Stage 1: LLM-based extraction from PDFs
│   ├── configs/                    # Pipeline configs (config.yaml, unit/condition mappings)
│   ├── LLMprompt/                  # Prompts and extraction schema
│   ├── src/                        # Step 00–10 scripts and helpers
│   └── .env                        # API keys (replace with your own)
├── dataset_pretreatment/           # Stage 2: dataset normalization and deduplication
│   ├── configs/                    # Dataset config (property, state variable, reference)
│   └── src/                        # Step 00–02 notebooks and helpers
├── README-materials/               # Images and materials for this README
└── requirements.txt                # Python dependencies
```

## API Keys

| Service | Used by | Where to get a key | `.env` variable |
| --- | --- | --- | --- |
| DeepSeek | Step `01` (application-scenario extraction) | Sign up at [platform.deepseek.com](https://platform.deepseek.com), open **API Keys** and create a key (API is billed; top up first) | `DEEPSEEK_API_KEY` |
| Qwen (Alibaba Cloud Model Studio / DashScope, compatible-mode API) | Steps `02` and `04` (SI / main-text screening) | Log in at [bailian.console.aliyun.com](https://bailian.console.aliyun.com) (Model Studio / 百炼, formerly DashScope), activate the service and create an **API Key** | `QWEN_API_KEY` |
| LandingAI ADE / Vision Agent | Step `06` (PDF parse + structured extraction) | Register at [landing.ai](https://landing.ai), open the LandingAI ADE / Vision Agent console and create an **API Key** | `VISION_AGENT_API_KEY` |
| Crossref | Step `00` (DOI metadata lookup) | No key required (public API) | — |
| PubChem | Stage 2, notebook `00` (compound ID/SMILES lookup) | No key required (public API; network access needed) | — |

Steps `03`, `05`, `07`, `09`, `10` and the review UI `08` run locally and require no API key.

**How keys are loaded.** `structured_data_extraction/src/app_configs.py` loads `structured_data_extraction/.env` and reads the variable name configured by each step's `api_key_env` in `configs/config.yaml`. Edit `structured_data_extraction/.env` (UTF-8, one `KEY=value` per line, no spaces or quotes) and re-run the step. The LandingAI SDK reads `VISION_AGENT_API_KEY` directly from the environment.

Model names, endpoints, timeouts, concurrency (`max_workers`), and all input/output paths are also configured in `structured_data_extraction/configs/config.yaml`.

## Stage 1: Structured Data Extraction

### Input layout

- `structured_data_extraction/data/pdf-pool/` — drop newly downloaded PDFs here **before** running step `00`.
- `structured_data_extraction/data/input/` — PDFs with final filenames. Step `00` extracts DOIs from PDFs in `pdf-pool/`, queries Crossref, renames them and moves them here (deduplicating against existing DOIs). If you skip step `00`, place already-named PDFs directly in `data/input/`.

### Pipeline steps

| Step | Script | What it does / output |
| --- | --- | --- |
| 00 | `00_rename_pdf_main.py` | Extract DOI from `data/pdf-pool/`, query Crossref, rename and move PDFs into `data/input/`; failures stay in `pdf-pool/` and are listed in `failed_pdfs.txt`. No API key. |
| 01 | `01_as_prescreening_main.py` | Extract DES application scenarios from each PDF (DeepSeek; PDF text cached under `data/in-out/as_extraction_pdf_text/`). Output `data/output/as_extraction_results.csv`. |
| 02 | `02_si_screening_main.py` | Screen whether DES property data are in the Supporting Information (Qwen). Output `data/output/si_screening_results.csv`. |
| 03 | `03_si_selector_main.py` | Copy PDFs marked `YES` by step `02` into `data/in-out/si_has_data/`. |
| 04 | `04_main_screening_main.py` | Screen whether the main text contains the target property data (Qwen). Output `data/output/main_screening_results.csv`. |
| 05 | `05_main_selector_main.py` | Copy PDFs marked `YES` by step `04` into `data/in-out/pdfs_for_extraction/`. |
| 06 | `06_mining_pdf_main.py` | Parse selected PDFs (`_00_parsed/`) and extract structured JSON against the schema (`_01_extracted/`) using LandingAI ADE. Failures are logged in `extract_failed_records.xlsx`. Resume-safe: files already parsed/extracted are skipped. |
| 07 | `07_json_filter.py` | Validate `des_entries` against `targe_property` and `condition_vars`; keep only valid entries. Output `.../_02_filtered/`. |
| 08 | `08_visualizer_revisable.py` | Gradio review app at `http://127.0.0.1:7880`: compare PDFs/parsed JSON with filtered JSON and save manual fixes to `.../_03_revised/`. |
| 09 | `09_json_to_table_main.py` | Convert filtered JSON into Excel: `<prop>_data.xlsx` (2–3 components), `<prop>_over3components.xlsx`, `<prop>_pure_compound.xlsx` under `data/output/`. By default reads `_02_filtered/`; point `json_to_table.json_files_dir` at `_03_revised/` to use manual fixes. |
| 10 | `10_table_clean.py` | Normalize units and compositions using `configs/unit_mappings.yaml` (property) and `configs/condition_mappings.yaml` (condition variables), writing `*_cleaned.xlsx` into `data/output/`. |

### Extraction schema and filtering rules

The extracted content is defined by [`extraction_schema.json`](./structured_data_extraction/LLMprompt/extraction_schema.json), covering DES components and molar ratios, measurement temperature, target property (configurable in [`configs/config.yaml`](./structured_data_extraction/configs/config.yaml)), and application scenario.

In saved JSON, entries live under `extraction.des_entries` (with a parallel `extraction_metadata.des_entries`).

Step `07` keeps only entries that pass all checks:

- `components` is a non-empty list.
- Each `condition_vars` field has a valid non-zero value **with** a non-empty unit.
- The `targe_property` field has a valid value; dimensionless properties (`alpha`, `beta`, `pi_star`) are stored as bare scalars and are exempt from the unit/non-zero check, while dimensional properties (e.g. `viscosity`) must have a non-zero value with a unit.

Step `10` leaves values unchanged (with a warning) when a unit is not listed in the mapping files; for dimensionless properties without a `<prop>_unit` column, unit normalization is skipped automatically.

### Switching the target property

The property name flows through both config and prompts/schema, so switching properties (e.g. `viscosity` → `alpha`) requires:

1. `structured_data_extraction/configs/config.yaml`: set `json_filter.targe_property`, `json_to_table.targe_property`, and `table_clean.targe_property` to the same name; keep `json_filter.condition_vars` and `json_to_table.condition_vars` identical (e.g. `['temperature']` for viscosity, `[]` for dimensionless properties).
2. `structured_data_extraction/LLMprompt/extraction_schema.json`: add/rename the property (and condition fields) inside `des_entries.items.properties` so the schema matches.
3. Prompts: `LLMprompt/main_screening_prompt.md` is written specifically for viscosity — update it when screening for another property; adjust `LLMprompt/si_screening_prompt.md` if needed.
4. `structured_data_extraction/configs/unit_mappings.yaml` / `condition_mappings.yaml`: add a section for the new property/condition if unit conversion is desired (otherwise values are kept as-is with warnings).

If the schema does not contain the configured `targe_property`, step `07` drops every entry.

## Stage 2: Dataset Pretreatment

### Configuration

Edit `dataset_pretreatment/configs/pretreatment_config.json` before running the notebooks:

| Key | Meaning |
| --- | --- |
| `RAW_DATASET_NAME` | Raw dataset filename inside `dataset_pretreatment/data/input/` (`.csv` or `.xlsx`). |
| `PROPERTY` | Target property column name (e.g. `viscosity`, `alpha`). |
| `STATE_VAR` | State-variable column name (e.g. `T` or `temperature`), or `null` if the property has none. |
| `REFERENCE` | Reference column name (Stage 1 outputs name it `origin`; use that or your own `ref` column). |
| `PROXY_URL` | HTTP(S) proxy for PubChem requests (e.g. `http://127.0.0.1:7897`); leave empty for direct connection. Set at the start of notebook `00`. |

### Expected raw dataset columns

The pipelines expect long-format DES rows with:

- Component names in `c1`, `c2`, `c3` (leave `c3` empty for 2-component DES).
- Component ratios in `x1`, `x2`, `x3`.
- The configured property column, plus optional state-variable and reference columns.
- Stage 1's `*_cleaned.xlsx` tables already follow this layout (with `origin` as reference).

### Notebooks

Run in order, on the **same day** (all intermediate/output filenames embed today's date `%y%m%d` via `dataset_pretreatment/src/configs.py`):

1. **`00_make_ids_map_table_main.ipynb`** — collect unique compound names from `c1`–`c3`, query PubChem (with retries) for `ismiles`, `uname`, and `cas`, then build the ID mapping table and a deduplicated by-product table. Outputs to `dataset_pretreatment/data/in_out/` (`<base>_<date>_ids-map-table.xlsx`, `<base>_<date>_by-product-table.xlsx`). You may manually fill missing identifiers before continuing.
2. **`01_add_ids_to_dataset.ipynb`** — join IDs onto the dataset as `c1_ismiles`, `c2_ismiles`, … and drop rows missing component SMILES. Output `data/in_out/<base>_<date>_with-ids.xlsx`.
3. **`02_dataset_deduplicate.ipynb`** — quality-check, detect duplicates on composition + IDs + state variable, fuse duplicate property measurements (mean), and export `dataset_pretreatment/data/output/<base>_<date>_deduplicated.xlsx`.

Quality summaries and duplicate details are written under `dataset_pretreatment/tmp_data/<base>/`.

## Data Availability

This repository does not distribute copyrighted PDFs or extracted datasets. Users are expected to provide their own literature corpus and to comply with the terms of the source publishers.

> Data directories (`data/`, `tmp_data/`) are excluded by `.gitignore`, so raw PDFs and datasets are never published with this repository.

## Contributing

We welcome contributions to DES-DataAlchemy! If you have suggestions, bug reports, or improvements, please open an issue or submit a pull request.

## License

This project is licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).
