# Mocap Plus - Valkyrien Skies

Keeps actors on moving ships of [Valkyrien Skies](https://modrinth.com/mod/valkyrien-skies). The ship moves like it did while recording, and actors stay at the same place on it. If it doesn't exist anymore, they play where they were recorded.

If only actors should be played, disable `replay_ships` in the settings of Mocap Plus (in the menu, or `/mocap settings addons valkyrien_skies replay_ships false`). They still keep their place on it, wherever it is. It can also be different for each recording, with the modifier `addon_setting`.

Needs [Mocap Plus](https://modrinth.com/mod/mocap-plus) 1.5.4 or newer. Only needed on the server.

## Building

Put the Mocap Plus and Valkyrien Skies jars in `libs/fabric` and `libs/neoforge` (with `-local` at the end of the name there), the libraries from inside of Valkyrien Skies in `libs/nested` and run `gradlew build`.
