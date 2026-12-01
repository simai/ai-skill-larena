# Update Registration

Owns update server, registration server, licensing, product channels, installers, update artifacts and entitlement checks.

## Load When

- task touches `larena/update`, `larena-server-update`, `larena-server-registration`, licensing, product delivery, update archives or installer scripts;
- comparing Bitrix update flow with future Larena update flow;
- planning free/paid/internal package delivery.

## Required Knowledge

- [knowledge/update-registration.md](../../knowledge/update-registration.md)
- [knowledge/product-architecture.md](../../knowledge/product-architecture.md)

## Gatekeeper Rules

- Sites use the Composer client `larena/update`. The delivery server is `simai-dev/larena-server-update`; the private registration and licensing server is `simai-dev/larena-server-registration`.
- Server changes follow the Larena release train after merge to main.
- Users should not talk directly to registration server.
- Serve update files through controlled delivery, not public filesystem paths.
- Keep upload/temp storage non-executable and clean stale temp files.
