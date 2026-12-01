# Platform Scope

## Entry App

The entry app lives in the `simai-dev/larena` repository. Its Composer project name is `simai/larena`. It provides the installation and readiness path for the free starter set.

Do not treat `simai/larena` as the full platform implementation or as the package source of truth. It connects official packages, provides install/readiness tooling and documents the starting path.

Allowed work:

- Laravel app install/readiness diagnostics;
- root `composer.json`, docs and env examples;
- install instructions and health checks;
- package graph verification;
- smoke and runtime checks.

## Larena Packages

`larena-*` repositories / `larena/*` Composer packages implement CMS/platform capabilities and are the primary source of platform code.

Expected surfaces:

- service provider;
- routes;
- config;
- migrations;
- commands;
- language files;
- tests;
- `module.yaml`;
- package README/SPEC/CHANGELOG when present.

## Development Workspace

A monorepo/workspace may exist for technical cross-package development, local path repositories and combined QA. It is development-only and must not replace the customer-facing bootstrap/update-server distribution model.

## Update And Registration

- Sites consume updates through the Composer client `larena/update`, which absorbed `update-client` on 24 November 2026.
- The update server is the separate product `simai-dev/larena-server-update`. It accepts the `test` channel at `update.larena.dev` as of 29 November 2026.
- Registration and licensing belong to `simai-dev/larena-server-registration`. The former `larena-update-registration` repository is archived.

## SitePack

SitePack is platform-neutral data transport. Larena should use an adapter/package for import/export, not change the core standard for Larena-only needs.

## Larena And Migration References

Larena is the canonical product/platform identity for backend packages, access, settings, props, storage, REST, admin and update flows.

SIMAI Framework (formerly "SF5") is the frontend/UI layer owned by `$framework`; Larena consumes it through `larena/ui` and the component package `pro`, already used on main. The former `larena` component aliases are transitional until 1 January 2027. Do not name new Larena backend contracts after the framework.

Bitrix and older SIMAI implementations may provide migration references and adapter targets. They should not define Larena's package identity, runtime architecture or public product naming.

## Docara

Milestone В1 delivers the private SIMAI knowledge base. A space is an area inside a site (option Б). The solution uses shared storage, layout, access, auth and search packages. Follow stages Э1–Э5 and the acceptance scenarios in Larena Specs, `docs/project-management/docara-on-larena/tz-draft.md`.

## Larena Panel

Larena Panel is free for operators managing their own servers, with two levels of access. Development of its UI is paused until the shared Framework editor is available. Clients, resellers and billing are outside Panel scope. Customer CMS installations in В2 go through the registration server (R-32).

## SIMAI Framework Layer DNA

Preserve the meaning of the SIMAI Framework `/simai` and `/simai.data` system-library and
overlay layers, but implement it through Laravel-native package resources,
storage, database registries and adapters. Cross-platform mapping:
[../knowledge/simai-layer-dna.md](../knowledge/simai-layer-dna.md).
