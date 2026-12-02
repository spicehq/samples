# Python Samples

## Requirements

Python 3.11+ and [uv](https://docs.astral.sh/uv/). `pyproject.toml` declares the packages (matplotlib, pandas, spicepy) and `uv.lock` pins them.

Install the locked packages:

```bash
uv sync --locked
```

Run a script with `uv run`, for example `uv run gas_usage.py <api-key>`.

Pass your API key to to each script as its first argument. Get a free API key from [spice.ai](https://spice.ai).

## Snippets

The `snippets` folder contains sample templates. The API key should be replaced for use.
