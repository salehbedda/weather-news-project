# Weather & News Data Integration

A small Python project that combines weather observations and news headlines from external REST APIs, transforms the responses into structured records, and generates a temperature visualization.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## Overview

The notebook demonstrates API integration, JSON processing, environment-based configuration and basic visualization. It requests current weather for New York, London, Tokyo, Sydney and Mumbai, then uses the country code returned by the weather service to request up to three news headlines.

## Data flow

```mermaid
flowchart LR
    A["City list"] --> B["OpenWeatherMap API"]
    B --> C["Weather response and country code"]
    C --> D["NewsAPI"]
    C --> E["Transform and combine"]
    D --> E
    E --> F["JSON export"]
    E --> G["Temperature chart"]
```

The notebook catches HTTP request exceptions per city and continues processing the remaining cities. Available records depend on API access, response formats and rate limits.

## Tech stack

Python · Requests · python-dotenv · Pandas · Matplotlib · Jupyter

## Repository structure

```text
.
├── main.ipynb
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Setup

The notebook was developed with Python 3.11. The requirements file is based on the dependency versions recorded in its saved installation output.

```bash
git clone https://github.com/salehbedda/weather-news-project.git
cd weather-news-project
python -m venv .venv
```

Activate the environment (Windows PowerShell: `.venv\Scripts\Activate.ps1`; macOS/Linux: `source .venv/bin/activate`), then:

```bash
python -m pip install -r requirements.txt
jupyter notebook main.ipynb
```

Copy `.env.example` to `.env` locally and supply credentials from [OpenWeatherMap](https://openweathermap.org/api) and [NewsAPI](https://newsapi.org/). Never commit credentials.

**Before running with real credentials:** the original notebook contains a debug cell that prints API keys. Its saved output has been removed from the current version, but the source code is retained pending review. Remove those print statements, change the weather endpoint to HTTPS, and ensure errors do not expose credentials before executing or sharing notebook outputs. Any previously exposed keys should be revoked and replaced.

## Expected outputs

- `weather_news_data.json`: city, country code, temperature in Celsius, weather description and up to three headlines per successful request.
- `temperature_visualization.png`: a bar chart comparing current temperatures of the returned cities.

These files are generated locally and excluded from version control. No current API results or successful end-to-end run have been verified in this review.

## Limitations and future work

- Use HTTPS and explicit timeouts for all requests.
- Avoid logging credentials or full authenticated request URLs.
- Validate API responses, handle empty results and unsupported country codes, and add rate-limit-aware retries.
- Add tests with mocked API responses and separate collection, transformation and visualization into reusable modules.

## Author

Saleh Gamal Bedda · [GitHub](https://github.com/salehbedda) · [LinkedIn](https://www.linkedin.com/in/salehbedda/)
