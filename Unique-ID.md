The Unique ID System script is designed to automatically generate and manage unique player IDs on the FiveM server. It also includes access control, the ability to activate/deactivate players, logging via Discord Webhook, and integration with other resources via exports.

## Dependency
- `oxmysql`
- If you are using `QBcore`, remove the `connectqueue` resource



## Install

1. Download the script from https://portal.cfx.re/
2. Move it to the resource folder
3. Specify in server.cfg -> `ensure unique_id`
4. Start and connect in server
### Setting up the configuration
```lua
Config = {}

Config.Debug = false

Config.Locale = "en"
Config.DefaultStatus = 0 -- 0 - inactive, 1 - allow

Config.LicenseType = "steam" -- dependency: server.cfg -> set steam_webApiKey ""
Config.LicenseTypeCheckAdmin = "license"

Config.CheckDuplicateLicense = true

Config.Contact = "https://discord.gg/"

Config.WebhookURL = ""

```
Parameters:
- `Config.Locale = "en"` - The language that will be used
- `Config.DefaultStatus = 0` - If 0 you will need to "approve" each player via the `allowid id` command. If 1 players will be able to enter the server and will be assigned a unique id.
- `Config.LicenseType = "steam"` - steam, licence (FiveM), licence2 (RockStar)
  - If you are using `"steam"` you need to set `set steam_webApiKey "KEY"` in `server.cfg` | KEY = http://steamcommunity.com/dev/apikey
- `Config.LicenseTypeCheckAdmin` = "license" - Administrators license, type must match what you specify in `admins.lua`
  - `['license:00000000...'] = true,`, `['license2:00000000...'] = true,`, `['steam:00000000...'] = true,`
- `Config.CheckDuplicateLicense` - If you are using ESX, or other frameworks that already have a check for duplicate licenses, then this parameter must be set to `false`
- `Config.Contact` - Contact information to get "approval" for your unique id
- `Config.WebhookURL` - Log Connecting Player in server

## Commands:
- `/allow` { unique id } { true/false }
- `/checkid` { unique id } { true/false }

## Exports:
```lua
-- EXEMPLE
local id = PlayerPedId()

local dynamicId = exports['unique_id']:getDynamicId(id)
local uniqueId = exports['unique_id']:getUniqueId(dynamicId)
local license = exports['unique_id']:getLicenseByUniqueId(uniqueId)
```
### Example command
```lua
-- server side
RegisterCommand('test', function(source, args, rawCommand)

    if not args[1] then
        print('err id')
        return
    end

    local id = tonumber(args[1])
    
    local dynamicId = exports['unique_id']:getDynamicId(id)
    local uniqueId = exports['unique_id']:getUniqueId(dynamicId)
    local license = exports['unique_id']:getLicenseByUniqueId(uniqueId)

    print(uniqueId)
    print(dynamicId)
    print(json.encode(license, {indent = true}))
end)
``` 
