

A modular, autonomous smartphone recommendation and comparison agent powered by **Gemini 2.5 Flash**. The agent interprets a user's phone requirements, searches a local smartphone catalog, scores and ranks matching devices, and can look up specifications online when a requested model is not in the catalog.

## Overview

The Phone Recommendation Agent helps users choose a smartphone based on practical requirements such as:

- Maximum budget
- Minimum RAM
- Minimum storage
- Minimum battery capacity
- Gaming or general-use preferences
- Comparisons between specific phone models

It combines a local phone database, a deterministic scoring engine, external specification lookup, and a Gemini-powered agent loop.

## Key Features

- **Requirement-based recommendations:** Finds phones that best match the user's stated requirements.
- **Spec scoring:** Scores each catalog phone against four measurable criteria.
- **Budget-first tie-breaking:** When phones have equal scores, the lower-priced phone ranks first.
- **Phone comparisons:** Presents side-by-side comparisons when no phone achieves a complete match.
- **Web fallback:** Uses DuckDuckGo search to look up specifications for phone models not found in the local catalog.
- **Bounded agent loop:** Limits agent execution to three turns to keep the interaction controlled.
- **Interactive CLI:** Allows users to enter multiple phone-related queries in the terminal.
- **Unit tests:** Includes a test suite for the scoring engine.

## Technology Stack

| Technology / Package | Purpose |
|---|---|
| Python | Main application language |
| Gemini 2.5 Flash | Understands user requests and coordinates tool usage |
| `google-genai` | Google GenAI SDK |
| `duckduckgo-search` | Online specification lookup fallback |
| `pytest` | Running the unit tests |
| `rich` | Optional enhanced terminal output |

## Project Structure

```text
agent/
├── catalog.json          # Local phone database containing 8 models
├── scoring.py            # Spec-matching and tie-breaking engine
├── tools.py              # Tool definitions and API wrappers
├── agent.py              # Agent execution loop (MAX_TURNS = 3)
├── main.py               # Interactive CLI interface
└── tests/
    └── test_scoring.py   # Unit tests for the scoring engine
```

## System Architecture

The application follows a modular tool-based architecture.

1. The user enters a request through the command-line interface.
2. `main.py` passes the request to `agent.py`.
3. The Gemini-powered agent determines which tool is needed.
4. `tools.py` dispatches the requested operation.
5. For catalog searches, `scoring.py` evaluates phones using the data in `catalog.json`.
6. If a requested phone model is not in the catalog, the web lookup tool can retrieve its specifications through DuckDuckGo.
7. Tool results are returned to the agent.
8. The agent prepares a recommendation or comparison and returns it to the CLI.

```mermaid
flowchart TD
    U["User Input (CLI)"] --> M["main.py"]
    M --> A["agent.py"]
    A -->|"Tool request"| T["tools.py"]
    T -->|"Search catalog"| S["scoring.py"]
    S --> C["catalog.json"]
    T -->|"Unknown phone lookup"| D["DuckDuckGo Search"]
    C --> S
    S --> T
    D --> T
    T -->|"Tool result"| A
    A <-->|"Gemini 2.5 Flash API"| G["Google GenAI SDK"]
    A -->|"Final recommendation"| M
    M --> U
```

## Phone Catalog

The local catalog contains the following eight smartphone models:

| Phone | Brand | Price (INR) | RAM | Storage | Battery |
|---|---|---:|---:|---:|---:|
| Moto G64 5G | Motorola | ₹14,999 | 8 GB | 128 GB | 6,000 mAh |
| Realme Narzo 70 Pro | Realme | ₹17,999 | 8 GB | 128 GB | 5,000 mAh |
| Samsung Galaxy M35 5G | Samsung | ₹19,999 | 6 GB | 128 GB | 6,000 mAh |
| Redmi 13C 5G | Xiaomi | ₹10,999 | 4 GB | 128 GB | 5,000 mAh |
| iQOO Z9 Lite 5G | iQOO | ₹12,999 | 6 GB | 128 GB | 5,000 mAh |
| OnePlus Nord CE 4 Lite | OnePlus | ₹19,999 | 8 GB | 256 GB | 5,110 mAh |
| Samsung Galaxy A35 5G | Samsung | ₹26,999 | 8 GB | 256 GB | 5,000 mAh |
| Poco X6 5G | Poco | ₹22,999 | 12 GB | 256 GB | 5,100 mAh |

> Prices and specifications above represent the values in the project's local catalog. They should not be treated as live market prices.

## Scoring Engine

The scoring engine evaluates every phone against four criteria. Each satisfied criterion contributes one point, so the maximum score is **4**.

| Criterion | Condition | Score |
|---|---|---:|
| Price | `price_inr <= max_price` | +1 |
| RAM | `ram_gb >= min_ram_gb` | +1 |
| Storage | `storage_gb >= min_storage_gb` | +1 |
| Battery | `battery_mah >= min_battery_mah` | +1 |

### Ranking and tie-breaking

- Phones are ranked by their total score in descending order.
- If two or more phones have the same score, they are sorted by price in ascending order.
- This makes the lower-priced phone rank first when scores are tied.

### Example

For a request such as:

> I need a phone under ₹20,000 with at least 8 GB RAM and long battery life.

The agent can translate the measurable requirements into scoring criteria, search the catalog, and explain which phones satisfy the requirements. The exact result depends on the criteria extracted from the request.

## Agent Decision Flow

The agent uses the scoring results to decide how to respond.

| Condition | Agent behavior |
|---|---|
| A phone achieves 4/4 | Gives a direct recommendation with an explanation |
| The best available score is 3/4 | Provides a side-by-side Markdown comparison |
| The requested phone is not in the catalog | Calls `get_phone_specs_web()` for an online specification lookup |
| The maximum of 3 agent turns is reached | Summarizes the findings and asks the user to choose between trade-offs |

The agent's execution limit is configured as:

```python
MAX_TURNS = 3
```

## Installation and Setup

### Prerequisites

- Python installed and available from the terminal.
- A Gemini API key.
- Internet access for Gemini API requests and online specification lookups.

### 1. Open the project directory

In PowerShell:

```powershell
cd C:\Users\moham\Desktop\agent
```

### 2. Install dependencies

```powershell
pip install google-genai duckduckgo-search pytest
```

Optional dependency for enhanced terminal output:

```powershell
pip install rich
```

### 3. Configure the Gemini API key

Set the API key in PowerShell:

```powershell
$env:GEMINI_API_KEY = "your-api-key-here"
```

This sets the variable for the current PowerShell session. Set it again in a new terminal session when needed.

### 4. Run the application

```powershell
python main.py
```

## Running Tests

Run the test suite with pytest:

```powershell
python -m pytest tests/ -v
```

Alternatively, if the tests use Python's built-in `unittest` framework:

```powershell
python -m unittest discover -s tests -v
```

The project includes 13 scoring-engine tests in `tests/test_scoring.py`.

## Example Queries

Try entering queries such as:

```text
I need a phone under ₹20,000 with 8GB RAM and long battery life
Compare the best options for gaming under ₹15,000
What's the best phone with 256GB storage and AMOLED display?
Tell me about the OnePlus Nord CE 4 Lite vs Samsung Galaxy M35
```

## Main Modules

### `catalog.json`

Stores the local smartphone dataset used by the recommendation engine.

### `scoring.py`

Contains the specification-matching logic and ranking rules. It evaluates phones against the user's measurable requirements and applies the budget-first tie-breaker.

### `tools.py`

Defines the tools available to the agent and provides wrappers for operations such as catalog search and online phone-specification lookup.

### `agent.py`

Implements the Gemini-powered agent execution loop. It coordinates model responses, tool calls, and tool results, with a maximum of three turns.

### `main.py`

Provides the interactive command-line interface. It accepts user queries and displays the agent's final response.

### `tests/test_scoring.py`

Contains the unit tests for validating the scoring and ranking behavior.

## Limitations and Future Improvements

The current implementation uses a small local catalog of eight phones. Catalog-based recommendations are therefore limited to those models unless the online lookup tool is used.

Possible future improvements include:

- Expanding the phone catalog.
- Adding more comparison criteria, such as processor, display, camera, charging speed, and software support.
- Adding current price and availability checks from reliable sources.
- Introducing user preference weights for gaming, photography, battery life, and everyday use.
- Adding more tests for tool handling and agent behavior.
- Providing a graphical web interface in addition to the CLI.

## License

Add the project's chosen license here if the repository is intended for public distribution.
"""

output_path = "/mnt/data/Phone_Recommendation_Agent_Wiki.md"
pypandoc.convert_text(content, "md", format="md", outputfile=output_path, extra_args=["--standalone"])
print(f"Created: {output_path}")
