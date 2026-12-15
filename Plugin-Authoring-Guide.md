# Plugin Authoring Guide

Any Python distribution can provide custom scanners for `vulnscanner` by registering a `vulnscanner.plugin.Plugin` object under the entry-point group `vulnscanner.plugins`. Plugins are imported lazily only when selected.

## Minimal Example (`Cargo.lock` Scanner)

### `pyproject.toml`

```toml
[project]
name = "acme-vulnscanner-plugins"
version = "1.0.0"
dependencies = ["vulnscanner>=0.3,<0.4"]

[project.entry-points."vulnscanner.plugins"]
cargo = "acme_plugins.cargo:plugin"
```

### `acme_plugins/cargo.py`

```python
import tomllib
from dataclasses import dataclass
from pathlib import PurePosixPath

from vulnscanner.plugin import Found, Plugin, RepoContext, component


@dataclass(frozen=True)
class CargoLock:
    name: str = "cargo"
    ecosystems: tuple[str, ...] = ("crates.io",)  # OSV ecosystem names; matched by --ecosystem

    def claims(self, rel_path: str) -> bool:
        return PurePosixPath(rel_path).name == "Cargo.lock"

    def scan(self, ctx: RepoContext, files: list[str]) -> Found:
        out = Found()
        for rel in files:
            try:
                lock = tomllib.loads(ctx.read_text(rel))
            except (OSError, ValueError) as e:
                out.warnings.append(f"{rel} could not be read: {e}")
                continue
            for pkg in lock.get("package", []):
                if pkg.get("source"):
                    out.components.append(component(pkg["name"], pkg["version"], "crates.io", rel))
        return out


plugin = Plugin("cargo", "1.0.0", (CargoLock(),), description="Rust Cargo.lock files")
```

## The Three Plugin Hooks

| Hook Type | Required Attributes / Methods | Input | Output |
| :--- | :--- | :--- | :--- |
| `RepoScanner` | `name`, `ecosystems`, `claims(rel_path)`, `scan(ctx, files)` | `RepoContext`, list of claimed relative paths | `Found(components, warnings, unchecked)` |
| `ImageSource` | `name`, `ecosystems`, `claims(rel_path)`, `images(ctx, files)` | `RepoContext`, list of claimed relative paths | `Sources(images=[ImageRef(ref, origin, final)], warnings, unchecked, charts)` |
| `ContentReader` | `name`, `ecosystems`, `wanted(path)`, `probe`, `read(ctx)` | `ImageContext` | `Found` |

### Context Objects

- **`RepoContext`**:
  - `root`, `read_text(rel)`, `read_bytes(rel)`, `path(rel)` (confined to the repository root).
  - `options` (`all_stages`, `restore`, `platform`, `offline`).
  - `settings` (from `pluginConfig:<plugin-name>` in `.vulnscanner.yaml`).
  - `runner` (runs external binaries through `vulnscanner`'s audited `proc.py`).
  - `scratch_copy(rel)` (creates a temporary scratch copy for tools that need to write files).
  - `cancel` and `on_event`.
- **`ImageContext`**:
  - `files` (image paths without leading slash that matched `wanted(path)`).
  - `probed` (small byte slices returned by `probe(path, stream)` while streaming layers).
  - `distro` (parsed from `/etc/os-release`) and `platform`.

## Rules & Security Boundaries

1. **Never create a silent gap:** Report unreadable files in `Found.warnings` and unscannable targets in `Found.unchecked` (`Unchecked(target, error, hint)`).
2. **No network, no subprocesses, no disk writes:** Plugins must never open sockets, spawn subprocesses directly, or write files. Use `ctx.runner` and `ctx.scratch_copy()`. Copy `tests/test_boundaries.py` from `vulnscanner-plugins` into your own plugin repo to enforce this automatically.
3. **Keep `wanted()` and `probe()` narrow:** Image files are held in memory; return only the minimal bytes needed from `probe(path, stream)`.
4. **Bump `Plugin.version` on output changes:** A content reader's version is part of `vulnscanner`'s image cache key.
5. **API compatibility:** `vulnscanner.plugin.API_VERSION` is `1`. Plugins targeting another API version are rejected cleanly with a hint.

## Development & Verification

```sh
python -m pip install -e ../VulnerabilityScanner -e .
python scripts/check.py --no-audit    # ruff, ruff format, mypy --strict, pytest
```
