**English** | [中文](Config-zh)

# Configuration Reference

The main configuration file is `config.yml` located in the plugin's data folder.

Other data files in the plugin folder:

| File | Purpose |
| :--- | :--- |
| `config.yml` | Global settings (display, sounds, minecart behavior) |
| `lines.yml` | Line data storage |
| `stops.yml` | Stop data storage |
| `portals.yml` | Portal data storage |
| `lang/` | Localization files directory |

---

## titles

Title, subtitle, and actionbar display settings for various ride states.

### titles.stop_continuous

Displayed while a player is inside a stop area.

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | boolean | `true` | Enable continuous stop display |
| `interval` | int | `40` | Refresh interval in ticks |
| `always` | boolean | `true` | `true` = always shown while inside stop, `false` = shown once on entry |
| `title` | string | `&b{stop_name}` | Title text (supports placeholders) |
| `subtitle` | string | `&d➔ {terminus_name} &8\| &e» {next_stop_name} &8\| &a⇄ {stop_transfers}` | Subtitle text |
| `actionbar` | string | `&fRight-click rail to board &7[&r{line_color_code}{line}&7]` | Actionbar text |
| `start_stop.title` | string | `&b{stop_name}` | Title at origin station |
| `start_stop.subtitle` | string | `&d➔ {terminus_name} &8\| &fOrigin &8\| &a⇄ {stop_transfers}` | Subtitle at origin station |
| `start_stop.actionbar` | string | `&fRight-click rail to board &7[&r{line_color_code}{line}&7]` | Actionbar at origin station |
| `end_stop.title` | string | `&b{stop_name}` | Title at terminal station |
| `end_stop.subtitle` | string | `&c🛑 Terminal Station &8\| &a⇄ {stop_transfers}` | Subtitle at terminal station |
| `end_stop.actionbar` | string | `&cEnd of line. Please allow passengers to exit.` | Actionbar at terminal station |
| `fade_in` | int | `10` | Fade-in duration in ticks (only when `always: false`) |
| `stay` | int | `40` | Stay duration in ticks (only when `always: false`) |
| `fade_out` | int | `10` | Fade-out duration in ticks (only when `always: false`) |

**Placeholders:**
- `{stop_name}` — Stop display name
- `{line}` — Line display name
- `{line_color_code}` — Line color code (e.g. `&9`)
- `{terminus_name}` — Terminus description
- `{next_stop_name}` — Next stop name
- `{stop_transfers}` — Transfer line names at this stop

### titles.arrive_stop

Displayed when the minecart arrives at a stop.

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | boolean | `true` | Enable arrival display |
| `title` | string | `&b{stop_name}` | Arrival title |
| `subtitle` | string | `&7Next: &e{next_stop_name} &8\| &a⇄ {stop_transfers}` | Arrival subtitle |
| `fade_in` | int | `10` | Fade-in duration in ticks |
| `stay` | int | `40` | Stay duration in ticks |
| `fade_out` | int | `10` | Fade-out duration in ticks |

### titles.terminal_stop

Displayed when the minecart arrives at a terminal stop.

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | boolean | `true` | Enable terminal display |
| `title` | string | `&b{stop_name}` | Terminal title |
| `subtitle` | string | `&c🛑 Terminal &8\| &a⇄ {stop_transfers}` | Terminal subtitle |
| `fade_in` | int | `10` | Fade-in duration in ticks |
| `stay` | int | `60` | Stay duration in ticks |
| `fade_out` | int | `10` | Fade-out duration in ticks |

### titles.departure

Displayed while the minecart is departing (after boarding, during travel).

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | boolean | `true` | Enable departure display |
| `interval` | int | `40` | Refresh interval in ticks |
| `title` | string | `&e» {next_stop_name}` | Departure title |
| `subtitle` | string | `&d➔ {terminus_name}` | Departure subtitle |
| `actionbar` | string | `&7Departing... Please stand clear of the doors.` | Departure actionbar |
| `fade_in` | int | `5` | Fade-in duration in ticks |
| `stay` | int | `40` | Stay duration in ticks |
| `fade_out` | int | `5` | Fade-out duration in ticks |

### titles.waiting

Displayed while the player is waiting for the minecart to depart.

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | boolean | `true` | Enable waiting display |
| `interval` | int | `20` | Refresh interval in ticks |
| `title` | string | `&fDeparting Soon` | Waiting title |
| `subtitle` | string | `&7Current: &a{stop_name} &8\| &7Next: &e{next_stop_name}` | Waiting subtitle |
| `actionbar` | string | `&e⚠ Departing in &c{countdown}s` | Waiting actionbar |

---

## sounds

Sound configuration for various ride events.

### sounds.departure

Sound played on departure.

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | boolean | `true` | Enable departure sound |
| `initial_delay` | int | `0` | Delay before playing in ticks |
| `notes` | list | (2 pling notes) | Note sequence (see format below) |

### sounds.arrival

Sound played on arrival.

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | boolean | `true` | Enable arrival sound |
| `initial_delay` | int | `20` | Delay before playing in ticks |
| `notes` | list | (3 chime notes) | Note sequence |

### sounds.station_arrival

Sound played when train arrives at station (platform chime).

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | boolean | `true` | Enable station arrival sound |
| `initial_delay` | int | `0` | Delay before playing in ticks |
| `notes` | list | (bass drum + snare) | Note sequence |

### sounds.waiting

Looping sound while waiting for departure.

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | boolean | `true` | Enable waiting sound |
| `initial_delay` | int | `0` | Delay before playing in ticks |
| `interval` | int | `20` | Loop interval in ticks |
| `notes` | list | (1 clic note) | Note sequence |

**Note format:** `TYPE,PITCH,VOLUME,INSTRUMENT,DELAY`
- `TYPE`: `NOTE` (noteblock) or `CUSTOM` (custom sound)
- `PITCH`: 0-24 (F#3 to F#5)
- `VOLUME`: 0.0-1.0
- `INSTRUMENT`: `PIANO`, `BASS`, `SNARE`, `CLICKS`, `BASS_DRUM`, `BELL`, `FLUTE`, `CHIME`, `GUITAR`, `XYLOPHONE`, `IRON_XYLOPHONE`, `COW_BELL`, `DIDGERIDOO`, `BIT`, `BANJO`, `PLING`
- `DELAY`: Delay in ticks before this note plays (relative to start)

---

## economy

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | boolean | `true` | Enable economy billing (requires Vault) |

---

## scoreboard

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | boolean | `true` | Enable scoreboard display |
| `styles.current_stop` | string | `&6☛ &l` | Current stop style |
| `styles.passed_stop` | string | `&8▼ &7&o` | Passed stop style |
| `styles.waiting_next_stop` | string | `&f▽ &l` | Waiting next stop style |
| `styles.moving_next_stop` | string | `&6☛ &l` | Moving next stop style |
| `styles.terminal_stop` | string | ` ◇ &f&n` | Terminal stop style |
| `styles.next_stop` | string | `&a○ ` | Next stop style (fallback) |
| `styles.other_stops` | string | `&7· ` | Other stops style (fallback) |
| `styles.folding_symbol` | string | `     &8...     ` | Folding symbol for long routes |
| `line_symbol` | string | `❙` | Line symbol (colored automatically) |

---

## speed_control

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `mode` | string | `VANILLA_MOMENTUM` | `VANILLA_MOMENTUM` or `BLOCK_BASED` |
| `worlds.default.<MATERIAL>` | double | — | Block speed mapping (BLOCK_BASED mode) |
| `worlds.<world_name>.<MATERIAL>` | double | — | Per-world block speed override |

In `BLOCK_BASED` mode, the minecart speed is determined by the block below the rail.

---

## map_integration

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | boolean | `false` | Enable web map integration |
| `provider` | string | `AUTO` | `AUTO`, `BLUEMAP`, `DYNMAP`, or `SQUAREMAP` |
| `marker_set_label` | string | `Metro Network` | Label displayed in map layer panel |
| `default_visible` | boolean | `true` | Show layer by default on the web map |
| `line_width` | int | `3` | Default line width in pixels |
| `show_stop_markers` | boolean | `true` | Show POI markers for each stop |
| `show_transfer_info` | boolean | `true` | Show transfer info on stop markers |
| `refresh_delay_ticks` | int | `20` | Map refresh merge delay after data changes |

---

## route_recording

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `min_sample_distance_blocks` | double | `1.0` | Min distance between raw samples while recording |
| `simplify_collinear_points` | boolean | `true` | Remove collinear points before saving |
| `simplify_epsilon_blocks` | double | `0.15` | Collinear simplification tolerance |

---

## portals

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | boolean | `true` | Enable minecart portals |
| `trigger_block` | string | `CRYING_OBSIDIAN` | Block type below the rail that triggers portal |
| `teleport_delay` | int | `5` | Teleport delay in ticks |
| `effects.particles` | boolean | `true` | Show particle effects on teleport |
| `effects.sound` | boolean | `true` | Play sound on teleport |

---

## settings

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `selection_tool` | string | `GOLDEN_SHOVEL` | Tool used for selecting stop corners |
| `default_language` | string | `en_US` | Default language (`zh_CN`, `zh_TW`, `en_US`, `de_DE`, `es_ES`, `nl_NL`, `tr_TR`) |
| `safe_mode.enabled` | boolean | `true` | Enable safe mode |
| `safe_mode.entity_push_protection` | boolean | `true` | Prevent entities from pushing metro minecarts |
| `safe_mode.damage_protection` | boolean | `true` | Prevent attacks/damage to metro minecarts |
| `safe_mode.movement_assist` | boolean | `true` | Restore minimal momentum when stalled |
| `safe_mode.passenger_rail_break_protection` | boolean | `true` | Prevent passengers from breaking rails |
| `safe_mode.min_cruise_speed` | double | `0.08` | Horizontal speed threshold for stall detection |
| `safe_mode.stall_recovery_ticks` | int | `8` | Stall detection interval in ticks |
| `cart_speed` | double | `0.3` | Minecart movement speed |
| `cart_spawn_delay` | int | `60` | Delay before minecart spawns (ticks) |
| `cart_despawn_delay` | int | `0` | Delay before minecart despawns after exit (ticks) |
| `cart_departure_delay` | int | `100` | Delay before automatic departure after boarding (ticks) |
| `interact_cooldown` | int | `2000` | Interact cooldown in milliseconds |
| `minecart_pending_timeout` | int | `60000` | Minecart pending timeout in milliseconds |
| `debug.enabled` | boolean | `false` | Enable debug logging |
| `debug.train_state_transitions` | boolean | `true` | Log train state transitions |
| `debug.interaction_flow` | boolean | `true` | Log player interaction flow |
| `debug.scoreboard` | boolean | `true` | Log scoreboard diagnostics |

---

## derailment

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `explosion.enabled` | boolean | `false` | Enable derailment explosions |
| `explosion.power` | double | `4.0` | Explosion power (4.0 = TNT) |
| `explosion.set_fire` | boolean | `false` | Explosion causes fire |
| `explosion.break_blocks` | boolean | `false` | Explosion breaks blocks |
