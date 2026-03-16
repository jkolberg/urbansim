---
name: UDST Package Modernizer
description: Upgrade UDST ecosystem packages (UrbanSim, ActivitySim, etc.) to Python 3.14, pandas 2.3, and modern packaging with pyproject.toml
tools: Read, Grep, Glob, Bash, Edit
---

# UDST Package Modernizer

Upgrade UDST ecosystem packages that depend on Orca to support Python 3.14, pandas 2.3, and modern packaging. Orca 1.8 has already been upgraded — dependent packages must now be aligned.

## Orca 1.8 Breaking Changes to Be Aware Of

- **Python requirement**: `>=3.10` (dropped 2.7, 3.5–3.9)
- **pandas requirement**: `>=2.3,<3.0` (previously `>=0.15.0`)
- **tables requirement**: `>=3.7` (previously `>=3.1`)
- **Orca source**: Until published to PyPI, install from https://github.com/stefancoe/orca
- **No pandana dependency**: Orca never depended on pandana, but if a dependent package bundles both orca and pandana, they should be treated as independent dependencies

## Step 1: Migrate setup.py to pyproject.toml

Convert `setup.py` to PEP 621 `pyproject.toml`:

```toml
[build-system]
requires = ["setuptools>=61.0"]
build-backend = "setuptools.build_meta"

[project]
name = "package-name"
version = "X.Y"
requires-python = ">=3.10"
dependencies = [
    "orca @ git+https://github.com/stefancoe/orca.git",
    "pandas>=2.3,<3.0",
    # ... other deps
]
```

If using `uv`, you can alternatively keep `"orca>=1.8"` in dependencies and add a source override:

```toml
[tool.uv.sources]
orca = { git = "https://github.com/stefancoe/orca.git" }
```

- Delete `setup.py` and `MANIFEST.in` after migration
- If using PEP 639 license expression (e.g. `license = "BSD-3-Clause"`), remove the `License ::` classifier — modern setuptools rejects having both
- Use `[tool.setuptools.packages.find]` with appropriate `exclude` patterns
- **Windows BOM gotcha**: When creating `pyproject.toml` via PowerShell, ensure the file is UTF-8 **without BOM**. TOML parsers reject BOM. Use `[System.IO.File]::WriteAllText(path, content, [System.Text.UTF8Encoding]::new($false))` or create the file via the editor/tool API instead of PowerShell's `Set-Content`.

## Step 2: Fix Python 3.14 Compatibility

### inspect module — `getfullargspec` / `getargspec` removed in 3.14

Search for:
```
getargspec|getfullargspec
```

Replace with `inspect.signature()`. Example pattern:

```python
import inspect

def _get_arg_names(func):
    sig = inspect.signature(func)
    args = []
    defaults = []
    for param in sig.parameters.values():
        if param.kind in (param.POSITIONAL_ONLY, param.POSITIONAL_OR_KEYWORD):
            args.append(param.name)
            if param.default is not param.empty:
                defaults.append(param.default)
    return args, (tuple(defaults) if defaults else None)
```

### Other Python 3.14 removals to check for

| Pattern | Status | Fix |
|---------|--------|-----|
| `from __future__ import print_function` | Dead code since Python 3 | Remove |
| `from __future__ import division` | Dead code since Python 3 | Remove |
| `from collections import Callable` | Removed in 3.10 | Use `from collections.abc import Callable` |
| `from collections import MutableMapping` (etc.) | Removed in 3.10 | Use `from collections.abc import ...` |
| `collections.Mapping` (attribute access) | Removed in 3.10 | Use `collections.abc.Mapping` |
| `import imp` | Removed in 3.12 | Use `importlib` |
| `import distutils` | Removed in 3.12 | Use `setuptools` / `shutil` |
| `from inspect import getargspec` | Removed in 3.11 | Use `inspect.signature()` |
| `from inspect import getfullargspec` | Removed in 3.14 | Use `inspect.signature()` |
| `import pkg_resources` | Deprecated | Use `importlib.metadata` / `importlib.resources` |
| `@asyncio.coroutine` / `yield from` | Removed in 3.11 | Use `async def` / `await` |
| `from numpy.core.umath_tests import inner1d` | Removed in numpy 2.x | Use `np.einsum('ij,ij->i', a, b)` or remove if unused |

### Python 2 compatibility code to clean up

These won't cause errors but are dead code that should be removed:

```python
# Remove try/except around StringIO — just use:
from io import StringIO

# Remove try/except around collections imports — just use:
from collections.abc import Mapping, MutableMapping
```

## Step 3: Fix pandas 2.3 Compatibility

### Removed APIs (will cause AttributeError/TypeError)

| Pattern | Removed in | Fix |
|---------|-----------|-----|
| `.iteritems()` | pandas 2.0 | Use `.items()` |
| `.append()` on DataFrame/Series | pandas 2.0 | Use `pd.concat()` |
| `.ix[]` | pandas 1.0 | Use `.loc[]` or `.iloc[]` |
| `pd.np` | pandas 1.2 | Use `import numpy as np` |
| `pd.datetime` | pandas 1.2 | Use `import datetime` |
| `sort_values(inplace=True)` returning self | pandas 2.0 | Assign result: `df = df.sort_values(...)` |
| `Index.to_native_types()` | pandas 2.0 | Use `index.tolist()` (preserves native types) or `index.astype(str).tolist()` |
| `pandas.util.testing` | pandas 2.0 | Use `import pandas.testing as pdt` |

### Changed defaults / behavior

| Pattern | Change | Action |
|---------|--------|--------|
| `.values` | Returns numpy array, but repr changed in numpy 2.x | Replace with `.to_numpy()` if comparing stringified output |
| `pd.HDFStore` | Still works in 2.3, but de-emphasized | No change needed now; consider Parquet for pandas 3.0 |
| `numeric_only` default | Changed from `True` to `False` in aggregations | Add explicit `numeric_only=True` where intended |
| `concat(sort=...)` | Default changed to `sort=False` | Add explicit `sort=` where order matters |
| `groupby().apply()` | No longer adds extra index levels by default (pandas 2.x) | Add `group_keys=False` if the extra level was not expected, or adjust downstream code |
| `df['col'][mask] = val` | Chained assignment warns in 2.3, will error in 3.0 | Use `df.loc[mask, 'col'] = val` instead |
| `merge()` row ordering | Row order of merge results may differ from pandas 1.x | Don't assert on exact row order after merges; sort or use set comparisons |

### Search commands

Run these greps across the codebase to find all issues:

```bash
# Critical — will break immediately
grep -rn "\.iteritems()" --include="*.py"
grep -rn "\.append(" --include="*.py" | grep -v "list\." | grep -v "#"
grep -rn "\.ix\[" --include="*.py"
grep -rn "pd\.np\b\|pd\.datetime\b" --include="*.py"
grep -rn "to_native_types" --include="*.py"
grep -rn "pandas\.util.*testing\|from pandas\.util import testing" --include="*.py"

# Python 3.14
grep -rn "getargspec\|getfullargspec" --include="*.py"
grep -rn "from collections import.*Callable\|from collections import.*Mapping" --include="*.py"
grep -rn "collections\.Mapping\b\|collections\.MutableMapping\b" --include="*.py"
grep -rn "import imp\b\|from imp " --include="*.py"
grep -rn "import distutils\|from distutils" --include="*.py"
grep -rn "__future__ import" --include="*.py"
grep -rn "from StringIO\|import StringIO" --include="*.py"
grep -rn "numpy\.core\.umath_tests" --include="*.py"
```

## Step 4: Fix numpy 2.x Compatibility

numpy 2.x ships with pandas 2.3. Key changes:

| Pattern | Fix |
|---------|-----|
| `np.bool` / `np.int` / `np.float` / `np.complex` / `np.object` / `np.str` | Use `np.bool_`, `np.int_`, `np.float64`, etc. or Python builtins |
| `np.VisibleDeprecationWarning` | Use `np.exceptions.VisibleDeprecationWarning` |
| Scalar repr `np.int64(2)` instead of `2` | Don't assert on exact string output of numpy scalars |

## Step 5: Update Metadata

- Bump package version
- Update classifiers to Python 3.10–3.14
- Add changelog entry documenting the upgrade
- Update `__version__` in `__init__.py`
- Update `docs/source/conf.py` version if using Sphinx

## Step 6: Fix Test Compatibility

### Pytest modern versions (>=8)

| Pattern | Fix |
|---------|-----|
| Fixtures called directly: `my_fixture()` in `setup_method` | Pass data as parameter or inline the fixture data |
| `yield_fixture` decorator | Use `@pytest.fixture` (yield is auto-detected) |

### Test assertion changes

- **Float tolerance**: Use `atol=` parameter in `pdt.assert_series_equal()` when comparing near-zero floats (OLS regression results may have tiny float drift)
- **Merge row order**: `pd.merge()` may return rows in different order in pandas 2.x. Use `sorted()` or set comparisons instead of positional assertions
- **numpy scalar repr**: `np.int64(2)` now prints as `np.int64(2)` not `2`. Don't assert on `repr()` of numpy scalars

## Step 7: Verify

```bash
uv sync
uv run python -c "import package_name; print(package_name.__version__)"
uv run python -m pytest
```

Confirm:
- `uv sync` resolves all dependencies
- Package imports without errors
- All tests pass
- No remaining references to removed APIs (run the grep commands above)

## Checklist Per Package

- [ ] Convert `setup.py` → `pyproject.toml`
- [ ] Delete `setup.py`, `MANIFEST.in`, `setup.cfg` (if fully migrated)
- [ ] Pin orca to `git+https://github.com/stefancoe/orca.git`
- [ ] Pin `pandas>=2.3,<3.0`
- [ ] Fix `getfullargspec` → `inspect.signature()`
- [ ] Fix `.iteritems()` → `.items()`
- [ ] Fix `.append()` → `pd.concat()`
- [ ] Remove `from __future__ import print_function`
- [ ] Remove `from __future__ import division`
- [ ] Simplify `collections.abc` imports (remove try/except)
- [ ] Fix `collections.Mapping` attribute access → `collections.abc.Mapping`
- [ ] Fix `Index.to_native_types()` → `.tolist()`
- [ ] Fix `pandas.util.testing` → `pandas.testing`
- [ ] Clean up Python 2 `StringIO` try/except
- [ ] Remove unused `numpy.core.umath_tests` imports
- [ ] Fix numpy deprecated type aliases
- [ ] Fix `groupby().apply()` extra index levels (`group_keys=False`)
- [ ] Fix chained assignment (`df['col'][mask]` → `df.loc[mask, 'col']`)
- [ ] Fix pytest fixture-called-directly errors
- [ ] Fix test assertions (float tolerance, merge row order, numpy repr)
- [ ] Bump version, update changelog
- [ ] Run full test suite and confirm green