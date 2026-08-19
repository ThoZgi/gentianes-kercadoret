# Comptage gentianes × azuré des mouillères — Réserve de Kercadoret

Application de terrain pour le comptage de **Gentiana pneumonanthe** et de la ponte de
l'**azuré des mouillères** (*Phengaris alcon*), en complément d'un **SparkFun RTK Express**
corrigé par le réseau **Centipede**.

L'appli est une page web installable (PWA) : elle fonctionne **entièrement hors réseau** une
fois installée, et **aucune donnée ne quitte le téléphone** tant que vous n'exportez pas.

---

## 1. Le protocole

Deux opérateurs, un point par pied de gentiane.

| | Opérateur **GPS** | Opérateur **saisie** |
|---|---|---|
| Matériel | canne RTK + SW Maps | téléphone + cette appli |
| Geste | pose la canne à proximité immédiate d'un pied, prend le point, **annonce le numéro à voix haute** | vérifie que le numéro affiché correspond, compte, saisit, enregistre |

Les deux jeux de données sont réunis ensuite dans QGIS, par une jointure sur le numéro de
point (§6). L'appli n'utilise **jamais la géolocalisation** dans ce mode : elle n'a besoin
d'aucune permission de localisation, ni sur le navigateur ni sur le système.

> **Le numéro est la clé de tout.** S'il dérive, la jointure casse. L'appli surveille les
> deux dérives possibles : elle signale un numéro déjà saisi, et un trou dans la
> numérotation. L'horodatage sert de clé de secours si malgré tout ça part de travers.

Une variante existe, où une seule personne fait tout — voir l'**annexe A**. Elle est plus
rapide mais suppose un réglage système supplémentaire ; ce n'est pas le protocole retenu.

---

## 2. Corrections RTK — réseau Centipede

*Concerne l'opérateur GPS uniquement.*

Le réseau Centipede est un caster NTRIP libre et gratuit.

| Paramètre | Valeur |
|---|---|
| Hôte | `caster.centipede.fr` |
| Port | `2101` |
| Identifiant / mot de passe | `centipede` / `centipede` |
| Format | RTCM 3 |
| Point de montage | la base la plus proche dans la liste (source table) |

> Vérifiez ces paramètres et repérez la base la plus proche de Locmariaquer sur
> <https://centipede.fr> avant la sortie — la liste des bases évolue. Sur le Golfe, viser
> une base à moins de ~20 km pour rester en solution fixe.

Deux façons d'amener les corrections au récepteur :

- **Par SW Maps**, dont le client NTRIP intégré les renvoie au récepteur via le Bluetooth
  déjà établi. Une seule connexion data à gérer.
- **Par le récepteur lui-même** : le RTK Express a un client NTRIP en Wi-Fi. On active le
  partage de connexion du téléphone, le récepteur va chercher ses corrections tout seul.
  Plus robuste si SW Maps est mis en veille par Android.

Dans les deux cas il faut du réseau mobile sur site. **Testez la couverture à Kercadoret
avant le jour J** : sans corrections, on retombe en solution autonome (2–5 m), inutilisable
pour du pointage pied par pied.

---

## 3. Installer l'appli

### Adresse

> ### 👉 https://thozgi.github.io/gentianes-kercadoret/app/

Servie par GitHub Pages depuis ce dépôt, en HTTPS, gratuitement et sans date d'expiration.

L'HTTPS n'est pas requis pour la position — l'appli ne s'en sert pas dans le protocole du
§1 — mais pour que le navigateur accepte de l'installer, de la garder hors ligne et de
conserver les données de façon fiable. Ouvrir le fichier depuis le stockage du téléphone ne
suffirait pas.

> La page publiée ne contient **aucune donnée** : ce n'est que le formulaire vide. Les
> relevés restent dans le stockage local du téléphone. Le `.gitignore` du dépôt exclut
> explicitement les exports (`*.csv`, `*.geojson`, `*.gpx`) pour qu'une localisation de
> pied ne parte jamais sur GitHub par inadvertance.

### Sur le téléphone

1. Ouvrir l'adresse dans le navigateur.
2. Menu → **Installer l'application** / *Ajouter à l'écran d'accueil*.
3. La lancer une fois **avec du réseau** : elle met en cache tout ce dont elle a besoin.

Ensuite elle démarre et fonctionne en mode avion. Aucune permission à accorder.

### Mettre l'appli à jour

Modifier les fichiers de `app/`, puis :

```bash
git add -A && git commit -m "description de la modification" && git push
```

GitHub Pages reconstruit en une minute environ. Le téléphone récupère la nouvelle version au
prochain lancement **avec du réseau** : le service worker interroge le réseau en premier pour
la page, et ne se rabat sur le cache que hors couverture. Les relevés déjà saisis ne sont pas
touchés par une mise à jour.

**Vérifier le stockage.** Onglet **Réglages → Diagnostic → « Stockage persistant »**. Si
c'est *accordé*, les relevés sont à l'abri d'un nettoyage automatique. Si c'est *refusé*
— cas possible sur GrapheneOS, où l'absence de services Google empêche la création d'une
vraie WebAPK — rien n'est bloqué, mais exportez à chaque pause plutôt qu'à chaque
demi-journée.

---

## 4. Réglages avant la première sortie

| Réglage | Recommandation |
|---|---|
| Mode de travail | **Waypoint SW Maps** (valeur par défaut) |
| Opérateurs, site, secteur | à renseigner ; le secteur suit tous les points |
| Préfixe / chiffres / prochain n° | doivent **reproduire exactement** le libellé de SW Maps |
| Champs affichés | décocher ce que vous ne relevez pas : moins de lignes, saisie plus rapide |

Pour la numérotation : faites créer un premier point dans SW Maps, lisez son nom, puis
réglez préfixe et nombre de chiffres pour que l'aperçu affiché sous les réglages soit
identique. Cinq minutes ici épargnent une heure de rattrapage au bureau.

---

## 5. Sur le terrain

### 5.1 Côté opérateur GPS

Allumer le récepteur, connecter SW Maps en Bluetooth, renseigner la hauteur de canne,
lancer le client NTRIP (§2), **attendre le FIX**. Puis, pour chaque pied : poser la canne à
proximité immédiate, prendre le point, **annoncer le numéro à voix haute**.

### 5.2 Côté opérateur saisie

1. Vérifier que le bandeau bleu affiche bien le numéro annoncé. `+` / `−` pour ajuster,
   appui sur le numéro pour le saisir directement.
2. Compter et saisir. Appui long sur `+` / `−` = défilement rapide ; appui sur le nombre =
   saisie au clavier.
3. Choisir l'**état des inflorescences**.
4. **ENREGISTRER**. Le numéro s'incrémente tout seul pour le point suivant.

À connaître :

- **Répéter dernier** recopie les valeurs du point précédent — utile sur une série de pieds
  semblables, il ne reste qu'à corriger ce qui diffère.
- L'onglet **Points** liste tout ; appuyer sur une ligne la rouvre en modification
  (l'en-tête passe à l'orange), la croix la supprime.
- Un bandeau d'alerte apparaît si le numéro affiché **existe déjà**, ou s'il **saute** des
  numéros. Ne l'ignorez pas : c'est la jointure qui se joue là.

**Exportez à chaque fin de demi-journée.** Le bouton d'export ouvre le partage Android :
envoyez le fichier vers un cloud, un mail ou une clé. Les données restent dans le téléphone,
mais un téléphone se casse, se perd et tombe dans la mare.

Emportez une batterie externe. Récepteur, corrections NTRIP en 4G et écran allumé, ça tire.

---

## 6. Dépouillement — la jointure QGIS

1. Exporter les points depuis SW Maps (GeoPackage ou SHP).
2. Exporter le CSV depuis l'appli (onglet Points → Exporter le CSV).
3. Dans QGIS : `Traitement → Joindre les attributs par valeur de champ`
   - couche entrée : les points SW Maps, champ : le nom du point
   - couche jointure : le CSV, champ : `id_point`
4. **Vérifier le nombre de correspondances.** S'il manque des lignes, la numérotation a
   dérivé en cours de journée : rattraper avec la colonne `horodatage_iso`, qui donne
   l'ordre réel des saisies et permet de recaler les deux séries.

Reprojeter en **EPSG:2154 (Lambert-93)** pour les calculs de surface et de densité.

### Colonnes exportées

| Colonne | Contenu |
|---|---|
| `id_point` | identifiant du point (`KER-047`) — **clé de jointure** |
| `n_ordre` | numéro seul, entier |
| `date`, `heure`, `horodatage_iso` | heure locale ; l'ISO sert de clé de secours |
| `latitude`, `longitude`, `altitude_m`, `precision_m` | vides en mode waypoint (la position vient de SW Maps) |
| `mode_acquisition` | `wpt` ou `gps` |
| `site`, `secteur`, `observateur_saisie`, `observateur_gps` | contexte |
| `nb_pieds` | 1 = pied isolé ; > 1 = touffe |
| `nb_tiges`, `nb_tiges_floriferes` | comptage végétatif |
| `nb_boutons`, `nb_fleurs_ouvertes`, `nb_fleurs_fanees`, `nb_capsules` | phénologie |
| `total_inflorescences` | somme des quatre précédentes |
| `etat_dessechement` | Intact / Début / Fortement desséché / Sec |
| `nb_oeufs_azure` | œufs de *P. alcon* |
| `oeufs_par_bouton` | ratio calculé — indice de pression de ponte |
| `note` | texte libre |

Le champ `etat_dessechement` est là pour l'épisode caniculaire : croisé avec
`oeufs_par_bouton`, il permet de tester si les pieds atteints portent moins de pontes, et de
ne pas interpréter une chute des effectifs comme un déclin de population alors qu'il s'agit
d'un échec de floraison.

---

## 7. Dépannage

| Symptôme | Cause probable |
|---|---|
| Les numéros ne correspondent plus | Un point pris sans saisie, ou l'inverse. Voir les alertes de l'appli, et recaler par `horodatage_iso` |
| L'appli ne s'ouvre pas hors réseau | Pas lancée au moins une fois avec du réseau (§3) |
| L'écran s'éteint sans arrêt | Réglages → décocher/recocher « Empêcher la mise en veille » |
| Les points ont disparu | Historique de navigation effacé, ou appli désinstallée. **Exportez régulièrement** ; vérifiez le stockage persistant (§3) |
| Solution FLOAT et non FIX | Corrections NTRIP absentes ou base trop éloignée (§2) |

---

## Annexe A — Variante : une seule personne fait tout

Dans cette variante, l'opérateur saisie déclenche lui-même le point : l'appli enregistre la
position centimétrique **en même temps** que les comptages. Plus aucun numéro à s'annoncer,
plus aucune jointure à faire. La personne à la canne ne fait que la tenir.

Le principe : SW Maps tourne **en arrière-plan** comme simple passerelle et publie la
position du récepteur comme « position fictive » du système ; l'appli la lit.

```
RTK Express ──Bluetooth──> SW Maps (arrière-plan) ──position fictive──> Android ──> l'appli
     ^                          |
     └──── corrections RTCM ────┘
```

C'est plus rapide, mais cela suppose trois réglages système et un test de validation. À
activer dans **Réglages → Mode de travail → GPS intégré**.

**a. Débloquer les options développeur.** Réglages → À propos du téléphone → taper 7 fois
sur **Numéro de build** (sur Samsung : Informations sur le logiciel → Numéro de version ;
sur Xiaomi : Version MIUI).

**b. Désigner SW Maps.** Réglages → Système → Options pour les développeurs →
**« Sélectionner l'application de position fictive »** → SW Maps. Si SW Maps n'apparaît pas,
lancez-le une fois puis revenez.

**c. Activer l'émission dans SW Maps.** L'option se trouve dans l'écran de connexion à
l'instrument ou dans les réglages ; le libellé dépend de la version (« Mock Location »,
« Position fictive »).

**d. Tester, dehors, RTK en FIX.** Le bandeau de l'appli doit passer **vert** à **1–5 cm**.
Orange à 0,3–3 m : corrections absentes ou solution FLOAT. Rouge à 4–15 m : la position
fictive ne remonte pas — revenir au protocole du §1.

**e. Si ça ne prend pas.** Le choix de l'application de position fictive se réinitialise
après un redémarrage sur beaucoup de modèles. Vérifier aussi que SW Maps est en batterie
« sans restriction ». Sur Android standard, désactiver « Améliorer la précision de la
localisation ». En dernier recours, « Bluetooth GNSS » ou « GNSS Master » sont conçues pour
cet usage et passent parfois là où SW Maps échoue.

**Cas d'un Pixel sous GrapheneOS.** Configuration plutôt favorable : sans services Google
Play, il n'y a pas de *fused location provider*, le composant qui ignore habituellement les
positions simulées. Le point e sur « Améliorer la précision » ne s'applique pas. En
revanche les permissions par application sont refusées par défaut, et il y en a une de plus
qu'ailleurs :

| Application | Permissions |
|---|---|
| SW Maps | Localisation **précise**, **Appareils à proximité** (le Bluetooth en dépend), **Réseau** (permission propre à GrapheneOS — sans elle le client NTRIP échoue silencieusement) |
| Le navigateur | **Localisation au niveau de l'OS**, en plus de l'autorisation accordée au site |

Le second est l'oubli classique : le site demande la position, on accepte, et rien ne
remonte parce que le navigateur lui-même n'a pas le droit d'en obtenir.

Dans cette variante, l'appli ajoute un moyennage de position, une alerte si la précision se
dégrade, une alerte si un point existe déjà à moins de 50 cm, un onglet **Carte** sans fond
de carte, et des exports **GeoJSON** et **GPX** directement exploitables.

---

## Contenu du dossier

```
app/
  index.html            l'application entière
  sw.js                 cache hors réseau
  manifest.webmanifest  installation sur l'écran d'accueil
  icon.svg              icône
README.md               ce document
```
