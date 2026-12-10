CTG - ACM Vehicles to US   (ID: CTG_ACM_Vehicles_US)
====================================================

WHAT IT DOES
Enables ACM vehicles for the US faction catalog so that US, CTG Factions and
CTG Factions Arid (both inherit Configs/Factions/US.conf and therefore
Configs/EntityCatalog/US/Vehicles_EntityCatalog_US.conf) can spawn them in
Vehicle Depots and in Game Master.

It overrides ONE file (same path/GUID as vanilla):
  Configs/EntityCatalog/US/Vehicles_EntityCatalog_US.conf
  (resource GUID {D83A5EFEEF6CBF61} - exact vanilla GUID, see the .meta)
and patches existing ACM catalog entries by their exact entry GUIDs
(no prefabs are redefined, nothing is invented).

WHAT IS PATCHED (30 entries across 5 mods)
  ACM M-ATV        (6A511B90AD091739)  2 entries  -> GM editor mode 33
                   (M_ATV_Base: EditorData added; M_ATV_Crows_NATO3Color: 33 set)
  FMTV A2          (6A164216308C7B56) 12 entries  -> GM editor mode 33
                   (Transport / Cargo Covered / Turret_01 / MLRS, all camos)
  Sand Cruiser     (69880EA63E93488C)  4 entries  -> depot SpawnerData added
                   (m_eSlotTypes 56 = VEHICLE_SMALL|MEDIUM|LARGE); GM 33 already set
  A78 Guardian     (696A24547097117C)  3 entries  -> GM editor mode 33 +
                   depot SpawnerData added (m_eSlotTypes 56)
  ACM MRZR         (6ABA1499A06A4917)  9 entries  -> GM editor mode 33 +
                   depot SpawnerData added (m_eSlotTypes 56)
                   (Polairs, Polairs_Black, Polairs_OD, MRZR_M249, MRZR_M2HB,
                    Polairs_Black_249, Polairs_Black_50, Polairs_OD_249,
                    Polairs_OD_50)

ALREADY CORRECT, NOT TOUCHED (already GM 33 + SpawnerData in their own mod)
  ACM MH-6J        (6A621C15B198C1BA) 12 US entries (VEHICLE_LARGE)
  ACM MH-47G       (6AB36D3A8965C7DC)  7 US entries (VEHICLE_LARGE) + CRRC (VEHICLE_SMALL)
  USSR-side catalogs (e.g. MH-6J OD_USSR / Strizh) are deliberately NOT touched.
  ACM CORE / Flight CORE / Strike Package have no vehicle entries in the US catalog.

NOT INCLUDED
  WCS_MRZR (64900A5A31F5DCB5) is a different, non-ACM mod and is not patched.

DEPENDENCIES (addon.gproj)
  58D0FB3206B6F859  Arma Reforger (vanilla)
  6A511B90AD091739  ACM M-ATV
  6A164216308C7B56  FMTV A2
  69880EA63E93488C  Sand Cruiser
  696A24547097117C  A78 Guardian
  6ABA1499A06A4917  ACM MRZR
(ACM CORE and the rest come in transitively through those mods.)

LOAD ORDER / SERVER
Add this mod to serverconfig.json "mods" - it must load AFTER the five mods above
(dependencies handle this when the server resolves the list; keep them all listed).

REPLACES "ACM Ground Vic to US" (6A78F1A5C57D13FD)
This mod does everything that mod did (and more). DO NOT load both: they override
the same file.

BUILD / PUBLISH
Open addon.gproj in Enfusion Workbench (Add Existing Project), let it generate the
resource database, then Publish (or copy the folder into your addons directory for
local testing).
