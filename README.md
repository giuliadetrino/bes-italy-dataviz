# bes-italy-dataviz

An interactive Streamlit dashboard for comparing well-being across Italian provinces using 14 indicators from ISTAT. Select a province, adjust the weights assigned to seven dimensions of well-being, and explore how its score and ranking change.

The seven dimensions are **Health, Education, Employment, Economy, Environment, Services, and Safety**.

## Dashboard views

| View | What you can explore |
|---|---|
| **Province ranking** | Highlight a province and see its score and position under the selected weights. |
| **Province profiles** | Compare two provinces across all seven dimensions and inspect the original indicator values. |
| **Ranking changes** | See how many positions each province gains or loses compared with the equal-weight ranking. |

## Team contributions

| Team member | Contribution |
|---|---|
| **Giulia De Trino** | Extracted the environment and safety indicators. Integrated the calculation modules and the three views into the Streamlit dashboard, added the seven weight controls, and documented how to rebuild the dataset and run the app. |
| **Anna Luna Orso** | Extracted the health and education indicators. Manually checked the NEET normalization, Education score, and equal-weight composite index for Turin and documented the calculations. |
| **Federico Borghesi** | Extracted the employment indicators (ages 20–64 and 15–29), implemented area aggregation and weighted index calculation in src/indice.py, and built the province profile comparison view in viste/profili.py. |
| **Giovanni Margiacchi** | Extracted the economy and services indicators. Checked that province identifiers in his extract matched those in the environment and safety extract so the datasets could be joined by province. |

## Demo video

[`docs/demo.mp4`](docs/demo.mp4) (88 seconds, no audio, English captions) shows the main interaction: Roma and Torino start one place apart with equal weights; raising the weight of Education and training to 100 moves Roma from 43rd to 11th and Torino from 44th to 32nd.

## Presentation slides

[`docs/Presentazione_dataviz.pptx`](docs/Presentazione_dataviz.pptx) contains the slides for the final presentation, with speaker notes and sources. A PDF copy is available in [`docs/Presentazione_dataviz.pdf`](docs/Presentazione_dataviz.pdf).

## Data source

The project uses the **2025 edition of ISTAT BES dei Territori**, with **2023** as the reference year. The source data cover 107 provinces. The composite ranking includes the 105 provinces with complete scores across all seven dimensions.

| Source file | Contents |
|---|---|
| `data/raw/Indicatori_per_provincia_sesso_ed.2025.xlsx` | Provincial indicator values used to extract the 2023 observations. |
| `data/raw/Metadati_IT_ed.2025.xlsx` | Indicator descriptions and units of measurement. |

Source: ISTAT, *BES dei territori*, 2025 edition — https://www.istat.it/notizia/bes-dei-territori-edizione-2025/

### Indicators

| Area | Code | Indicator (ISTAT name) | Unit | Direction |
|---|---|---|---|:---:|
| Health | `01SAL001` | Life expectancy at birth (*Speranza di vita alla nascita*) | years | + |
| Education | `02IST003P-N22` | Tertiary qualifications, ages 25–39 (*Laureati e altri titoli terziari*) | % | + |
| Education | `02IST006-N22` | Young people not in employment, education or training, NEET (*Giovani che non lavorano e non studiano*) | % | − |
| Employment | `03LAV001-N22` | Employment rate, ages 20–64 (*Tasso di occupazione*) | % | + |
| Employment | `03LAV003P-N22` | Youth employment rate, ages 15–29 (*Tasso di occupazione giovanile*) | % | + |
| Economy | `04BEC001P` | Average disposable income per person (*Reddito medio disponibile pro capite*) | EUR | + |
| Economy | `04BEC002P` | Average annual pay of employees (*Retribuzione media annua dei lavoratori dipendenti*) | EUR | + |
| Environment | `10AMB008` | Urban green space (*Disponibilità di verde urbano*) | m² per resident | + |
| Environment | `10AMB017` | Separate collection of municipal waste (*Raccolta differenziata dei rifiuti urbani*) | % | + |
| Services | `12SER002P` | Specialist doctors (*Medici specialisti*) | per 10,000 residents | + |
| Services | `12SER020` | Ultrafast fixed broadband coverage (*Copertura della rete fissa di accesso ultra veloce a internet*) | % | + |
| Safety | `07SIC004P` | Reported home burglaries (*Denunce di furto in abitazione*) | per 100,000 residents | − |
| Safety | `07SIC005P` | Reported pickpocketing (*Denunce di borseggio*) | per 100,000 residents | − |
| Safety | `07SIC006P` | Reported robberies (*Denunce di rapina*) | per 100,000 residents | − |

`+` means a higher value is better; `−` means a lower value is better.

## Data preparation

Every transformation is done in Python in `src/`, so the dataset can be rebuilt from the two raw workbooks.

1. **Reading** (`src/lettura_istat.py`). Only the total for both sexes (`SESSO = Totale`) and provincial units are kept: ISTAT codes in the form `NN-NN-NNN`, excluding national and regional totals ending in `000`. The four former Sardinian provinces (`05-21-107` to `05-21-110`) are removed so that each territory is counted once. This leaves 107 provinces.
2. **Extraction** (`src/salute_istruzione.py`, `src/lavoro.py`, `src/economia_servizi.py`, `src/ambiente_sicurezza.py`). Each script selects its indicators and the 2023 column, converts ISTAT text values to numbers (decimal comma to decimal point; `....` = not available, stored as missing), and assigns each indicator its area and direction.
3. **Combination and checks** (`src/prepara_dataset.py`). The four extracts are joined into `data/elaborati/bes_2023.csv`: 1,498 rows (107 provinces × 14 indicators), no duplicate province–indicator pairs, the same province codes for every indicator. Missing values are kept, not imputed: Bolzano/Bozen has no broadband figure and Sud Sardegna has no data for the three crime indicators. Coverage per indicator is saved to `data/elaborati/copertura.csv`.
4. **Normalization** (`src/normalizzazione.py`). Each indicator is rescaled to 0–100 with min–max scaling over all available provincial values: `100 × (x − min) / (max − min)` for `+` indicators and `100 × (max − x) / (max − min)` for `−` indicators.
5. **Area scores and index** (`src/indice.py`). An area score is the simple mean of its normalized indicators, and is missing if any of them is missing. The well-being index is the weighted mean of the seven area scores, using the slider weights divided by their sum. Only the 105 provinces with all seven area scores are ranked.
6. **Ranking** (`src/posizioni.py`). Provinces are ranked on the full-precision index; exact ties share the same position (1, 1, 3). Values are rounded only for display.

## Limitations and assumptions

- **One year.** All observations refer to 2023, so the ranking is a snapshot, not a trend.
- **Partial view of well-being.** Fourteen indicators cover only part of the BES framework. The composite index, equal weights as the baseline and min–max scaling are the team's analytical choices, not an official ISTAT index.
- **Urban green space covers provincial capitals only**, not the whole province.
- **Outliers stretch the scale.** Min–max scaling depends on the observed extremes. Isernia reports 1,022.1 m² of urban green space per resident; the median of 25.7 m² therefore maps to only 2.2 points out of 100.
- **Safety uses reported crime.** Offences not reported to the police are not captured.
- **Two provinces are excluded** from the ranking because of missing data: Bolzano/Bozen and Sud Sardegna (105 of 107 ranked).

## Run the dashboard locally

The commands below are for **Windows PowerShell**. After cloning the repository, open PowerShell in the `bes-italy-dataviz` folder containing `app.py` and `requirements.txt`. Run all commands from that folder.

### 1. Set up the Python environment

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### 2. Rebuild the 2023 dataset

Check that both Excel workbooks listed under **Data source** are present in `data/raw/`. Run the four extraction scripts, then combine their outputs:

```powershell
python src/salute_istruzione.py
python src/lavoro.py
python src/economia_servizi.py
python src/ambiente_sicurezza.py
python src/prepara_dataset.py
```

The combined dataset is saved to `data/elaborati/bes_2023.csv`.

### 3. Launch the dashboard

```powershell
python -m streamlit run app.py
```

Open the local URL printed in the terminal. Select a province in the ranking and move a weight slider to see how its score and position change. At least one weight must be positive. Restoring equal weights returns the dashboard to the baseline ranking.

## Manual validation — Turin (2023)

Anna Luna Orso checked three stages of the calculation for **Torino (Turin)**, ISTAT code `01-01-001`.

### 1. NEET indicator normalization

The NEET indicator (`02IST006-N22`) measures the percentage of young people who are not in employment, education, or training. A lower rate corresponds to a higher normalized score.

| Value used in the calculation | NEET rate |
|---|---:|
| Turin | 12.0% |
| Minimum in the dataset | 5.2% |
| Maximum in the dataset | 33.8% |

```text
NEET score = 100 × (maximum − Turin rate) / (maximum − minimum)
           = 100 × (33.8 − 12.0) / (33.8 − 5.2)
           ≈ 76.223776
```

The manual result matched the normalized score produced by Python to six decimal places.

### 2. Education area score

The Education score is the arithmetic mean of two normalized indicator scores.

| Education indicator | Normalized score for Turin |
|---|---:|
| Tertiary education among people aged 25–39 | 58.974359 |
| Young people not in employment, education, or training | 76.223776 |

```text
Education score = (58.974359 + 76.223776) / 2
                ≈ 67.599068
```

### 3. Equal-weight composite index

With equal weights, each area contributes one seventh of the composite index. The area scores below are displayed to six decimal places.

| Area | Normalized score for Turin |
|---|---:|
| Health | 65.789474 |
| Education | 67.599068 |
| Employment | 66.176994 |
| Economy | 58.897396 |
| Environment | 27.342761 |
| Services | 55.820228 |
| Safety | 45.557236 |

The manual index was compared with the output of `calcola_punteggi_aree()` and `calcola_indice()` in `src/indice.py`. The Python calculation used the `punteggio` column from `data/elaborati/bes_2023_normalizzato.csv`, seven equal weights, and `solo_complete=True`.

| Measure | Result |
|---|---:|
| Manual composite index | 55.311879 |
| Python composite index | 55.311879 |
| Absolute difference | < 0.00001 |

**Result: passed.** The two calculations agreed within the specified tolerance.

## Final verification

### Education-only scenario

Education was set to **100** and all six other weights to **0**. With these settings, each province’s composite index equals its Education score.

| Check | Result |
|---|---|
| Turin’s displayed index | **Passed.** The dashboard displayed **67.60**, matching the manually calculated Education score of **67.599068** rounded to two decimal places. |
| Province ranking | **Passed.** The dashboard ranking matched the descending order of Education scores for all 105 eligible provinces. |

### Province profiles and ranking changes

| Check | Result |
|---|---|
| Province profiles | **Passed.** The indicator values displayed for the two selected provinces matched their 2023 source data. |
| Ranking changes | **Passed.** The displayed gain or loss matched `initial position − updated position`. A move from 10th to 7th corresponds to a gain of `+3`. |
| Equal-weight reset | **Passed.** After equal weights were restored, every province showed a change of `0` positions. |

### Reproducibility on a second computer

**Passed.** Starting from a fresh clone on a second computer, the team regenerated the dataset and successfully opened all three dashboard views.