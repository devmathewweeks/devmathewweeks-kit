# devmathewweeks-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m devmathewweeks_kit.cli --help
```

```python
from devmathewweeks_kit.core import DevmathewweeksTool

tool = DevmathewweeksTool()
print(tool)
```

## Layout

```
devmathewweeks_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 devmathewweeks
