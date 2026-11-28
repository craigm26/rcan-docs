# RCAN Documentation (`docs.rcan.dev`)

Canonical MkDocs Material documentation site for the [RCAN (Robot Communication and Addressing Network)](https://rcan.dev) protocol specification (`§1–§27`, Appendices B & C, compliance templates, bridges, and governance documents).

- **Live site:** https://docs.rcan.dev
- **Protocol home, schemas, conformance & API:** https://rcan.dev ([RobotRegistryFoundation/rcan-spec](https://github.com/RobotRegistryFoundation/rcan-spec))
- **Registry:** https://robotregistryfoundation.org

> **Repository ownership note:** This repository serves `docs.rcan.dev` (redirect target of `rcan.dev/spec/*`) and is scheduled for transfer from `craigm26/rcan-docs` to `RobotRegistryFoundation/rcan-docs`.

## Local Preview

```bash
pip install -r requirements.txt
mkdocs serve
```

## Build

```bash
mkdocs build --strict
```

## Canonical Sources & Sync

- `docs/spec/section-*.md` is the live specification prose served at `docs.rcan.dev/spec/`.
- `docs/spec/appendix-c.md` mirrors [`spec/appendix-c-physical-assurance.md`](https://github.com/RobotRegistryFoundation/rcan-spec/blob/master/spec/appendix-c-physical-assurance.md) in `rcan-spec` with absolute schema/repo links.
- Shared `docs/` guides (`bridges/`, `compliance/`, `crypto/`, `engagement/`, `federation/`, `governance/`, `verification/`, `whitepaper/`) should be kept synchronized with `RobotRegistryFoundation/rcan-spec`.
