# Cœur humain anatomique — Three.js

Reproduction 3D temps réel d'un cœur humain anatomique, construite **entièrement en procédural** avec [Three.js](https://threejs.org/) — aucun modèle 3D externe, aucune texture téléchargée.

![Rendu final](preview/render-final.png)

## Aperçu

| Référence | Rendu Three.js |
|---|---|
| ![Comparaison](preview/comparaison-reference-rendu.png) | |

## Lancer

Ouvrez simplement `index.html` dans un navigateur (connexion Internet requise pour charger Three.js depuis le CDN), ou servez le dossier :

```bash
python3 -m http.server 8000
# puis http://localhost:8000
```

## Anatomie reconstruite

- **Myocarde** : sphère 220×160 déformée par un champ de lobes (oreillettes, ventricules, sillon interventriculaire, apex), texture procédale 1024² avec marbrures et fibres musculaires en bump map.
- **Artères** : aorte avec crosse et troncs supra-aortiques, tronc pulmonaire et branches, artères coronaires (IVA, diagonales, circonflexe, coronaire droite) épousant la surface déformée.
- **Veines** : veines caves supérieure et inférieure, veine cardiaque grande, veines pulmonaires.
- **Tissus** : masses adipeuses beiges le long des sillons.

## Interactions

| Action | Effet |
|---|---|
| Glisser | Orbiter autour du cœur |
| Molette | Zoomer |
| Espace | Figer le mouvement (battement + rotation) |

## Vie

- Battement cardiaque **« lub-dub » à 52 BPM**, pivot placé aux racines vasculaires.
- **Flux sanguin en particules** circulant dans 9 vaisseaux, accéléré à la systole.
- **ECG dérivation II** tracé en temps réel, synchronisé au battement.
- Auto-rotation lente, éclairage studio sur fond `#F6F6F6`, tone mapping ACES, bloom discret.
