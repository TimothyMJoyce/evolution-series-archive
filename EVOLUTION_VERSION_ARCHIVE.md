# Evolution Series — Version & Archival Comparison

> **Scope:** Primary-source technical analysis of the three European disc images in `ISOs/`, combined with documented gameplay, localization, censorship, and regional release differences across Japan (NTSC-J), North America (NTSC-U), and Europe (PAL).

---

## 1. Inspected Media & Checksums

| Field | Evolution: The World of Sacred Device | Evolution 2: Far Off Promise | Evolution Worlds |
| :--- | :--- | :--- | :--- |
| **Platform / CPU** | Sega Dreamcast (Hitachi SH-4) | Sega Dreamcast (Hitachi SH-4) | Nintendo GameCube (IBM PowerPC Gekko) |
| **Region** | Europe (PAL) — Header area `J E` | Europe (PAL) — Header area `E` | Europe (PAL) |
| **Publisher (EU)** | Ubisoft | Swing! Entertainment | Ubisoft |
| **Developer** | Sting / ESP | Sting / ESP | Sting / ESP |
| **Japanese Title** | *Shinkisekai Evolution* | *Shinkisekai Evolution 2: Tooi Yakusoku* | *Shinkisekai Evolutia* |
| **Source Image** | Redump GD-ROM (`.cue` + 3 `.bin`) | Redump GD-ROM (`.cue` + 3 `.bin`) | NKit2 CISO (`.ciso`, from Redump ISO) |
| **Product / Game ID** | `T17705D 05` (`V1.308`) | `T45005D 50` (`V1.001`) | `GEWP41` (Maker `41` = Ubisoft, Rev `0`) |
| **Device / Disc Header** | `330B GD-ROM1/1` (`SEGA LC-T-177`) | `C3EF GD-ROM1/1` (`SEGA LC-T-450`) | Disc 1, Apploader `2001/12/17` |
| **Build / Header Date** | `2000-03-08` | `2001-05-07` | Apploader `2001/12/17`; CRI SDK `2002-03-01` |
| **Peripherals Flag** | `0799800` | `0799A10` (adds Jump Pack / vibration) | GameCube Controller + Memory Card |
| **Disc File Count** | 9 files | 647 files | 468 files |
| **Total File Data** | 490.68 MB | 587.43 MB | 1,307.97 MB (1.28 GB) |
| **Redump Track/ISO SHA-1** | Track 3: `f11df15f36df7aeb8a0a48028a6d02b6b6de8288` | Track 3: `c9800633b88edcaf8b92ec8dddc20343e513ba4c` | ISO: `601C01391EB41979167779DC05B28E096143044C` |

---

## 2. Executable, Code & SDK Differences

All three releases are **monolithic single-executable** builds: neither Dreamcast disc contains secondary SH-4 overlays, and the GameCube disc contains **0 REL modules** (everything is statically linked into `main.dol`).

### Executable Fingerprint

| Metric | Evolution 1 (DC) | Evolution 2 (DC) | Evolution Worlds (GC) |
| :--- | :--- | :--- | :--- |
| **Binary Name** | `1ST_READ.BIN` | `1ST_READ.BIN` | `main.dol` |
| **Size** | 2,143,780 bytes (2.04 MB) | 4,058,880 bytes (3.87 MB) | 3,318,848 bytes (3.17 MB) |
| **SHA-256** | `a5fde647051115d6892369a1903f979ba7da5df972f3a3f9ca6a02d298da4e77` | `7abdb2a9b3d6b2f0d806e808820db9557efdc58e25b0c80c5995cf69dd4ce725` | `9e4534222628d24d17bd0e6ed5c4af121e38f3610366f7055b6cfe615d8ddd58` |
| **Link / Memory Layout** | P1-linked (`0x8c...`), 31,692 P1 pointers | P1-linked (`0x8c...`), 46,919 P1 pointers | Entry `0x80003140`; `.init` 9 KB, `.text` 2.08 MB (`0x80005500..0x80218fa0`), `.data` 940 KB, `.bss` 2.89 MB (`0x80324980..0x806086ad`) |
| **Compiler / Runtime** | Hitachi SHC / Sega Katana | Hitachi SHC / Sega Katana | Metrowerks CodeWarrior for PowerPC (`Metrowerks Target Resident Kernel for PowerPC`) |

### Middleware & SDK Versions (Extracted from Binaries)

| Subsystem | Evolution 1 (DC) | Evolution 2 (DC) | Evolution Worlds (GC) |
| :--- | :--- | :--- | :--- |
| **Platform SDK** | Shinobi `1.61` (Jul 23 1999) | Shinobi `1.61` (Jul 23 1999) | Nintendo Dolphin SDK (`2001/12/17` apploader) |
| **3D / Graphics** | Kamui `1.09` (Jun 8 1999), Ninja `01100096` (Jun 22 1999) | Kamui `1.10.0.0` (Jul 22 1999), KMUTIL `1.0.0.0`, Ninja `01100100` (Jul 28 1999) | GameCube GX (custom port of Evo 2's Ninja-based engine) |
| **Sound / Vibration** | `sd 1.00.23` (Jun 8 1999), `pdLcd 1.04` (VMU) | `sd 2.00.03` (Jun 29 1999), `pdLcd 1.04`, **`pdVib 1.02`** (Jump Pack) | GameCube AX/DSP + CRI ADX/GC |
| **CRI ADX (Audio)** | `ADXF 5.53` (Jun 7 1999), `ADXT 5.58` (Jun 10 1999) | `ADXF 5.55` (Sep 8 1999), `ADXT 5.71` (Oct 12 1999) | `ADXF/GC 6.23` (Mar 1 2002), `ADXT/GC 7.80` (Mar 1 2002) |
| **CRI Sofdec (Video)** | `CRI SFD 1.14` (Jun 2 1999), `CRI DCT 1.17` | `CRI SFD 1.14` (Jun 2 1999), `CRI DCT 1.17` | `CRI SFD/GC 1.694` (Mar 1 2002), `CRI DCT/GC 1.669`, `CRI MPS/GC 1.669` |

### Notable Code-Level Observations
- **Evolution 2's codebase nearly doubled** compared to Evolution 1 (`2.04 MB` → `3.87 MB`), reflecting expanded event scripting, story dungeons, and UI/engine systems.
- **Evolution Worlds is a direct port of Evolution 2's codebase**, extended to incorporate condensed Evolution 1 story scenes and battles. Its `main.dol` still carries Dreamcast-era leftover strings—most notably the Dreamcast PAL 60Hz confirmation prompt (`This is 60Hz PAL mode. Was the message displayed correctly? A:button = YES / B:button = NO`) as well as a Dolphin SDK debug warning (`This TV format "DEBUG_PAL" is only for temporary solution until PAL DAC board is available.`).

---

## 3. Asset & File System Differences

### File Packaging Evolution

| Version | File Breakdown |
| :--- | :--- |
| **Evolution 1 (DC)** | **9 files total (490.68 MB):** Nearly all game assets are packed inside 2 CRI `.AFS` archives—`DATA/FID.AFS` (63.14 MB, **606 unnamed entries**) and `DATA/EVOADX.AFS` (144.42 MB)—plus 5 `.SFD` movies (280.91 MB), `1ST_READ.BIN`, and `0GDTEX.PVR`. |
| **Evolution 2 (DC)** | **647 files total (587.43 MB):** Unpacks models, textures, and animations into loose files on the ISO 9660 filesystem: **308 `.BTX`** textures (45.67 MB), **276 `.BIN`** models/data (26.95 MB), **29 `.BTS`** (2.83 MB), **18 `.BIS`** (3.68 MB), **12 `.SFD`** movies (312.64 MB), `EVOADX.AFS` (194.09 MB), 1 `.MLT` (1.36 MB), 1 `.DRV` (0.03 MB), `0GDTEX.PVR`. |
| **Evolution Worlds (GC)** | **468 files total (1,307.97 MB):** Repackages Evo 2's loose `.BIN`/`.BTX` pairs into **333 `.PAK`** bundles (116.82 MB) and **101 GameCube `.TPL`** textures (11.65 MB), plus **20 `.SFD`** movies (647.91 MB), `/evoadx.afs` (528.86 MB), `/oneshot.acx` (2.47 MB), 8 `.BIN` effect tables, 2 `.EXI` effect files, and 2 `.BNR` banners. |

### Asset Lineage (Evolution 2 → Evolution Worlds)
- **232 of 441 unique filename stems** on *Evolution Worlds* directly match *Evolution 2* (e.g., `amd1_1`–`amd6_1`, `amd_r1_1`–`amd_r4_1`, `btlmdl`, `cha*_def`, `ev*`, `m0*`).
- **209 Evolution Worlds-only stems** include:
  - Dedicated character battle bundles (`battle_mag.pak`, `battle_liner.pak`, `battle_chain.pak`, `battle_gure.pak`, `battle_pepper.pak`, `battle_eugen.pak`, `battle_carcano.pak`).
  - Condensed Evolution 1 story areas/bosses (`amd_p0`–`amd_p2`, `amd_heaven`, `amd_decent`, `blacklinia.pak`, `blackyuruka.pak`, `alticanon.tpl`).
  - PAL-specific GameCube rendering textures (`/adx_mpeg_pal.tpl`, `/rendertex_pal565.tpl`).
- **Character Models:** Because *Evolution Worlds* uses *Evolution 2*'s asset pipeline across both halves, *Evolution 1* characters use their *Evolution 2* designs throughout (for example, Mag wears his *Evolution 2* white jacket even during Part 1).

---

## 4. Audio & Soundtrack Comparison (Verified from `EVOADX.AFS`)

Direct inspection of the CRI ADX headers inside `EVOADX.AFS` across all three discs disproves the common assumption that *Evolution Worlds* downgraded BGM sample rates to fit on a single GameCube disc:

| Archive | Total Entries | ADX Tracks | Stereo BGM (Sample Rates) | Mono Voice / SFX (Sample Rates) | Total ADX Payload |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Evo 1 (DC)** `DATA/EVOADX.AFS` | 374 | 372 | **49** (all `44,100 Hz`) | **323** (`306` @ `22,050 Hz`, `17` @ `11,025 Hz`) | 141.7 MB |
| **Evo 2 (DC)** `EVOADX.AFS` | 1,166 | 1,166 | **52** (`51` @ `44,100 Hz`, `1` @ `22,050 Hz`) | **1,114** (`1,087` @ `22,050 Hz`, `17` @ `8,000 Hz`, `10` @ `44,100 Hz`) | 192.5 MB |
| **Evo Worlds (GC)** `/evoadx.afs` | 5,932 | 5,255 | **114** (`113` @ `44,100 Hz`, `1` @ `22,050 Hz`) | **5,141** (`5,130` @ `22,050 Hz`, `11` @ `44,100 Hz`) | 521.7 MB |

### Key Audio Findings
- **No BGM Sample-Rate Downgrade:** *Evolution Worlds* preserves **113 stereo BGM tracks at full 44.1 kHz ADX**—identical in format and sample rate to both Dreamcast games.
- **Massive Voice-Acting Expansion:** The `329 MB` size jump over *Evolution 2* comes from expanding mono `22.05 kHz` voice/SFX clips from `1,114` to **`5,141`** to support full English voice acting across both halves of the story.
- **Audio Language & Mixing:**
  - *Evolution 1 (DC):* Minimal Japanese voice clips (mostly battle/select lines); text-only cutscenes.
  - *Evolution 2 (DC):* Japanese voice track retained in Western releases.
  - *Evolution Worlds (GC):* Replaces all Japanese voices with a newly recorded **English-only dub** (no in-game Japanese audio toggle). Reviewers and players have noted that the re-mixed voice/SFX levels can occasionally overpower background music compared to the Dreamcast originals.

---

## 5. Video (`.SFD`) & Unused / Leftover Files on Disc

Cross-referencing filenames on disc against string tables in each executable reveals **substantial unreferenced regional and publisher leftovers** on both *Evolution 2 (EU)* and *Evolution Worlds (EU)*.

### Evolution 1 (EU Dreamcast) — 5 Movies (280.91 MB)
- `DATA/EVO_OP981116.SFD` (44.22 MB) — Original opening (absent from *Evolution Worlds*)
- `DATA/EVO_A981114.SFD` (47.64 MB) — Story cutscene A
- `DATA/EVO_B981114.SFD` (29.24 MB) — Story cutscene B
- `DATA/EVO_ED981114.SFD` (39.81 MB) — Ending cutscene
- `DATA/END981116B.SFD` (119.99 MB) — Extended ending/credits (absent from *Evolution Worlds*)

### Evolution 2 (EU Dreamcast) — ~120 MB of Unreferenced Leftovers
Because **Swing! Entertainment** published *Evolution 2* in Europe, `1ST_READ.BIN` references the UK/Swing assets while leaving the USA and Japanese variants unreferenced on the disc:

| Status in `1ST_READ.BIN` | Files | Size | Notes |
| :--- | :--- | :--- | :--- |
| **Referenced (Active)** | `M000.SFD`, `M010UK.SFD`, `M020.SFD`, `M020_A/B/C.SFD`, `M030.SFD`, `M040UK.SFD`, `SWING.SFD`, `SWING_LOGO.BTX`, `TITLE_UK.BTX`, `GAMEOVER_UK.BTX` | ~192 MB | Active European Swing! Entertainment build assets |
| **Unreferenced (Leftover)** | `M010USA.SFD` (45.83 MB), `M040USA.SFD` (66.47 MB), `ESP_LOGO.SFD` (6.36 MB), `TITLE.BTX` (1.04 MB, JP), `TITLE_US.BTX` (1.04 MB, US) | **~120.7 MB** | Unused US/JP movies, ESP logo, and title screens left on the EU disc |

### Evolution Worlds (EU GameCube) — ~312 MB of Unreferenced Leftovers
Ubisoft published *Evolution Worlds* in Europe. Notably, `main.dol` **reverted to referencing the USA movies and battle UI (`M010usa.sfd`, `M040usa.sfd`, `btlsystem_usa.tpl`)**, leaving behind huge unreferenced JP, UK-Swing, and duplicate files:

| Status in `main.dol` | Files | Size | Notes |
| :--- | :--- | :--- | :--- |
| **Referenced (Active)** | `/A981208.SFD`, `/B981208.SFD`, `/ED981208.SFD` (Evo 1); `/M000.SFD`, `/M010usa.sfd`, `/M020.SFD`, `/M020_A/B/C.SFD`, `/M030.SFD`, `/M040usa.sfd` (Evo 2); `/Esp_logo.sfd`, `/ubi_logo.sfd`; `/adx_mpeg_pal.tpl`, `/btlsystem_usa.tpl`, `/rendertex_pal565.tpl` | ~347 MB | Active EU GameCube movies & PAL/USA UI assets |
| **Unreferenced — JP Leftovers** | `/ED981208_jp.SFD` (48.85 MB), `/M000_jp.sfd` (14.91 MB), `/M020_jp.sfd` (33.02 MB) | **96.78 MB** | Unused Japanese-version cutscenes |
| **Unreferenced — UK/Swing Leftovers** | `/M010uk.sfd` (44.67 MB), `/M040uk.sfd` (74.54 MB), `/swing.sfd` (7.81 MB), `/swing_logo.tpl` (0.50 MB), `/title_uk.tpl` (0.26 MB) | **127.78 MB** | Carried over from EU Dreamcast *Evolution 2* (Swing! Entertainment) |
| **Unreferenced — Backup / Draft** | `/_M040usa.sfd` (87.21 MB) | **87.21 MB** | Duplicate/older version of `/M040usa.sfd` (85.88 MB) |
| **Unreferenced — Draft Banner** | `/_opening.bnr` (6,496 B, `BNR1`) | 6 KB | Pre-localization banner (`ESP/Sting All rights reserved`) alongside final `/opening.bnr` (`Translation (C) Ubi Soft Entertainment / All rights reserved`) |

---

## 6. Gameplay, Balance & Feature Differences

| Area | Dreamcast (*Evolution 1* & *Evolution 2*) | GameCube (*Evolution Worlds*) |
| :--- | :--- | :--- |
| **Story & Structure** | Two full, standalone RPGs with independent pacing and progression. | Single-disc compilation: *Evolution 1* is heavily abridged into a brief opening act; *Evolution 2* is largely intact as the second half. |
| **Cut Dungeons & Post-Game** | *Evolution 1* features multiple full randomized dungeons, side exploration, and an endless post-game dungeon. | Almost all *Evolution 1* dungeons and the endless post-game dungeon are cut, leaving only a few mandatory story encounters before Part 2. |
| **Pacing & Difficulty Curve** | Gradual dungeon-crawling grind for Gols, gear, and Cyframe upgrades in *Evo 1*. | Compressing Part 1 creates an abrupt difficulty/progression jump into Part 2's longer dungeons. |
| **Town Exploration** | Full access to Pannam Town interiors (Saloon, Chain Gun's motor home, etc.) and optional NPC dialogue. | Several Pannam Town locations are sealed off and background NPC dialogue trees are removed. |
| **VMU Support** | Uses Dreamcast VMU (including the *Linear Watch* feature). | Stripped out (no GameCube equivalent). |
| **Loading & Video** | Clean per-disc loading; supports 480p via Dreamcast VGA Box. | More frequent brief loading pauses between screens/battles due to compressed `.PAK` asset streaming. |

---

## 7. Regional Differences & Censorship

### Censorship & Localization
- **No Major Moral/Visual Censorship:** There are no documented outfit edits, removed story themes, or heavy content censorship between the Japanese, US, and European versions or between Dreamcast and GameCube.
- **Alcohol Reference Sanitization:** In *Evolution Worlds*, the Pannam Town bar/saloon sign was changed to **"Milk Bar"**.
- **Script & Dialogue:** Ubisoft's GameCube localization streamlined dialogue boxes and adjusted phrasing compared to the Dreamcast English scripts.
- **Japanese Online Features (Evo 1):** The original Japanese Dreamcast release of *Evolution 1* included minor network/online features that were removed in Western releases.

### Regional Display & Language Differences (JP / US / EU)
- **Dreamcast PAL Releases (*Evolution 1* & *Evolution 2*):**
  - Both European Dreamcast discs include a **PAL 60Hz selector** (confirmed by `60Hz PAL mode.` strings in both `1ST_READ.BIN` binaries) as well as **VGA Box (480p / 60Hz)** support, avoiding the ~16.7% 50Hz PAL slowdown.
- **GameCube PAL Release (*Evolution Worlds*):**
  - **50Hz-Locked on PAL Hardware:** Despite still containing the Dreamcast-era `60Hz PAL mode.` text string in `main.dol`, the retail European GameCube release **does not offer a PAL 60Hz boot prompt** and runs in **50Hz** on PAL hardware (using PAL-specific textures `/adx_mpeg_pal.tpl` and `/rendertex_pal565.tpl`), resulting in ~16.7% slower timing compared to the Japanese (*Shinkisekai Evolutia*) and North American NTSC releases.
  - **In-Game Language:** English-only software (confirmed by `BNR1` single-language banner format rather than multi-language `BNR2`). European retail variants differed only in printed box art and manuals (French, German, Spanish, Italian, Dutch).
