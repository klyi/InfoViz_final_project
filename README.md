<div align="center">

# Movie Explorer

**Explore the relationship between movie budgets, box-office revenue, and the films behind the numbers.**

Vega-Lite · Python / pandas · Coordinated interactive views

**3,401 movies · 1936–2019 · 5 linked charts**

[Open the visualization](index.html) · [View the dataset](data/movies_data.csv) · [See preprocessing](helper/data_mgmt/pre_processing.ipynb)

</div>

![Movie Explorer dashboard with budget-versus-revenue scatterplots, a release-date timeline, and distributor and rating counts](docs/images/movie-explorer-current.png)

## The idea

A movie's budget tells only part of its story. Movie Explorer brings production budgets, worldwide and domestic revenue, release dates, genres, distributors, and MPAA ratings into one coordinated dashboard. Select a period or a group of films and examine how the other views respond.

Primary implementation and portfolio maintenance by **Katherine Yi**. Originally developed for **COMP30750: Information Visualization**, March 2023. [Project history and collaborator note](docs/project-history.md).

## See it in action

![Excerpt from the original Movie Explorer demonstration showing dashboard interactions](docs/images/movie-explorer-demo.gif)

*GIF excerpt from the original recording. The hero screenshot above was rendered from the updated specification with the bundled CSV.*

## What you can explore

| View | What it shows | How to interact |
| --- | --- | --- |
| Worldwide revenue | Production budget versus worldwide gross | Hover for movie details; drag to brush a region |
| Domestic revenue | Production budget versus domestic gross | Compare the same budget range across markets |
| Release-date timeline | Movie releases over time, colored by genre | Drag to select a time window |
| Top distributors | Ten highest-ranked distributors by movie count in the selected subset | Click a bar; Shift-click to select multiple distributors |
| MPAA ratings | Movie counts by rating, ranked within the selected subset | Click a bar; Shift-click to select multiple ratings |

The genre legend emphasizes the selected genre in the scatterplots and feeds the bar-chart filters. Selections do not all propagate identically: the specification combines filtering, dimming, and aggregation in different layers.

**Try this workflow:** select 2000–2010 on the timeline, inspect the leading distributors, select one distributor, then choose an MPAA rating. Hover over individual films to compare their budgets and revenue. Double-click clears the scatterplot brush; use **Reset selections** in the local viewer to reset the entire view.

## Why these charts?

- **A logarithmic budget axis** spreads out lower-budget films that would otherwise cluster together.
- **Repeated scatterplots** keep the worldwide and domestic comparisons consistent while reducing duplicated chart definitions.
- **A release-date tick plot** reveals the distribution of releases while serving as a temporal selector.
- **Ranked horizontal bars** make distributor and rating counts easy to compare.
- **Mean reference lines** provide context for revenue. The rule and label now share the same filtered aggregation.

## How the data flows

```mermaid
flowchart TD
    A["TidyTuesday movie_profit.csv"] --> B["Python / pandas preprocessing"]
    B --> C["movies_data.csv"]
    C --> D["Vega-Lite specification"]
    D --> E["Budget and revenue views"]
    D --> F["Release-date timeline"]
    D --> G["Distributor and rating counts"]
    E --> H["Selection predicates"]
    F --> H
    G --> H
    H --> I["Filter, dim, and aggregate chart layers"]
    I --> E
    I --> F
    I --> G
```

The preprocessing notebook reads the [TidyTuesday dataset from October 23, 2018](https://github.com/rfordatascience/tidytuesday/tree/master/data/2018/2018-10-23), extracts a `year` column, parses release dates, fills missing ratings with `Unrated`, and renames the revenue fields. It writes the processed CSV used by the visualization.

| Field | Meaning |
| --- | --- |
| `movie` | Movie title |
| `release_date`, `year` | Release date and extracted year |
| `production_budget` | Production budget in USD |
| `Worldwide_Gross_USD` | Worldwide box-office gross in USD |
| `Domestic_Gross_USD` | Domestic box-office gross in USD |
| `genre`, `distributor`, `mpaa_rating` | Movie categories used for grouping and selection |

The exported index column has been removed; all 3,401 movie records are preserved.

## Run locally

From the extracted project folder, run:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Open **http://localhost:8000**. The viewer loads the bundled CSV, so it works before you upload the reorganized files to GitHub. Chart libraries are loaded from version-pinned CDN URLs and require an internet connection. Stop the server with Ctrl+C.

Do not open `index.html` by double-clicking it: browsers generally block the local JSON and CSV fetches under `file://`.

### Open in Vega Editor

Paste `prj.vl.json` into [Vega Editor](https://vega.github.io/editor/). Its CSV URL points to `data/movies_data.csv` in the GitHub repository. **Upload the new folder structure first** for that URL to work, or replace the URL with data accessible to the editor. The local viewer overrides this URL with the bundled CSV path.

### Recreate the processed data

```bash
python -m venv .venv
```

Activate with `source .venv/bin/activate` on macOS/Linux or `.\.venv\Scripts\Activate.ps1` in Windows PowerShell, then run:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open `helper/data_mgmt/pre_processing.ipynb` and run its cells. Launch Jupyter from the project root or a folder inside it. The notebook locates the root through `prj.vl.json`, writes to `data/movies_data.csv`, and omits the CSV index. `helper/data_mgmt/data_checks.ipynb` reads that same local file. Preprocessing downloads the original TidyTuesday data and requires internet access.

The requirements file pins the notebook environment's direct dependencies; it is not a complete transitive lockfile or a reconstruction of the 2023 environment.

## Repository guide

| Path | Purpose |
| --- | --- |
| `index.html` | Local browser viewer with a reset control |
| `prj.vl.json` | Modernized final Movie Explorer specification |
| `data/movies_data.csv` | Processed movie data |
| `helper/data_mgmt/pre_processing.ipynb` | Data preparation and CSV export |
| `helper/data_mgmt/data_checks.ipynb` | Exploratory data checks |
| `helper/` | Individual chart prototypes and data-management notebooks |
| `experiments/` | Earlier combined-chart and mortality-mapping experiments |
| `docs/design-documentation.md` | Updated portfolio design notes |
| `docs/project-history.md` | Historical collaborator note |
| `docs/validation.md` | Validation performed and remaining limits |
| `docs/images/` | Current screenshot and historical demonstration visuals |
| `requirements.txt` | Pinned direct notebook dependencies |

The original submitted PDF and full recording are retained in your original project ZIP, rather than duplicated in this portfolio package. The concise design notes replace the PDF as the maintained project documentation.

## Scope and limitations

- **This is a historical dataset.** It is not a live catalog or current box-office feed, and it does not represent every movie released in the covered years.
- **The scatterplots exclude high-revenue outliers:** both worldwide and domestic gross must be below $1 billion. Budget axes use a fixed $220,000–$200 million domain; revenue axes use a fixed $0–$1 billion domain.
- **View populations differ.** The revenue cutoff is applied to the scatterplot and mean-rule layers, rather than globally to every chart. Counts elsewhere may include films absent from the scatterplots.
- **Gross revenue is not profit.** The dashboard does not account for marketing, distribution, revenue sharing, or inflation.
- **Counts measure dataset representation.** A distributor's movie count is not evidence of profitability or market share.
- **The layout is fixed-width.** It was designed for desktop exploration and needs work for smaller screens and keyboard accessibility.

## Data and privacy

The main viewer loads the bundled public CSV, while standalone specifications use public data URLs; they contain no authentication flow, private upload workflow, or database backend. Rendering in an online editor makes requests to external services, including GitHub for the dataset. The local viewer still loads chart libraries from a CDN. Review notebook code before running it.

## Next steps

- Add keyboard interaction and automated browser workflow checks.
- Vendor browser dependencies if fully offline use is needed.
- Improve responsive sizing, accessibility, currency formatting, and reset controls.
- Explore revenue comparisons and aggregated release trends over time.

## Credits

**Primary implementation and portfolio maintainer:** Katherine Yi  
**Course:** COMP30750: Information Visualization  
**Instructor:** Dr. Ryan Colm  
**Project date:** March 2023

Data sourced through [TidyTuesday](https://github.com/rfordatascience/tidytuesday/tree/master/data/2018/2018-10-23). Visualization built with [Vega-Lite](https://vega.github.io/vega-lite/); preprocessing uses [pandas](https://pandas.pydata.org/).
