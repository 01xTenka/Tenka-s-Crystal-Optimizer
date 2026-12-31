Tenkas Crystal Optimizer

Client-side Fabric mod for crystal PvP on Minecraft 1.21.11.

Drop the jar in the mods folder and it works out of the box. Every feature can be toggled in the config: Mod Menu -> Tenkas Crystal Optimizer, the /crystaloptimizer config command, or an optional keybind (unbound by default).

The mod only improves local visuals, sound and input handling. The server stays in full control - no automation, no cooldown skipping, no extra packets.

Features

Crystal Prediction and Responsiveness

    Instant Place - predicted crystals render through the vanilla pipeline the moment you right-click, without being added to the world. When the real crystal arrives, it takes over smoothly. If a real crystal already exists in that spot, the ghost is removed instantly with no doubling.

    Instant Break - attacked crystals skip rendering until the server confirms. Entity data, targeting and packets are untouched; if the server disagrees, the crystal reappears.

    Adaptive Prediction Window - waits according to your real ping (EMA) and jitter: ping x 1.25 + jitter x 3 + 250 ms, clamped to 350-1500 ms.

    Anti Ghost-Ping - late or lost packets are cleaned up against actual server state, so nothing stays stuck and nothing is lost.

    Placement Validation - checks for a crystal in hand, a valid base (obsidian/bedrock), air in the target cell, and no entities in it. Limits: 16 predictions / 64 hidden crystals.

Combat Clarity and Audio

    Instant Explosion Sound - plays right on hit; the duplicate vanilla sound for that spot is muted.

    No Explosion Particles - flash, smoke and block debris are removed so the crosshair stays clear.

    No Camera Tilt - explosion camera shake/tilt is disabled. Melee shake and death tilt stay vanilla.

    No Hurt Flash - entities no longer flash red from explosion damage.

    Spin and Bounce Sliders (0-500%) - rotation and bobbing speed are adjusted separately (100% = vanilla).

Controls and QoL

    Held Crystal Size (25-100%) - shrink the crystal model in your hand so it does not block your view.

    Fast Placement Swing - the arm swing after placing a crystal finishes sooner. Only crystal placement is affected; swords and other items keep full vanilla animation.

    No Digging (Crystal Focus) - obsidian and bedrock are not mined while holding an end crystal and holding attack. Hold Shift to dig normally.

    Ghost Crystals Cannot Be Clicked - clicks pass through predicted crystals to the real block or crystal behind them.

    Hitboxes - white boxes for players and crystals, red for the crystal under your crosshair. Yields automatically to vanilla F3+B and any mod with hitbox in its ID; hidden behind blocks.

Config, Commands and Compatibility

    Mod Menu Screen - vanilla-style widgets, English + Russian localization, tooltips for every option.

    Commands - /crystaloptimizer on | off | toggle | config | status.

    Quick Toggle Keybind - unbound by default; can be set in Controls.

    Other Optimizer Detection - if HCsCR, ClientSideCrystals, Rawnet, Kinds, mmcf or a similar crystal optimizer is installed, predictions turn off automatically to avoid double crystals. Visual cleanup and the no-digging guard keep working.

    Server Opt-Out - listens to crystaloptimizersync:disable and tenkascrystaloptimizer:disable (empty S2C payload in play phase). If requested by the server, the mod fully disables itself for the session; /crystaloptimizer status shows Disabled by server.

Default Settings (First Launch)

    Enabled: Instant Place, Instant Break, Explosion Sound, No Digging, Anti Ghost-Ping.

    Disabled (Full Vanilla): explosion particles, camera tilt, hurt flash, hitboxes, Fast Swing; all sliders at 100%.

Requirements

    Minecraft Java Edition 1.21.11

    Fabric Loader 0.16+

    Java 21

    Client-side only (not needed on the server)

    Mod Menu is optional (17.x)
