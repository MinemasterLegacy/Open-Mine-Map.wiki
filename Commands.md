# Summary
OpenMineMap adds a few commands with the purpose of being able to use /tp and /tpll interchangibly. If you have permissions for one command, OpenMineMap gives you the capacity to use the other by converting the coordinatess to fit the format of the other command. Additional command are provided to augment certain features or provide information. Note that most commands listed here may only function if your destination is within the bounds of the BTE Modified Dymaxion Projection (anywhere on earth). All commands are subcommands of the /omm command.

*Note: OpenMineMap is currently a client-side only mod. This means it will be unable to detect heights and players that are outside of your cleint-side rendered area.*

# Commands

## • distortion
*Format: /omm distortion*

Calculates and returns the projection-relative distortion of your current location.

## • tpllto
*Format: /omm tpllto \<player\>*

Calculates and executes a /tpll command based on the location of a player. This command can only be used to teleport to player who is within the client's rendered area.

## • tpllwtp
*Format: /omm tpllwtp \<latitude\> \<longitude\> [altitude]*

Calculates and executes a /tp command based on /tpll parameters. If no altitude value is given, it will either be inferred from the rendered area or default to your current altitude.

## • tpwtpll
*Format: /omm tpwtpll \<x\> \<y\> \<z\>*

Calculates and executes a /tpll command based on /tp arguments. Accepts numbers and tilde notation:
 - "#.##"
 - "~#.##"
 - "~"

## • warp
*Format: /omm warp \<waypoint name\>*

Teleports you to a waypoint, identified using it's name.
