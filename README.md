# terraform-labs

Azure Terraform sandbox stacks, reusable modules, and tooling (`central-hub STD-0009`, `library` archetype).

## Layout

| Path | What it holds |
|---|---|
| `azure/` | Sandbox infrastructure stacks (`compute`, `database`, `devops`, `image-bakery`, `networking`, `print`, `security`, `server-build`, `storage`) |
| `modules/` | Reusable Terraform modules (`azurerm`, `azuread`, `azure-devops`, `github`, `twingate`) |
| `apps/` | Application deployment examples |
| `pipelines/` | CI/CD pipeline definitions |
| `tools/` | Supporting automation and MCP helper utilities |
| [docs/reference/README.md](docs/reference/README.md) | Architecture, networking, workflow, and sandbox reference documentation |
| [AGENTS.md](AGENTS.md) | Agent orientation, hard rules, and validation commands |

## Stack Documentation

- [Server build](azure/server-build/README.md)
- [Packer image bakery](azure/image-bakery/README.md)
- [Universal Print](azure/print/README.md)

## Validation

```bash
terraform fmt -check -recursive
```
