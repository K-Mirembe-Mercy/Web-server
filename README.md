# Web-server

A lightweight HTTP web server written in C, with JSON-based configuration, request routing, static file serving and logging. The repo also includes Python scripts for analysis and plotting.

<!-- TODO: add a one-line demo GIF or screenshot here -->

## Features

- HTTP request parsing and response building
- Route handling (`router.c` / `router.h`)
- Static file serving with MIME type detection
- JSON configuration via `server.json`
- Request and error logging
- Unit tests (`test_all.c`)
- CI via GitHub Actions

## Project structure

| File | Purpose |
|---|---|
| `main.c` | Entry point |
| `server.c`, `server.h` | Core server loop and socket handling |
| `http_parser.c` | Parses incoming HTTP requests |
| `http_response.c` | Builds HTTP responses |
| `router.c`, `router.h` | Maps request paths to handlers |
| `file_handler.c` | Serves static files |
| `mime.c` | MIME type lookup |
| `config.c`, `json_config.c` | Loads settings from `server.json` |
| `logger.c` | Logging |
| `utils.c`, `utils.h` | Shared helpers |
| `test_all.c` | Test suite |
| `server.json` | Server configuration |
| `install.sh` | Install helper script |
| `Makefile.txt` | Build instructions (rename to `Makefile`) |
| `error_mitigation.py`, `run_zne.py`, `zne_plots.py` | Python analysis and plotting scripts |
| `zne_*.png` | Generated plots |
| `.github/workflows` | CI configuration |

## Requirements

- GCC or Clang
- `make`
- Python 3 (only for the analysis scripts)

## Getting started

```bash
# Clone the repository
git clone https://github.com/K-Mirembe-Mercy/Web-server.git
cd Web-server

# The Makefile is currently named Makefile.txt
mv Makefile.txt Makefile

# Build
make

# Run
./server
```

> **Note:** the binary name and port may differ. Check the `Makefile` and `server.json`.

## Configuration

Settings live in `server.json`. A typical setup looks like this:

```json
{
  "port": 8080,
  "document_root": "./public",
  "log_file": "server.log"
}
```

<!-- TODO: replace the example above with the actual keys from server.json -->

## Usage

Once the server is running, open it in a browser or use `curl`:

```bash
curl -i http://localhost:8080/
```

## Running tests

```bash
make test
# or build and run test_all.c directly
gcc test_all.c -o test_all && ./test_all
```

<!-- TODO: confirm the real test command -->

## Analysis scripts

The Python scripts (`run_zne.py`, `zne_plots.py`, `error_mitigation.py`) produce the `zne_*.png` plots.

```bash
pip install numpy matplotlib
python run_zne.py
python zne_plots.py
```

<!-- TODO: add a sentence on what the ZNE analysis shows and how it relates to the server -->

## Contributing

Issues and pull requests are welcome. Please open an issue first to discuss major changes.

## Author

**Kafeero Mirembe Mercy** ([@K-Mirembe-Mercy](https://github.com/K-Mirembe-Mercy))

## License

<!-- TODO: add a LICENSE file (MIT is a common choice) and name it here -->
