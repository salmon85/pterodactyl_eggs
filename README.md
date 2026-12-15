# Pterodactyl Eggs

Custom Pterodactyl eggs for my panel at gameservers.playandrepeat.com.

## CurseForge Generic

`egg-curseforge-generic.json` — installs CurseForge Minecraft modpacks
(Forge, NeoForge, Fabric, Quilt; client packs and separate server packs)
on a Pterodactyl server from a project ID, slug or full curseforge.com URL.

A CurseForge API key is required. Get one at https://console.curseforge.com
and set it in the egg's `API_KEY` variable. Files are downloaded from
CurseForge at install time via the official API
(`api.curseforge.com/v1`, `x-api-key` header). The egg checks each file's
`isAvailable` flag and will not download files whose author has disabled
third-party distribution. No CurseForge files are hosted, mirrored, cached
or bundled by this project.

Variables:

| Variable | Required | Description |
|---|---|---|
| `PROJECT_ID` | yes | Project ID, slug or curseforge.com URL. Use `zip` with an uploaded `server.zip` for manual installs. |
| `VERSION_ID` | no | Specific pack file ID, or `latest` (default). |
| `API_KEY` | yes | CurseForge API key from https://console.curseforge.com |
| `SERVER_ZIP_URL` | no | Direct link to a pack zip; takes precedence over `PROJECT_ID`. |

## Import

Pterodactyl Admin → Nests → Import Egg → upload `egg-curseforge-generic.json`,
then assign it to a server and set the variables above.
