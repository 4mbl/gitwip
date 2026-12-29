# [gitwip](https://4mbl.link/gh/gitwip)

> Lists non-primary Git branches and stashes in a directory tree.

## Table of Contents

- [Table of Contents](#table-of-contents)
  - [Installation](#installation)
- [Development](#development)
- [Usage](#usage)
- [License](#license)

### Installation

Use pip to install `gitwip`.

```bash
pip install --upgrade gitwip
```

## Development

```bash
uv sync --locked
uv run --locked pytest tests
uv run --locked ruff format --check .
uv run --locked ruff check . --extend-exclude=tests
uv run --locked mypy src/
uv build
```

## Usage

```bash
gitwip ~/code
```

## License

MIT
