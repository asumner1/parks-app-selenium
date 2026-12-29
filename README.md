# Parks map search

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and run these commands from the project directory.

```sh
uv sync --locked
uv run --locked python selenium_testing.py
```

The script asks whether to skip Selenium.

- Choose **Y** to process `~/selenium-test/park_maps.csv`. To try the included sample, run `mkdir -p ~/selenium-test` and `cp -n park_maps.csv ~/selenium-test/` first.
- Choose **N** to open Chrome, search the National Park Service site and write new results in `~/selenium-test`. This replaces existing output files.

On macOS, install Chrome normally. The optional `install-selenium.sh` script is for x86-64 Linux machines with apt. It upgrades system packages and downloads Chrome and ChromeDriver.
