# Contributing

Bug reports and pull requests are welcome.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Before you open a pull request

Run the script with a short prefix and check that it still finds and saves addresses:

```bash
python3 onion_generator ab -o test_keys
```

CI does the same on every pull request, on the oldest and newest supported Python version.

Keep pull requests focused on one change. If you want to change how keys are generated or how files are written, open an issue first so we can discuss it.

Found a security problem? Don't open an issue, see [SECURITY.md](SECURITY.md).
