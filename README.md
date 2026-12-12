# Laminat Client — starter project

Fabric client mod for Minecraft Java 1.21.4, targeting Java 21.

## Included
- ClickGUI: default **Left Arrow**; rebind it in Options → Controls → Key Binds → Laminat Client.
- HUD Editor: default **Right Arrow**; drag the watermark.
- ON/OFF module switches.
- Config persistence in `.minecraft/config/laminat-client.json`.
- Five editable command macros in the in-game Command Macros screen.
- Macro keybinds appear in Options → Controls → Key Binds → Laminat Client.
- Macro text is saved in `.minecraft/config/laminat-macros.json`.
- Coordinates, FPS, status-effect names/levels/timers.
- Better Near panel shows visible nearby players within 100 blocks (not through walls).

## Build
1. Install 64-bit JDK 21.
2. Open the project in IntelliJ IDEA and import as a Gradle project.
3. Run `gradlew.bat build` on Windows or `./gradlew build` on Linux/macOS.
4. Output: `build/libs/laminat-client-1.0.0.jar`.

## Install
Install Fabric Loader and Fabric API for Minecraft 1.21.4 in the chosen Legacy Launcher or Prism Launcher instance, then copy the built JAR into that instance's `mods` folder.

## Notes
This is still an early starter project. Not every planned module is implemented yet; for example, the Armor HUD toggle is currently a placeholder. Some APIs may need small adjustments during the first Gradle compile. No anti-cheat bypass or hidden combat automation is included.

## Russian module descriptions
The ClickGUI shows each module's English name and a short Russian explanation directly underneath it.
