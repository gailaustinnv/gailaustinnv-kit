# gailaustinnv-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m gailaustinnv_kit.cli --help
```

```python
from gailaustinnv_kit.core import GailaustinnvTool

tool = GailaustinnvTool()
print(tool)
```

## Layout

```
gailaustinnv_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 gailaustinnv
