# Tor Onion V3 Address Generator

[![CI](https://github.com/joshuavanderpoll/Onion-V3-Generator/actions/workflows/ci.yml/badge.svg)](https://github.com/joshuavanderpoll/Onion-V3-Generator/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/joshuavanderpoll/Onion-V3-Generator)](LICENSE)
![Views](https://api.visitorbadge.io/api/visitors?path=https%3A%2F%2Fgithub.com%2Fjoshuavanderpoll%2FOnion-V3-Generator&label=Views&countColor=%2337d67a)

## Description
A Python script that generates `.onion` V3 addresses for Tor services that start with a prefix you choose. It keeps running and saves every match, so you can leave it running on a server.

Looking for I2P? See [I2P-B32-Generator](https://github.com/joshuavanderpoll/I2P-B32-Generator).

## Installation
Requires Python 3.10 or newer. Using a virtual environment keeps the dependencies separate from your system Python.

### macOS/Linux
```bash
git clone https://github.com/joshuavanderpoll/Onion-V3-Generator.git
cd Onion-V3-Generator
python3 -m venv .venv
source .venv/bin/activate
pip3 install -r requirements.txt
```

### Windows
```bash
git clone https://github.com/joshuavanderpoll/Onion-V3-Generator.git
cd Onion-V3-Generator
python -m venv .venv
.venv\Scripts\activate
pip3 install -r requirements.txt
```

## Usage
To generate addresses that start with "github" or "example":
```bash
python3 onion_generator github example
```

Options:
- `-o, --output-dir <DIR>`: where found keys are saved (default `onion_keys`)

Press Enter to see the current status. The script runs until you stop it with Ctrl+C.

Only `a-z` and `2-7` can appear in an address, and every extra character makes it 32 times slower. Keep prefixes short.

Each found address gets its own folder:
- `hostname`: the `.onion` address
- `hs_ed25519_public_key.b64`: the public key, base64 encoded
- `hs_ed25519_secret_key.b64`: the private key, base64 encoded, keep this secret

On Linux and macOS the folder is only readable by you (0700) and the secret key file is 0600.

## Using the key with Tor
Tor expects the raw key files, so decode them into your hidden service directory:
```bash
cd onion_keys/<address>
base64 -d hs_ed25519_secret_key.b64 > /var/lib/tor/my_service/hs_ed25519_secret_key
base64 -d hs_ed25519_public_key.b64 > /var/lib/tor/my_service/hs_ed25519_public_key
cp hostname /var/lib/tor/my_service/hostname
```

Then point your `torrc` at it and restart Tor:
```
HiddenServiceDir /var/lib/tor/my_service
HiddenServicePort 80 127.0.0.1:8080
```

The directory must be owned by the user Tor runs as and have 0700 permissions.

## Contributing
Issues and pull requests are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). When reporting a bug, include your Python version (`python3 --version`), the command you ran and its output.

## Security
Found a vulnerability? Please report it privately, see [SECURITY.md](SECURITY.md).

## License
GPL-3.0, see [LICENSE](LICENSE).
