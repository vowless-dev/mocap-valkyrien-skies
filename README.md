# Mocap Plus - Valkyrien Skies

Keeps actors on moving ships of [Valkyrien Skies](https://modrinth.com/mod/valkyrien-skies). The ship moves like it did while recording, and actors stay at the same place on it. If it doesn't exist anymore, they play where they were recorded.

Needs [Mocap Plus](https://modrinth.com/mod/mocap-plus). Only needed on the server.

## Building

Put the Mocap Plus and Valkyrien Skies jars in `libs/fabric` and `libs/neoforge` (with `-local` at the end of the name there), the libraries from inside of Valkyrien Skies in `libs/nested` and run `gradlew build`.
