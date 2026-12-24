# Breeze X Enchants — Administrator Guide

**Plugin:** Breeze X Enchants
**Author:** Four
**Version:** 1.0.0
**Supported Servers:** Paper 1.21.1 – 1.21.4 *(and gracefully continues on 1.21.5+)*

---

## 1. Installation

1. Drop `BreezeXEnchants-1.0.0.jar` into your server's `plugins/` folder.
2. Restart (or `/reload confirm`) the server.
3. A `plugins/BreezeXEnchants/config.yml` will be generated automatically on first launch.

> [!IMPORTANT]
> This plugin requires **Paper** (not Spigot). It will not load on Spigot because it uses Paper-exclusive APIs.

---

## 2. Building from source

```bash
# Clone / download the project, then run:
cd "Breeze X Enchants"
./gradlew build
# Output JAR: build/libs/BreezeXEnchants-1.0.0.jar
```

**Requirements:** JDK 21+, internet access for first-time Gradle dependency download.

Run unit tests:
```bash
./gradlew test
```

---

## 3. Commands

| Command | Usage | Permission | Default |
|---|---|---|---|
| `/fadd` | `/fadd <enchantment> <level>` | `breezexenchants.fadd` | OP only |
| `/fremove` | `/fremove <enchantment>` | `breezexenchants.fremove` | OP only |

### Examples

```
/fadd sharpness 8
/fadd fire_protection 10
/fremove sharpness
/fadd bane_of_arthropods 15
```

**Enchantment names** follow the vanilla registry key format (lower_snake_case):
`sharpness`, `smite`, `bane_of_arthropods`, `protection`, `fire_protection`,
`blast_protection`, `projectile_protection`, `feather_falling`, `efficiency`,
`fortune`, `looting`, `fire_aspect`, `sweeping_edge`, `power`, `punch`, `flame`,
`unbreaking`, `thorns`, `impaling`, `riptide`, `loyalty`, `channeling`,
`depth_strider`, `frost_walker`, `soul_speed`, `swift_sneak`, `respiration`,
`aqua_affinity`, `binding_curse`, `vanishing_curse`, `mending`, `silk_touch`

---

## 4. Permissions

| Permission | Description | Default |
|---|---|---|
| `breezexenchants.fadd` | Use `/fadd` | OP |
| `breezexenchants.fremove` | Use `/fremove` | OP |
| `breezexenchants.*` | All commands | OP |

Grant a specific permission to a group (e.g., with LuckPerms):
```
/lp group admin permission set breezexenchants.fadd true
```

---

## 5. Configuration (config.yml)

### Custom Lore Section

```yaml
custom-lore:
  enabled: true          # Set to false to use vanilla tooltips
  normal-color: "&7"     # Color for standard levels
  over-level-color: "&b" # Color for over-leveled enchants (Aqua glow)
  curse-color: "&c"      # Color for curse enchantments
```

Setting `custom-lore.enabled: false` disables the visual overhaul but **does not** affect the actual gameplay effects. Enchantments will still work at custom levels.

### Enchantment Section

Each vanilla enchantment has its own block:

```yaml
enchantments:
  sharpness:
    max-level: 20        # Absolute ceiling for /fadd
    formula: LINEAR      # LINEAR | EXPONENTIAL | LOGARITHMIC
    modifier: 1.25       # Formula-specific multiplier (see below)
```

### Scaling Formulas

| Formula | Extra effect formula | Best for |
|---|---|---|
| `LINEAR` | `extraLevels x modifier` | Simple, predictable, easy to balance |
| `EXPONENTIAL` | `vanillaValue x (modifier^extraLevels - 1)` | Rapid power growth at high levels |
| `LOGARITHMIC` | `vanillaValue x modifier x ln(extraLevels + 1)` | Diminishing returns, balanced servers |

**Sharpness example (LINEAR, modifier=1.25):**

| Level | Vanilla damage bonus | Extra bonus | Total extra |
|---|---|---|---|
| V (vanilla max) | +3.0 | +0.0 | +3.0 |
| VI | +3.0 | +1.25 | +4.25 |
| VIII | +3.0 | +3.75 | +6.75 |
| X | +3.0 | +6.25 | +9.25 |

---

## 6. How it works

### Storage
Custom levels above the vanilla cap are stored in the item's `PersistentDataContainer` under keys like `breezexenchants:enc_sharpness`. The actual Bukkit enchantment on the item is always set to `min(customLevel, vanillaMax)`, so vanilla code remains correct. The plugin adds the extra delta via event listeners.

### What custom levels affect

| Enchantment | Extra effect source |
|---|---|
| Sharpness | Extra damage added in EntityDamageByEntityEvent |
| Smite / Bane / Impaling | Extra damage vs specific mob types |
| Fire Aspect | Extra fire ticks added to victim |
| Sweeping Edge | Extra sweep damage added |
| Protection types | Extra % damage reduction in EntityDamageEvent |
| Thorns | Extra trigger chance + extra reflect damage |
| Power | Arrow damage multiplied via metadata tag |
| Flame | Extra fire duration on hit via metadata |
| Punch | Extra knockback on arrow hit via metadata |
| Fortune | Multiplied block drops in BlockDropItemEvent |
| Looting | Extra common mob drops in EntityDeathEvent |

### Anvil behaviour
- Same level on both slots -> level + 1 (capped at configured max).
- Different levels -> higher level wins.
- Custom PDC data is correctly propagated to the result item.

### Grindstone behaviour
- All custom PDC data is stripped. The item reverts to a plain item as if the enchantment never existed.

---

## 7. Compatibility notes

- **Hoppers / item transfers:** Items retain PDC data through all inventory operations; no special handling needed.
- **Death drops:** PDC data survives death drops naturally (it is on the ItemStack).
- **Conflict with other enchant plugins:** The plugin checks vanilla conflict rules before applying enchants. It does not interfere with other plugins' enchantments unless they share the same Bukkit enchant type.

---

## 8. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Unknown enchantment" in /fadd | Typo or wrong key name | Use Tab to autocomplete |
| Enchantment not showing in tooltip | custom-lore.enabled: false | Set to true in config |
| Item compatibility error | Trying to apply e.g. Sharpness to boots | Only valid combinations work |
| No extra damage above vanilla | Level at or below vanilla max cap | Use a level higher than the vanilla max |
| Server warning on startup | Version not in tested list | Plugin still works; please report any issues |

---

## 9. Version support

| Version | Status |
|---|---|
| 1.21.1 | Fully tested |
| 1.21.2 | Fully tested |
| 1.21.3 | Fully tested |
| 1.21.4 | Fully tested |
| 1.21.5+ | Warning logged; continues loading |

---

*Breeze X Enchants by Four -- built for SMP servers.*
