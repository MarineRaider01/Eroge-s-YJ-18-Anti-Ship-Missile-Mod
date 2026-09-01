# ErogeWeaponPack — Nuclear Option Six-in-One Missile Weapon Pack

**3A Production: AI Code, AI Art, AI Text**  
**Version 0.1.3**

---

> **Multiplayer:** Multiplayer compatibility of this pack requires self-testing; full synchronization is not guaranteed.  
> If you encounter issues (missile desync, explosion not showing, etc.), please report to the author for fixes in future updates.

---

## Installation

1. **Dependencies:** BepInEx 5 + Blueprinter 2.0.0 (usually already present if you have other Blueprinter mods installed).  
   - BepInEx 5: [https://docs.google.com/document/d/16aRWcrkt89YEn9_THwe9Fxo7AYPLE9SYSab_Y929dvE](https://docs.google.com/document/d/16aRWcrkt89YEn9_THwe9Fxo7AYPLE9SYSab_Y929dvE)  
   - Blueprinter: [https://github.com/nikkorap/NOBlueprinter-Releases/releases/latest](https://github.com/nikkorap/NOBlueprinter-Releases/releases/latest)

2. Place `ErogeWeaponPack.dll` into:  
   `<GameDirectory>\BepInEx\plugins\`

3. If you have previously downloaded my standalone missile mods, please delete all old missile mod files first (old versions of `agm84h.dll` / `yj18.dll` / `yj20.dll` / `PL15MissileMod.dll` / `PL17MissileMod.dll` / `shahed136.dll` and their corresponding `.nobp` files).  
   This pack is a single file; leftover old files may cause conflicts.

4. Launch the game and check the hangar.

---

## Uninstallation

Delete `ErogeWeaponPack.dll` only; save files are unaffected.

---

## Overview

This pack contains 6 missiles:  
- AGM-84H SLAM-ER  
- YJ-18E  
- YJ-20 ASBM  
- PL-15E  
- PL-17  
- Shahed-136  

All assets are built into a single DLL file; no additional files required.

---

## Weapon Summary

| Weapon              | Type                           | Range   | Speed                       | Mounting Position                           |
|---------------------|--------------------------------|---------|-----------------------------|---------------------------------------------|
| AGM-84H SLAM-ER     | Land-attack / Anti-ship cruise | 270 km  | Subsonic                    | GPO‑500 slot / Heavy hardpoint              |
| YJ-18E              | Anti-ship cruise               | 350 km  | Subsonic → Supersonic       | Heavy hardpoint / Destroyer                 |
| YJ-20 ASBM          | Air-launched ballistic         | 500 km  | Hypersonic                  | Shipboard / designated carriers             |
| PL-15E              | Long-range AAM                 | 150 km  | Lofted trajectory           | AAM‑36 single/twin rack                     |
| PL-17               | Very-long-range AAM            | 225 km  | Lofted trajectory           | AAM‑36 slot                                 |
| Shahed-136          | Suicide drone                  | 1000 km | Low speed                   | GPO‑500 slot                                |

> **Mounting:** Any hardpoint that can carry the corresponding vanilla weapon can mount these weapons, including mod aircraft like Aryx series, etc.

---

## Weapon Details

### AGM-84H SLAM-ER
Long-range land-attack/anti-ship cruise missile, turbojet‑powered, GPS/INS mid‑course + optical terminal guidance.  
Lock on target and launch; subsonic low‑altitude cruise, terminal dive for precision strike.

### YJ-18E
Heavy anti‑ship cruise missile, three‑stage power: booster + turbojet cruise + terminal rocket.  
Low‑altitude sea‑skimming penetration, terminal acceleration to supersonic dash; can be ship‑launched (requires add‑on mod: **YJ18DynamoSwap**).

### YJ-20 ASBM
Air‑launched ballistic missile, hypersonic glide penetration, suitable for high‑value fixed targets.  
Shipboard launch requires add‑on mod (**YJ20DynamoSwap**).

### PL-15E
Medium‑to‑long‑range air‑to‑air missile, lofted trajectory for long‑range engagement, terminal active radar lock.  
For high‑maneuverability targets, recommend launching at medium‑to‑close range.

### PL-17
Very‑long‑range air‑to‑air missile, the longest‑range air combat weapon, lofted‑glide trajectory.  
Used for long‑range interdiction/surprise attacks; works best with datalink support.

### Shahed-136
Low‑cost suicide drone, piston‑propeller powered, can be carried in large numbers for swarm attacks.  
Cheap expendable, suitable for saturation attacks and harassment.

---

## Compatibility

- Coexists normally with Aryx series (F16M/F99/FS‑41/FS‑3, etc.) and other mods.
- Add‑on mods (`YJ18DynamoSwap` / `YJ20DynamoSwap`): Players requiring shipboard launch should install them separately.

---

## Known Limitations

- Other known issues are subject to actual in‑game experience; feedback is welcome.

---

## FAQ

**Q: I can't find a certain weapon in the hangar.**  
A: That hardpoint does not support the corresponding vanilla weapon slot (see Mounting Position table above).

**Q: Will uninstalling corrupt my saves?**  
A: No, this pack does not modify save files.

**Q: Does it conflict with other missile mods?**  
A: Each weapon has an independent GUID; they generally coexist normally. If you encounter anomalies, please report to the author.
