# Journal technique — Drone S500

Format : date · problème / constat · solution · décision.

## 2026-12-19

- **Décision** : pas de simulation pour le Jalon 3 ; le prototype matériel (drone monté) est la réalisation présentée.
- **Configuration confirmée** : ArduPilot (ArduCopter), ESC 30 A, batterie LiPo 3S 2500 mAh, radio FlySky FS-i6X + FS-iA6B.
- **Constat** : pas de radio de télémétrie ; la liaison avec Mission Planner se fait par câble USB, au sol.
- **Constat** : la power board PM07 (vendue pour Pixhawk 4 / 5X / 6X) est reliée directement au port POWER du Pixhawk 2.4.8 et le système démarre correctement.
  - À faire : comparer la tension affichée par Mission Planner avec un multimètre ; ajuster `BATT_VOLT_MULT` (et `BATT_AMP_PERVLT`) si l'écart est notable.

<!-- Copier le modèle ci-dessous pour chaque nouvelle entrée -->

## AAAA-MM-JJ

- **Constat / problème** :
- **Solution** :
- **Décision** :
- **Preuve** (photo, log, fichier .param) :
