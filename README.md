# Introduction
WhiteRaven is an ongoing project to build an NES emulator written in Java. In addition to emulating the NES environment, WhiteRaven can also support online multiplayer so you can play with friends.

![alt text](http://imgur.com/OGRGdd4.png)
##### Screenshot from Balloon Fight

# Dependencies
A JDK is the only dependency. The source targets Java 8, but it builds and runs on modern JDKs as well (last verified on JDK 17). [Adoptium](https://adoptium.net/) publishes builds for every platform.

To build, you also need [Gradle](https://gradle.org/install/) (last verified on Gradle 9.6.1).

If you just want to run WhiteRaven from a release jar, a JRE is enough.

# Building WhiteRaven
From the repository root, run:

`gradle WhiteRavenLauncher WhiteRavenClient WhiteRavenServer`

If this builds successfully, you should have 3 runnable jar files under `build/libs/` which correspond to the stand alone emulator, client application, and server application:

|  Main Class | Executable  |
|---|---|
|  `screen.WhiteRavenLauncher`  | `WhiteRavenLauncher-1.0.jar`  |
|  `web.WhiteRavenClient` | `WhiteRavenClient-1.0.jar`  |
|  `web.WhiteRavenServer` | `WhiteRavenServer-1.0.jar`  |

Each of these bundles its dependencies, so it can be run directly with `java -jar`. Note that `gradle build` additionally produces `WhiteRaven-1.0.jar`, which is the plain project jar with no main class — it is not the emulator.

# Running the Emulator
You can find the appropriate jar files under the `Releases` tab, or build them yourself as described above.

Only mapper 0 (NROM) is currently supported, so games that rely on bank switching will not run.

## Stand Alone Application
You can run WhiteRaven as a stand alone java app on your machine:

`java -jar WhiteRavenLauncher-1.0.jar <rom_file>`

## Controls
| NES Button | Key |
|---|---|
| A | `R` |
| B | `Z` |
| SELECT | `Shift` |
| START | `Enter` |
| UP / DOWN / LEFT / RIGHT | Arrow keys |

## Launching a WhiteRaven Server
If you want to play online, you'll need to launch WhiteRaven on a server via the server jar:

`java -jar WhiteRavenServer-1.0.jar <rom_file>`

This command will launch a running server listening on port 8888.

Once you've launched your server, clients can connect to it via the client jar:

`java -jar WhiteRavenClient-1.0.jar <server_ip> <server_port>`

The first client to connect will automatically be assigned as `FIRST_PLAYER`. The second to connect will be assigned as `SECOND_PLAYER`. Any other clients to connect will be assigned as `VIEWER`, which means they can watch the game, but not participate.

# Development
`src/test/java/NesTestRomLauncher.java` is a manual harness rather than a JUnit test: it runs a ROM in a tight loop with no video output. Compile it with `gradle testClasses` and run it against a test ROM:

`java -cp build/classes/java/main:build/classes/java/test NesTestRomLauncher <test_rom>`

Because there are no JUnit tests to discover, the `test` task is configured with `failOnNoDiscoveredTests = false` so that `gradle build` succeeds.

# Future Extensions
- Add mapper support
- Fix bugs
