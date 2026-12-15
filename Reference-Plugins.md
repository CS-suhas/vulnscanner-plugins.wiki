# Reference Plugins

## Installation

Install `vulnscanner` first, then install `vulnscanner-plugins`:

```sh
python -m pip install --no-deps ../VulnerabilityScanner
python -m pip install --no-deps .
vulnscanner plugins
```

All installed plugins are enabled by default. To restrict which plugins run:
- **In `.vulnscanner.yaml`:** `plugins: [nuget, npm, dockerfile, dpkg]`
- **On the CLI:** `--plugin nuget --plugin npm` or `--no-plugin binfp`

## Built-in Plugin Catalog

### Repository File Scanners (`RepoScanner`)

| Plugin | Ecosystems | Files Read |
| :--- | :--- | :--- |
| `nuget` | `NuGet` | `packages.lock.json` > `obj/project.assets.json` > `*.csproj`/`.fsproj`/`.vbproj` (+ `Directory.Packages.props`), `packages.config`, `*.deps.json`; `--restore` runs `dotnet restore` in a scratch copy |
| `npm` | `npm` | `package-lock.json` (v1–v3), `npm-shrinkwrap.json`, `pnpm-lock.yaml` (v5/v6/v9) |
| `pypi` | `PyPI` | Pinned `requirements*.txt` / `*.lock`, `constraints.txt` |

### Repository Image Sources (`ImageSource`)

| Plugin | Ecosystems | Files Read |
| :--- | :--- | :--- |
| `dockerfile` | `docker` | Dockerfile `FROM` instructions (`final` marks the shipping stage; `--all-stages` scans build stages too) |
| `helm-images` | `docker` | Helm charts: `values.yaml` image maps, literal `image:` lines in templates, vendored dependency charts |

### Container Image Content Readers (`ContentReader`)

| Plugin | Ecosystems | Image Files / Artifacts Read |
| :--- | :--- | :--- |
| `apk` | Alpine, Wolfi, Chainguard | `/lib/apk/db/installed` (purls include `origin`) |
| `dpkg` | Debian, Ubuntu | `/var/lib/dpkg/status` and distroless `/var/lib/dpkg/status.d/*` |
| `rpm` | Red Hat, Rocky, Alma | RPM SQLite database (RHEL 9+) |
| `dotnet` | `NuGet` | `*.deps.json` and .NET shared runtimes |
| `node` | `npm` | `node_modules/*/package.json` (including globally installed npm packages) |
| `python` | `PyPI` | `*.dist-info/METADATA`, `*.egg-info/PKG-INFO` |
| `java` | `Maven` | JAR/WAR/EAR archives (`pom.properties`, nested archives up to depth 2, known JARs) |
| `go` | `Go` | Go build info embedded in binaries (Go 1.18+) |
| `binfp` | NVD CPE | BusyBox and glibc version strings in images without an OS package database |
