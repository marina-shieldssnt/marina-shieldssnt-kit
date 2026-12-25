# marina-shieldssnt-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m marina_shieldssnt_kit.cli --help
```

```python
from marina_shieldssnt_kit.core import MarinaShieldssntTool

tool = MarinaShieldssntTool()
print(tool)
```

## Layout

```
marina_shieldssnt_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 marina-shieldssnt
