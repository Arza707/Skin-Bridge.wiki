# Commands

SkinBridge commands are entered in Minecraft chat. Use `/skinbridge help` (or just `/skinbridge`) for the in-game summary.

Texture selections are sent to the server, so join a server that supports SkinBridge before changing your skin or cape. The settings screen can also be opened with `/skinbridge gui`.

## Skin source

Choose a skin provider for your player:

```text
/skinbridge source <provider> [username]
```

Available providers:

| Provider | Description |
| --- | --- |
| `current` | Capture the skin currently loaded by your own launcher profile. This source is only for yourself and does not accept a username. |
| `sklauncher` | Look up a SKlauncher profile. |
| `tlauncher` | Look up a TLauncher profile. |
| `original` | Look up a Minecraft/Mojang profile. |
| `elyby` | Look up an Ely.by profile. |
| `littleskin` | Look up a LittleSkin profile. |

Examples:

```text
/skinbridge source current
/skinbridge source sklauncher
/skinbridge source tlauncher ExamplePlayer
/skinbridge source original ExamplePlayer
```

The username is optional for provider lookups. If omitted, SkinBridge uses your current in-game name. `current` captures only the texture from your own local launcher profile; it cannot fetch another player's local texture.

## Cape source

Choose a cape independently from your skin:

```text
/skinbridge cape <provider|off|reset> [username]
```

Cape providers are `current`, `sklauncher`, `tlauncher`, `original`, `elyby`, and `littleskin`. Username behavior is the same as for skin sources; `current` captures only your own launcher cape.

```text
/skinbridge cape current
/skinbridge cape tlauncher ExamplePlayer
/skinbridge cape off
/skinbridge cape reset
```

- `off` hides your cape for SkinBridge clients.
- `reset` removes the SkinBridge cape override and uses your normal game-profile cape, if available.

## Refresh provider textures

Provider lookup results are cached for five minutes. Use `refresh` to bypass that cache and request the latest skin or cape:

```text
/skinbridge refresh <skin|cape> <provider> [username]
```

Examples:

```text
/skinbridge refresh skin tlauncher ExamplePlayer
/skinbridge refresh cape original
/skinbridge refresh skin current
```

`current` refreshes the texture captured from your own active launcher profile.

## Reset overrides

Clear your bridged skin and cape overrides and return to your normal profile textures:

```text
/skinbridge reset
```

## Open settings

Open the SkinBridge settings screen:

```text
/skinbridge gui
```

The screen provides controls for skin, cape, and saved presets.

## Publish a skin image

You can provide a direct HTTPS URL to a skin PNG:

```text
/skinbridge publish <wide|slim> <https-url>
```

Examples:

```text
/skinbridge publish wide https://example.com/skin.png
/skinbridge publish slim https://example.com/skin.png
```

The URL must use HTTPS and return a valid skin PNG with dimensions of 64x64 or 64x32. Choose `wide` for the standard model or `slim` for the slim-arm model.

## Operator skin selection

Players with game-master permission can select a skin source for an online player:

```text
/skinbridge admin skin <player> <provider> [accountName]
```

Supported providers are `sklauncher`, `tlauncher`, `original`, `elyby`, and `littleskin`. The optional `accountName` is the name to look up at that provider; if omitted, the target player's in-game name is used.

Example:

```text
/skinbridge admin skin Alex tlauncher Alex
```

The target player can still change or reset their own skin afterward; operator selections do not lock it.

## Notes

- If a provider lookup succeeds but the account has no skin, SkinBridge leaves the currently active skin unchanged.
- Provider lookups require the server to have outbound HTTPS access to the provider.
- SkinBridge shares active textures with SkinBridge clients through the server. The server keeps active textures in memory; provider responses are cached for five minutes.
- Skin and cape PNGs must be 64x64 or 64x32 and no larger than 128 KiB.
- The server limits updates to one per five seconds per player and texture type.
