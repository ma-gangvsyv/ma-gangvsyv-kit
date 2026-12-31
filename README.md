# ma-gangvsyv-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m ma_gangvsyv_kit.cli --help
```

```python
from ma_gangvsyv_kit.core import MaGangvsyvTool

tool = MaGangvsyvTool()
print(tool)
```

## Layout

```
ma_gangvsyv_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 ma-gangvsyv
