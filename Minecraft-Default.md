# minecraft.DEFAULT

`minecraft.DEFAULT` is an alias for [`minecraft.vanilla`](https://github.com/SectorAlpha/AlphaGSM/blob/master/docs/servers/servers/minecraft-vanilla.md).

```bash
alphagsm myserver create minecraft.DEFAULT
```

See the [[minecraft.vanilla|Minecraft-Vanilla]] guide for full details.

## Resetting the World

Stop the server, then run `alphagsm mymc reset-world` (or `wipe`). AlphaGSM
lists the world data to delete and asks for confirmation. Add `-Y` to skip the
prompt. Run `start` afterwards to generate a fresh world.

See [[world creation and reset|World-Management]] for exactly which files
are removed and the supported layouts.
