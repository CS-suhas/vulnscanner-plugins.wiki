# vulnscanner-plugins Wiki

Welcome to the **vulnscanner-plugins** documentation!

**vulnscanner-plugins** provides the 14 reference scanner plugins for [VulnerabilityScanner](https://github.com/CS-suhas/VulnerabilityScanner). The core engine finds no packages by itself—everything it discovers from repositories and container images comes from plugins loaded on demand through Python entry points (`vulnscanner.plugins`).

## Documentation Pages

- **[Reference Plugins](Reference-Plugins)** — Complete catalog of all 14 built-in plugins, installation, and plugin selection.
- **[Plugin Authoring Guide](Plugin-Authoring-Guide)** — How to build, register, test, and audit your own custom `RepoScanner`, `ImageSource`, or `ContentReader` plugin.

## Related Wikis

- **[VulnerabilityScanner Wiki](https://github.com/CS-suhas/VulnerabilityScanner/wiki)** — Core CLI, `.vulnscanner.yaml`, Renovate Integration, Python API, and Security/Audit.
- **[vulnscanner-web Wiki](https://github.com/CS-suhas/vulnscanner-web/wiki)** — Web UI and FastAPI REST/SSE API.
