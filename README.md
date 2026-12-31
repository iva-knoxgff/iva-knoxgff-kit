# iva-knoxgff-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m iva_knoxgff_kit.cli --help
```

```python
from iva_knoxgff_kit.core import IvaKnoxgffTool

tool = IvaKnoxgffTool()
print(tool)
```

## Layout

```
iva_knoxgff_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 iva-knoxgff
