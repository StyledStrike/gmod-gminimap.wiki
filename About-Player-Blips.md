GMinimap automatically handles blips for players. You can fine tune how thats done with the following functions.

## Examples

On a server with [ULX Buildmode](https://steamcommunity.com/sharedfiles/filedetails/?id=1308900979), don't let PvP players see others on the minimap.

```lua
timer.Create( "Example.HidePlayerBlips", 1, 0, function()
    -- periodically check in ULX Buildmode's NWBool value
    local isInBuild = LocalPlayer():GetNWBool( "_Kyle_Buildmode" )

    -- only let the local player see others while in build mode
    GMinimap:SetCanSeePlayerBlips( isInBuild )
end )
```

## GMinimap:SetCanSeePlayerBlips

```lua
GMinimap:SetCanSeePlayerBlips(canSee: boolean)
```

Use this to show/hide the built-in player blips for the local player only

## Player:SetBlipIcon

```lua
Player:SetBlipIcon(icon?: string)
```

Set the icon path for a player's blip. Can be either a URL or a image file on the materials folder. Use `nil` to restore the default icon.

**Note:** Player dead or in a vehicle icons overrides this.

## Player:SetBlipScale

```lua
Player:SetBlipScale(scale?: number)
```

Set the icon scale for a player's blip. Use `nil` to restore to default.

## Player:SetBlipColor

```lua
Player:SetBlipColor(color?: Color)
```

Set the icon color for a player's blip. Use `nil` to restore to default.

**Note:** It's always black when the player is dead.