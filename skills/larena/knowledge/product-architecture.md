# Product Architecture

Larena is the Laravel CMS and application platform of the SIMAI ecosystem.

## Mission and market

SIMAI and its partners assemble sites, services and products from shared parts on Laravel and SIMAI Framework. The first CMS release promises trust to the site owner. People and AI perform the same action through the same operation. The first market is Russia. Public product materials appear in Russian first, with other languages after В2. Product specifications in Larena Specs use English.

## Products and milestones

- В1, 31 January 2027 — a private knowledge base using [Docara on Larena](docara-proof.md).
- В2, 30 June 2027 — a first CMS release with registration, licensing and payment for customer sites. Larena Panel is free for owners managing their own servers, with two access levels. Its UI waits for the shared Framework editor.
- В3, Q3 2027 — partners publish add-ons that can be installed together.
- В4, Q4 2027 — documentation SaaS for multiple organizations on one installation.
- В5, 2028 — an AI employee uses the same operations as a person.
- В6, 2029–2030 — a corporate system assembled from common packages.

These dates guide planning. Work outside the milestone requires an explicit owner decision. Until В1 closes, measure how many of the twelve scenarios pass on the stand after a test-channel release: six cross-product scenarios and six Docara acceptance criteria. The strategy defines the next measure after the first live user: knowledge bases and sites with a publication in the last seven days.

## Distribution and licensing

Root is `simai-dev/larena`. The site editions are `cms`, `headless` and `panel`. The former minimal CMS is a demo. [Update and registration](update-registration.md) separates the installed-site client from both server products. SitePack carries data between platforms.

CMS, Panel, solutions and the base backup, file-manager and visibility packages use the three licence options: PolyForm Small Business, PolyForm Noncommercial and SIMAI Commercial (decision 62, R-29). The base is free for small businesses and noncommercial users under the relevant terms. Paid add-ons and rights are catalog data, with enforcement at the operation. A package does not assign a local subscription tier.

Sources: `larena-specs/docs/project-management/strategy/{dna,strategy,roadmap}.md`, `docs/standards/larena-dna-standard.md` and `docs/project-management/coordination-technology.md` in Specs.

## Architecture Bias

- Reason from general to specific: product role -> strategic direction -> platform boundaries -> shared concepts -> architecture -> package implementation -> code action.
- Shared conceptual specs plus platform adapters are preferred over a premature universal runtime across Bitrix and Laravel.
- Product direction should be checked against code, but current implementation gaps do not automatically invalidate the direction.
- Before new package functionality, complete concept alignment for that package: identify the canonical Larena concept, matching Bitrix or older SIMAI migration references where they exist, Laravel-specific implementation details, gaps, risks and standard decisions.
- Use SIMAI Framework as the frontend analogy for modular composition: small prepared primitives compose into richer units, while the runtime handles loading/caching/configuration without forcing ordinary hosting to run complex build infrastructure.
- Backend/platform modules should strive for the same Lego-like quality through manifests, docs, API contracts, service boundaries, install/update contracts and tests.

The historical repository cleanup model was documented in Root at revision `b29ae9c5` at `docs/developer/repository-standardization-plan.md`:

1. Repository/documentation baseline.
2. Concept alignment audit in `docs/developer/concept-alignment.md` before functional growth.

Technical decisions should explicitly state which product-level goal they serve: easier self-install, safer updates, migration continuity from Bitrix/older SIMAI systems, better admin UX, SitePack portability, Docara product readiness, or third-party developer ecosystem.
