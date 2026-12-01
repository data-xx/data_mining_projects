# Data Mining Projects

A collection of Jupyter Notebook projects demonstrating web scraping and data exploration with Python. The notebooks collect product information from Flipkart and Jiji, then parse the downloaded HTML for analysis or export.

## Projects

| Notebook | Website | Purpose |
| --- | --- | --- |
| [`flipkart_data_mining.ipynb`](flipkart_data_mining.ipynb) | Flipkart | Demonstrates fetching and parsing a Flipkart kitchen and cookware listing page. |
| [`jiji_data_mining.ipynb`](jiji_data_mining.ipynb) | Jiji | Demonstrates fetching and parsing Jiji mobile phone listings, including titles, prices, descriptions, locations, and listing attributes. |

## Technologies

- Python 3
- Jupyter Notebook
- Selenium
- Beautiful Soup
- Pandas
- NumPy
- urllib

## How It Works

Both notebooks follow a similar web-scraping workflow:

1. Install the required scraping packages.
2. Send an HTTP request with a browser-style `User-Agent` header.
3. Download the page HTML.
4. Parse it with Beautiful Soup.
5. Inspect listing elements and their attributes.

The Jiji notebook extracts listing containers and inspects individual advertisement elements. The Flipkart notebook connects to a category listing page and stores the retrieved response for further processing.

## Getting Started

### Prerequisites

- Python 3.10 or newer
- Jupyter Notebook or JupyterLab
- Internet access

### Installation

```bash
git clone https://github.com/data-xx/data_mining_projects.git
cd data_mining_projects
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter pandas numpy beautifulsoup4 selenium
jupyter notebook
```

On Windows, activate the virtual environment with:

```powershell
.venv\Scripts\activate
```

Open either notebook in Jupyter and run the cells in order:

- `flipkart_data_mining.ipynb`
- `jiji_data_mining.ipynb`

## Responsible Use

The websites and their HTML structures may change without notice. Before scraping or redistributing data:

- Review the website's terms of service and robots policy.
- Avoid excessive requests that could disrupt the service.
- Use appropriate request delays and identify your scraper responsibly.
- Do not publish personal or sensitive listing information.

## Repository Structure

```text
.
├── flipkart_data_mining.ipynb  # Flipkart scraping workflow
├── jiji_data_mining.ipynb      # Jiji mobile listings scraping workflow
└── .gitignore                  # Python, Jupyter, environment, and temporary files
```

## Possible Improvements

- Add pagination and configurable categories or search terms.
- Export extracted listings to CSV or JSON.
- Add schema validation and robust exception handling.
- Replace brittle CSS and HTML selectors with maintainable parsing rules.
- Cache raw responses for reproducible development.
- Add unit tests for parsing functions.

## License

No license has been specified for this repository. All rights are reserved unless a license is added.
