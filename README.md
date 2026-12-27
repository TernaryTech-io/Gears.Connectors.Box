# Gears.Connectors.Box

Use a Box folder as connected storage in Gears.

This is the Box connector for Gears, a self-hosted low-code builder for data-driven applications.
Install it from **Administration › Settings › Connectors** in Gears.

> Early and actively evolving, so it may change. It targets `net10.0`.

## What it adds

- **Storage:** a Box folder, with Box's event stream as its change feed.
- **Folder picker:** choose the folder from a list.

## Credentials

Add one to the project's Vault:

| Credential | Description |
| --- | --- |
| **Box app** | A Box Platform app with Server Authentication (Client Credentials Grant), authorized by the enterprise's admin. Share folders with its service account, or act as a user. |
| **Box sign-in** | Someone signs in once, with Connect. Needs a Box Platform app with User Authentication (OAuth 2.0) and Gears' callback as its redirect URI. |

## Pipeline nodes

| Node | Description |
| --- | --- |
| **Box: Share link** | Gives a file or folder a shared link. |
| **Box: Set metadata** | Sets a file's or folder's metadata, from an enterprise template or as free-form properties. |

## Building from source

```bash
dotnet build
dotnet test --project tests/Gears.Connectors.Box.Tests
```

The tests use a fake service. To run them against the real one too, set `GEARS_BOX`; the comments in `tests/` say what
it holds.

It's built on [Gears.Core](https://github.com/TernaryTech-io/Gears.Core), at the version `GearsCoreVersion` sets in
`Directory.Packages.props`. It calls Box's REST API directly, with no Box SDK.

## License

[Mozilla Public License 2.0](https://github.com/TernaryTech-io/Gears.Connectors.Box/blob/main/LICENSE). Dependencies keep their own licenses.
