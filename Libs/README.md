# Vendored ServerSync

`ServerSync.dll` is the locally prepared `valheim-1.0.32-r2` compatibility build.
TrollingFishing references this file directly and merges it with ILRepack.

- Upstream: https://github.com/blaxxun-boop/ServerSync/tree/c57c2aa54e07cdcc7630d6068699ea781622323e
- License: MIT-0; see `ServerSync.LICENSE.txt`.
- Assembly version 1.0.0.0, file version 1.0.0.2.
- SHA-256 `b4228ff5275b02fb5ef3e939fb798b10e4178f84c565cee6dc0373731a653f72`.
- Preserved source, build inputs, patches and validation:
  `C:/Users/blizz/.codex/references/valheim/integrations/serversync/versions/valheim-1.0.32-r2/`.
  The input is that directory's `lib/net48/ServerSync.dll`, checked against `manifest.json`.

This revision buffers login messages through `ISocket` and creates a PlayFab
adapter only for PlayFab peers. The adapter releases its temporary work queue.
The configuration identifiers, authority checks, wire format and login message
order match the previous revision. The shared verification reports cover isolated
socket tests and local client/server runs with a separate test mod.

This is a fixed build input. Building TrollingFishing does not replace it from a global
latest path or rebuild other mods. YamlDotNet remains supplied by the project's pinned NuGet version.
