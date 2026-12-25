# opsgretasimpson-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m opsgretasimpson_kit.cli --help
```

```python
from opsgretasimpson_kit.core import OpsgretasimpsonTool

tool = OpsgretasimpsonTool()
print(tool)
```

## Layout

```
opsgretasimpson_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 opsgretasimpson
