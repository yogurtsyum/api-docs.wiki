Welcome to the docs of my API that does some random stuff.   
Base URL: `https://lengo.dev/api/`

## Roblox Verification
### `/verification/:id`
This uses the [Bloxlink](https://blox.link) and [verify.eryn.io (RoVer)](https://verify.eryn.io) API.
>>> __Response Values:__   
**`status`** Either `ok` or `error`   
**`id`** Only present if `status` is `ok`. The Roblox ID of the user.