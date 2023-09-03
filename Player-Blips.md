GMinimap automatically handles blips for players. You can fine tune the blips (or if they should be visible at all) with the following functions.

## ![client](https://github.com/StyledStrike/gmod-gminimap/assets/14253048/53e9f007-2e54-4a98-b6ea-b6e1a78b4a31) GMinimap:SetOnlySameTeamBlips

```lua
GMinimap:SetOnlySameTeamBlips(sameTeamOnly: boolean)
```

Use this to set if the local player can only see players from the same team on the minimap.

## ![client](https://github.com/StyledStrike/gmod-gminimap/assets/14253048/53e9f007-2e54-4a98-b6ea-b6e1a78b4a31) GMinimap:SetCanSeePlayerBlips

```lua
GMinimap:SetCanSeePlayerBlips(canSee: boolean)
```

Use this to set if the local player can see **all** players on the minimap. Overrides `GMinimap:SetOnlySameTeamBlips`.

#### Example

On a server with [ULX Buildmode](https://steamcommunity.com/sharedfiles/filedetails/?id=1308900979), don't let PvP players see other players.

```lua
timer.Create( "Example.HidePlayerBlips", 1, 0, function()
    -- periodically check in ULX Buildmode's NWBool value
    local isInBuild = LocalPlayer():GetNWBool( "_Kyle_Buildmode" )

    -- only let the local player see others while in build mode
    GMinimap:SetCanSeePlayerBlips( isInBuild )
end )
```

## ![client](https://github.com/StyledStrike/gmod-gminimap/assets/14253048/53e9f007-2e54-4a98-b6ea-b6e1a78b4a31) Player:SetBlipIcon

```lua
Player:SetBlipIcon(icon?: string)
```

Set the icon path for a player's blip. Can be either a URL or a image file on the materials folder. Use `nil` to restore the default icon.

**Note:** "Dead" and "in a vehicle" icons overrides this.

#### Example

```lua
for _, ply in ipairs( player.GetAll() ) do
    if ply == LocalPlayer() then
        -- make the local player use a tank icon
        ply:SetBlipIcon( "gminimap/blips/tank.png" )
    else
        -- make other players use a cat icon from the web
        ply:SetBlipIcon( "https://cdn3.emoji.gg/emojis/2319-astonished-cat.png" )
        ply:SetBlipScale( 2 )
    end
end
```

## ![client](https://github.com/StyledStrike/gmod-gminimap/assets/14253048/53e9f007-2e54-4a98-b6ea-b6e1a78b4a31) Player:SetBlipScale

```lua
Player:SetBlipScale(scale?: number)
```

Set the icon scale for a player's blip. Use `nil` to restore to default.

**Note:** "Dead" and "in a vehicle" icons overrides this.

## ![client](https://github.com/StyledStrike/gmod-gminimap/assets/14253048/53e9f007-2e54-4a98-b6ea-b6e1a78b4a31) Player:SetBlipColor

```lua
Player:SetBlipColor(color?: Color)
```

Set the icon color for a player's blip. Use `nil` to restore to default.

**Note:** "Dead" and "in a vehicle" icons overrides this.