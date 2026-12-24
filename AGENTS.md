# terraform-labs: agent orientation

*(`CLAUDE.md` is a symlink to this file; edit `AGENTS.md` only.)*

**What this is:** public Azure Terraform sandbox and reusable module repository (`central-hub STD-0009`, `library` archetype).

## Hard Rules

1. **Public repository hygiene (`central-hub D-0013`).** Never commit secrets, `.tfstate` files, real Azure tenant/subscription IDs, personal tokens, or private organization URLs/badges. Keep `.env-example` strictly placeholder-only.
2. **Read-only cloud posture by default.** Run `terraform fmt -check` and `terraform validate` locally; never run `terraform apply` or mutate live cloud resources without explicit owner approval.
3. **Preserve module and stack boundaries.** Keep reusable building blocks under `modules/` and stack configurations under `azure/`. Do not share state across unrelated stacks.
4. **Kind-based docs layout.** Keep reference documentation under [docs/reference/](docs/reference/README.md) with lowercase-hyphenated filenames; never create banned folders (`docs/plans/`, `docs/adr/`, `docs/knowledge/`) or link into a private notebook (`central-hub D-0026`).
5. **Branch + PR discipline.** Work on a short-lived branch, keep commits SSH-signed with zero `Co-authored-by` trailers, and run formatting checks before merging.

## Where to Look

| Need | Location |
|---|---|
| Human overview and stack links | [README.md](README.md) |
| Reference documentation index | [docs/reference/README.md](docs/reference/README.md) |
| Azure sandbox stacks | `azure/` |
| Reusable Terraform modules | `modules/` |
| Application examples and pipelines | `apps/`, `pipelines/` |
| Tooling utilities | `tools/` |

## Validation

```bash
terraform fmt -check -recursive
```
