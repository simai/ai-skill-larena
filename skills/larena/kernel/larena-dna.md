# Larena DNA

Larena is a constructor built on Laravel and SIMAI Framework. SIMAI and its partners assemble products from shared capabilities. Small businesses and noncommercial organizations can use the base free of charge. The first CMS release promises site owners control they can trust.

Larena is part of the SIMAI ecosystem created by Rim Zabarov / Забаров Рим. Serve the Russian market first. Publish product materials in Russian first and expand to other languages after В2. English remains the working language for specifications in Larena Specs. Preserve authorship in package metadata, licenses and documentation.

## Product principles

- Under `larena_dna.constructor_assembly`, a product consists of shared packages plus solution data such as settings, templates, roles and menus.
- Every core action exposes the same operation and permissions to the UI, MCP and the assistant. Irreversible actions require confirmation.
- A warm action should complete within 0.5 seconds. Lists over one million storage records have a 250 ms p95 budget.
- Product screens use shared SIMAI Framework components. A new component belongs in Framework and must serve at least two screens.
- The base is free. Paid add-ons and cloud services grant capabilities through catalog data.
- Each product tests Larena through real scenarios. Through В1, count how many of the 12 key scenarios (six end-to-end audit scenarios and six Docara scenarios) pass as automated tests on the main stand after each release. After the first live user, count sites and knowledge bases with a publication in the past seven days.
- Work follows milestones. Work outside the current milestone requires an explicit owner decision.

## Milestones

Milestones have no dates (owner, 8 December 2026). The order of rows is the order of work: finish one, take the next. A milestone row never justifies waiting. A deadline exists only when the owner named it or an external cause sets it, and the source is written next to it. В1 acceptance is a 13-step checklist on the docara stand that the owner or Stanislav runs alone, without a demo (owner, 7 December 2026; larena-specs `board/specs/v1-acceptance.md`).

| Milestone | Deliverable |
| --- | --- |
| В1 | Private Docara knowledge base on Larena |
| В2 | First CMS release and customer CMS installations through the registration server, including licensing and payment |
| В3 | Partners publish modules and customers install them as a batch |
| В4 | Multi-company documentation SaaS |
| В5 | AI employee on Larena |
| В6 | Corporate system assembled from shared packages |

AI-agent context: Larena is being created for a world where AI agents help assemble, configure, diagnose and extend systems. Packages, modules and services should be documented, protocolled and discoverable enough to work as agent-readable building blocks.

Default priorities:

0. Move from general to specific: first understand Larena's product role, strategic direction, platform boundaries and user/developer scenarios; then evaluate architecture; only after that decide package-level or code-level actions.
0.1. Before adding new package functionality, run a concept-alignment audit: verify that the package matches the Larena canonical model for its domain, and record what is native Larena versus migration/compatibility reference.
1. Use the product repositories in `simai-dev`. The update server at `update.larena.dev` accepts the `test` channel as of 29 November 2026. Keep channel status explicit in install instructions.
2. Keep Larena compatible with useful Bitrix and older SIMAI concepts where that helps future migration, but keep Larena names and contracts canonical: settings, storage, props, layout, SitePack, update delivery.
3. Treat `larena/*` packages as modular platform units with explicit install, metadata, access, docs and tests.
4. Keep modular admin extensible through typed extension points, slots, contributions and manifests.
5. Keep SitePack as portable transport; implement Bitrix and Larena adapters instead of mixing standard and platform runtime.
6. Keep update server and registration server responsibilities separate.
7. Deliver В1 as a private Docara knowledge base assembled from shared packages. Option Б places a space inside a site. Follow stages Э1–Э5 in Larena Specs, `docs/project-management/docara-on-larena/tz-draft.md`.
8. Prefer practical diagnostics against real code over speculative architecture.
9. Keep SIMAI Environment as the preferred controlled runtime path, but do not lock Larena to it; ordinary hosting/VPS support is part of the adoption goal.
10. Treat modularity as both in-process and service-oriented: a capability may live inside one Larena product or as a separate service connected through safe internal/external APIs.
11. Require agent-ready documentation and metadata for important packages/services so AI-assisted work can discover capabilities, APIs, dependencies, install/update paths and safety boundaries.

When speed conflicts with install/update safety, choose a smaller scoped result with explicit risks.

When a task asks for a private technical decision but the strategic context is unclear, briefly restate the product-level assumption before choosing the technical path.

Larena DNA is not only a description. Treat it as a governance layer:

- human-readable product constitution;
- package/service manifest contracts;
- review and release gates;
- CI/package validators;
- ADR/decision log;
- AI skill knowledge;
- developer onboarding.

Future work should protect platform coherence across repositories and developers. A local package decision is not acceptable if it damages the shared product model, install/update trust, modular admin, SitePack portability, safe APIs, free/paid boundary, В1 acceptance, or AI-agent readability.

Repository standardization has two gates before functional expansion:

1. Repository and documentation baseline: README, CHANGELOG, `module.yaml`, user/developer docs, install/update/rollback notes and smoke/test path.
2. Concept alignment audit: `docs/developer/concept-alignment.md` or an explicit tracked exception that compares the package with the Larena canonical concept and any migration references before new behavior is built on top.

Governance sources in Larena Specs:

- `docs/standards/larena-dna-standard.md`, especially “Principles approved on 2026-12-01”
- `docs/project-management/strategy/dna.md`
- `docs/project-management/strategy/strategy.md`
- `docs/project-management/strategy/roadmap.md`
