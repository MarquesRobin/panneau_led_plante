---
title: Instructions Claude — panneau_led_plante
author: Robin Marques
date: 2026-09-13
updated: 2026-12-23
type: instructions
status: archive
tags:
  - claude
  - instructions
  - panneau_led_plante
---

# CLAUDE.md

**Dépôt archivé : aucune mise à jour prévue (dernier commit le 2026-12-23).** Ne pas modifier ce dépôt sauf demande explicite de Robin.

Workflow de session et conventions générales : voir `~/documents/CLAUDE.md`. Préfixe todo : `[PROJETS]`.

## Description du projet

**Panneau LED Horticole** — système de contrôle d'un panneau LED horticole (Black Dog PhytoMAX 4) par mesure en temps réel du rendement quantique effectif du photosystème II (ΔF/Fm') via fluorescence chlorophyllienne. Projet de fin d'études GEI1052, UQTR, en collaboration avec le laboratoire du Pr Guy Samson.

Boucle principale du firmware entièrement non-bloquante.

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

## État du projet

**Fonctionnel** : acquisition ADS1115, calcul ΔF/Fm', sauvegarde CSV, circuit 0–10V (breadboard), affichage OLED, menu 3 modes, encodeur rotatif, contrôle DAC manuel.

**À implémenter** : boucle de rétroaction automatique (DAC ← ΔF/Fm'), module RTC, caractérisation panneau, câblage Black Dog, transfert PCB.

## Documents de référence

- `README.md` — description complète du projet, brochage, format CSV
- `include/config.h` — tous les paramètres ajustables
- `documentation/datasheets/sources.md` — fiches techniques des composants
