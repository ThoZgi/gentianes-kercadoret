# Comptage gentianes × azuré des mouillères — Kercadoret

PWA hors-ligne pour saisir, en marge d'un relevé RTK, le comptage de *Gentiana
pneumonanthe* et de la ponte de l'azuré des mouillères (*Phengaris alcon*).

**👉 App : https://thozgi.github.io/gentianes-kercadoret/app/**
Dépôt : https://github.com/ThoZgi/gentianes-kercadoret

Aucune donnée ne quitte le téléphone tant que vous n'exportez pas.

---

## Protocole

Deux opérateurs, un point par pied :

- **Opérateur GPS** : pose la canne à côté du pied, prend le point dans SW Maps,
  **annonce le numéro à voix haute**.
- **Opérateur saisie** : vérifie que le numéro affiché correspond, compte, saisit,
  enregistre.

La jointure se fait ensuite dans QGIS sur le numéro de point. L'appli n'utilise **pas** la
géolocalisation dans ce mode — aucune permission requise.

Le numéro est la clé de tout : l'appli alerte sur un numéro déjà saisi ou sur un trou dans
la série. Ne pas ignorer ces alertes.

*(Variante « une seule personne fait tout », via position fictive Android : voir
Réglages → Mode de travail dans l'appli. Plus rapide mais demande un réglage système en
plus ; pas le protocole utilisé.)*

## Corrections RTK — Centipede

`caster.centipede.fr:2101`, identifiants `centipede` / `centipede`, RTCM 3, point de
montage = base la plus proche (liste sur https://centipede.fr, à vérifier avant sortie).
Testez la couverture 4G sur site : sans corrections, pas de FIX, pas de comptage fiable.

## Installer

1. Ouvrir l'adresse ci-dessus sur le téléphone.
2. Menu → **Ajouter à l'écran d'accueil**, une fois avec du réseau (pour la mise en cache).

Ensuite, fonctionne en mode avion.

**Mettre à jour** : modifier `app/`, puis `git add -A && git commit -m "..." && git push`.
Reconstruction ~1 min ; le téléphone récupère au prochain lancement en ligne.

## Réglages avant la première sortie

- Mode de travail : **Waypoint SW Maps** (par défaut)
- Préfixe / nombre de chiffres : **identiques** au libellé SW Maps (créer un point test
  dans SW Maps, régler l'appli dessus)
- Décocher les champs non relevés

## Sur le terrain

1. Le numéro affiché correspond à celui annoncé → sinon l'ajuster (`+`/`−` ou appui direct).
2. Compter, saisir (appui long = défilement rapide), choisir l'état des inflorescences.
3. **ENREGISTRER**.

- **Répéter dernier** recopie le point précédent.
- Onglet **Points** : appui = modifier, croix = supprimer.
- **Exporter en CSV à chaque fin de demi-journée** (partage Android). Un téléphone se
  perd, se casse, tombe dans la mare.

## Dépouillement (QGIS)

1. Exporter les points SW Maps (GeoPackage/SHP) + le CSV de l'appli.
2. `Traitement → Joindre les attributs par valeur de champ` : nom du point ↔ `id_point`.
3. Vérifier le nombre de correspondances ; en cas de trou, recaler avec `horodatage_iso`.
4. Reprojeter en **EPSG:2154**.

Colonnes utiles : `nb_fleurs`, `etat_dessechement` (Intact / Partiellement desséché / Sec),
`nb_oeufs_azure`. Un point = un pied, donc une ligne = un pied ; le ratio œufs par pied se
lit directement dans le bilan de l'appli (moyenne sur la session), pas dans le CSV. Le
champ état sert à distinguer un échec de floraison lié à la canicule d'un vrai déclin de
ponte.

## Dépannage

| Symptôme | Cause |
|---|---|
| Numéros décalés | point pris sans saisie ou l'inverse — recaler par `horodatage_iso` |
| App hors-ligne ne s'ouvre pas | pas encore lancée une fois en ligne |
| Points disparus | export non fait + cache navigateur vidé → exporter plus souvent |
| FLOAT au lieu de FIX | pas de corrections NTRIP ou base trop loin |

---

`app/` = l'appli (index.html, sw.js, manifest, icône). `.gitignore` exclut les exports
(`*.csv`, `*.geojson`, `*.gpx`) : le dépôt est public, ces fichiers portent la localisation
de l'espèce protégée.
