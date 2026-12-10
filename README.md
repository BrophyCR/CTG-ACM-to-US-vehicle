# CTG - ACM Vehicles to US (v1.1)

Canuck Tactical Group. Addon ID `CTG_ACM_Vehicles_US`, addon GUID `6AF881865D165562`.

This is a config-only Arma Reforger mod. It overrides one vanilla file, `Configs/EntityCatalog/US/Vehicles_EntityCatalog_US.conf` (same path and resource GUID `{D83A5EFEEF6CBF61}` as vanilla), and has no scripts or prefabs.

## What it does
It registers ACM vehicles in the US vehicle catalog. The US faction, CTG Factions and CTG Factions Arid all inherit `Configs/Factions/US.conf` and so use this catalog, which means these vehicles show up for them in Vehicle Depots and in Game Master.

It patches existing ACM catalog entries by their exact entry GUIDs. It doesn't redefine any prefabs.

v1.1 patches **30 entries across 5 ACM mods**:

| ACM mod | Workshop ID | Entries | Change |
|---|---|---|---|
| ACM M-ATV | `6A511B90AD091739` | 2 | GM editor mode 33 |
| FMTV A2 | `6A164216308C7B56` | 12 | GM editor mode 33 |
| Sand Cruiser | `69880EA63E93488C` | 4 | Depot SpawnerData added (GM 33 already set) |
| A78 Guardian | `696A24547097117C` | 3 | GM editor mode 33 + depot SpawnerData added |
| ACM MRZR | `6ABA1499A06A4917` | 9 | GM editor mode 33 + depot SpawnerData added |

ACM MH-6J (`6A621C15B198C1BA`) and ACM MH-47G (`6AB36D3A8965C7DC`) are already correct in their own mods and aren't touched. USSR-side catalogs aren't touched either. v1.1 differs from v1.0 only by adding the 9 ACM MRZR entries (v1.0 patched 21).

## Dependencies (from addon.gproj)
| Workshop ID | Mod |
|---|---|
| `58D0FB3206B6F859` | Arma Reforger (vanilla) |
| `6A511B90AD091739` | ACM M-ATV |
| `6A164216308C7B56` | FMTV A2 |
| `69880EA63E93488C` | Sand Cruiser |
| `696A24547097117C` | A78 Guardian |
| `6ABA1499A06A4917` | ACM MRZR |

ACM CORE and the rest come in through those mods. On the server, list this mod in `serverconfig.json` "mods" and make sure it loads **after** the five ACM mods above.

## Warning
**Do not load alongside Pirate01's ACM Ground Vic to US (6A78F1A5C57D13FD).** Both mods override the same file.

## Credit
This mod is a clean-room rebuild by Canuck Tactical Group. It was inspired by Pirate01's "ACM Ground Vic to US" (`6A78F1A5C57D13FD`, Arma Public License No Derivatives). No files from Pirate01's mod are included here.

## Repository layout
```
README.md
CTG_ACM_Vehicles_US/
  addon.gproj
  README.txt
  Configs/EntityCatalog/US/Vehicles_EntityCatalog_US.conf
  Configs/EntityCatalog/US/Vehicles_EntityCatalog_US.conf.meta
```
To build, open `CTG_ACM_Vehicles_US/addon.gproj` in Enfusion Workbench (Add Existing Project), let it generate the resource database, then Publish.
