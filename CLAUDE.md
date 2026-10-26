---
title: Instructions Claude — panneau_led_plante
author: Robin Marques
date: 2026-09-13
updated: 2026-09-13
type: instructions
status: active
tags:
  - claude
  - instructions
  - panneau_led_plante
---

# CLAUDE.md

Workflow de session et conventions générales : voir `~/documents/CLAUDE.md`. Préfixe todo : `[PROJETS]`.

## Description du projet

**Panneau LED Horticole** — système de contrôle d'un panneau LED horticole (Black Dog PhytoMAX 4) par mesure en temps réel du rendement quantique effectif du photosystème II (ΔF/Fm') via fluorescence chlorophyllienne. Projet de fin d'études GEI1052, UQTR, en collaboration avec le laboratoire du Pr Guy Samson.

Firmware embarqué sur ESP32-WROOM-32E, écrit en C++ avec PlatformIO (framework Arduino). Boucle principale entièrement non-bloquante.

## Lancer le projet

```bash
# Compiler
pio run

# Compiler et flasher l'ESP32
pio run --target upload

# Moniteur série
pio device monitor
```

## Architecture

```
ADS1115 (fluorimètre V0, photomètre V1)
    → ESP32 (calcul ΔF/Fm', machine à états, menu OLED)
        → DAC GPIO25 (0–3,3V) → TL082CP + NJU7662 (0–10V) → Black Dog PhytoMAX 4
        → Carte SD (CSV : Temps_ms, V0, V1, Valeur_Calculee)
        → SSD1306 OLED (affichage temps réel)
```

### Machine à états (mode Acquisition)

```
VEILLE ──(V0 ≥ seuil)──► CAPTURE_POST ──(60 échantillons)──► TRAITEMENT_SD ──► VEILLE
```

Tampon circulaire de 80 échantillons (1 s pré-flash + 3 s post-flash).

## Structure

```
panneau_led_plante/
├── src/
│   ├── main.cpp        # Boucle principale, menu, machine à états
│   ├── display.cpp     # Écran OLED SSD1306
│   ├── storage.cpp     # Carte SD + calcul ΔF/Fm'
│   └── encoder.cpp     # Encodeur rotatif KY-040 (ISR + bouton)
├── include/
│   ├── config.h        # Paramètres configurables (seuil, fréquence, durées...)
│   ├── display.h
│   ├── storage.h
│   └── encoder.h
├── documentation/
│   └── datasheets/sources.md
├── circuit/
├── lib/
├── test/
├── platformio.ini
└── README.md
```

## Paramètres clés (`include/config.h`)

| Paramètre | Valeur par défaut | Rôle |
|---|---|---|
| `SEUIL_TENSION` | 0.6 V | Déclenchement acquisition |
| `FREQUENCE_HZ` | 20 Hz | Fréquence d'acquisition |
| `SECONDES_PRE_TRIGGER` | 1 s | Tampon pré-flash |
| `SECONDES_POST_TRIGGER` | 3 s | Enregistrement post-flash |
| `INTERVALLE_VEILLE_SD` | 5000 ms | Enregistrement de fond |

## État du projet

**Fonctionnel** : acquisition ADS1115, calcul ΔF/Fm', sauvegarde CSV, circuit 0–10V (breadboard), affichage OLED, menu 3 modes, encodeur rotatif, contrôle DAC manuel.

**À implémenter** : boucle de rétroaction automatique (DAC ← ΔF/Fm'), module RTC, caractérisation panneau, câblage Black Dog, transfert PCB.

## Conventions

- **Langue** : français pour toute la documentation et les commentaires
- **Nommage** : minuscules, underscores, pas d'accents
- **Format** : Markdown avec frontmatter YAML pour la documentation

## Documents de référence

- `README.md` — description complète du projet, brochage, format CSV
- `include/config.h` — tous les paramètres ajustables
- `documentation/datasheets/sources.md` — fiches techniques des composants
