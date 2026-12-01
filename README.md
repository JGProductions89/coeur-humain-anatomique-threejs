# Cœur humain anatomique — Three.js

Reproduction 3D temps réel d'un cœur humain anatomique, construite **entièrement en procédural** avec Three.js — aucun modèle 3D externe, aucune texture téléchargée. La page est **totalement autonome** : Three.js r147 et OrbitControls sont embarqués, elle fonctionne même hors ligne.

![Rendu final](preview/render-final.png)

## Aperçu

| Référence | Rendu Three.js |
|---|---|
| ![Comparaison](preview/comparaison-reference-rendu.png) | |

## Lancer

Ouvrez simplement `index.html` dans un navigateur — aucun serveur ni connexion requis — ou servez le dossier :

```bash
python3 -m http.server 8000
# puis http://localhost:8000
```

## Architecture

- `three.min.js r147` (embarqué) — moteur de rendu
- `OrbitControls` (embarqué) — navigation
- `MarchingCubes` — champ de métaballs pour la forme organique du myocarde
- `sculpt.js` — sculpture procédurale : sillons, graisse péricardique, fibres musculaires, couleurs par sommet (marbrures profondes/medium, FBM 3D)
- `app.js` — scène, éclairage studio, battement, ECG, interactions

## Anatomie reconstruite

- **Myocarde** marbré (muscle profond/medium + fibres), graisse le long des sillons, oreillettes et ventricules distincts.
- **Artères** : aorte, tronc pulmonaire, réseau coronaire.
- **Veines** : veines caves, réseau veineux bleuté.

## Interactions

| Action | Effet |
|---|---|
| Glisser | Orbiter autour du cœur |
| Molette | Zoomer |
| Barre de contrôles | Options d'affichage et réglages |
| Moniteur ECG (haut droite) | Rythme cardiaque en temps réel |
