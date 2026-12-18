# Lave-linge Samsung en local (LocalThings) : programmes en clair, lancement automatique et fenêtre de commande

Depuis le **15 décembre 2026**, Samsung fait **payer l'accès à l'API SmartThings**, même pour Home Assistant : sans abonnement, l'intégration SmartThings tombe en « API quota exceeded » et le lave-linge apparaît « arrêté » ou indisponible.

La solution utilisée ici : **[LocalThings](https://github.com/mbillow/localthings)** (HACS), qui parle **directement à la machine sur le réseau local**, sans cloud. On y gagne même par rapport à SmartThings : on peut **choisir le programme, la température, le nombre de rinçages et l'essorage, et lancer la machine** depuis Home Assistant.

## Ce que contient ce dossier

| Fichier | Contenu |
|---|---|
| [`packages/lave_linge_samsung_local.yaml`](packages/lave_linge_samsung_local.yaml) | Interrupteur « lancement auto », capteur **programme en clair**, automatisation de **lancement automatique** (maison vide en journée ou 22h), **annonce de fin**, et une estimation de consommation Powercalc (en commentaire). |
| [`dashboard/fenetre-lave-linge.yaml`](dashboard/fenetre-lave-linge.yaml) | Une **fenêtre Browser Mod** ouverte en touchant la tuile du lave-linge : lave-linge dessiné et animé, état, programme, heure de fin, avancement, boutons Démarrer / Pause / Arrêter, choix du programme, de la température, du nombre de rinçages et de l'essorage, armement du lancement auto. |

## Installer LocalThings (lave-linge « ancienne génération »)

Les lave-linge Samsung de la famille **TP6X** (ici un **WW6500**) utilisent une ancienne interface **HTTPS sur le port 8888**, avec un **jeton d'appareil** :

1. **Réserver l'adresse IP** de la machine dans la box (sinon elle change et l'intégration la perd). Après la réservation, **couper vraiment le courant** 30 s : un simple arrêt par le bouton ne suffit pas pour qu'elle reprenne la nouvelle adresse.
2. Sur la machine : **porte fermée** et **Smart Control (contrôle à distance) activé**. Sans ça, elle quitte le Wi-Fi au bout de quelques minutes et ne répond plus.
3. Ajouter LocalThings, donner l'IP, **laisser le jeton vide** : la machine renvoie son jeton à Home Assistant sur le **port 8889**.
4. Certains modèles « stricts » (dont le WW6500) **refusent le certificat** que LocalThings génère : il faut coller dans LocalThings le **certificat de l'autorité Samsung AC14K_M et sa clé**. On les trouve dans des projets communautaires (chercher « AC14K_M »). Sur un téléphone Android, **ne pas ouvrir le fichier .pem** (Android veut l'installer comme certificat) : copier le texte.

## Les programmes : des codes bruts

Sur ce modèle, LocalThings affiche les programmes en **codes** (`5b`, `5d`, `66`…). Leur nom se trouve dans les traductions de LocalThings (table `washer_cycle_table_00`). Nous l'avons vérifiée sur la machine (Draps lancé → `66`, Super Éco → `5d`, qui ne propose que « froid ») :

| Code | Programme | Code | Programme |
|---|---|---|---|
| 5b | Coton | 60 | Vêtements d'extérieur |
| 5c | Extra rapide | 61 | Textiles foncés |
| 5d | Super Éco | 63 | Nettoyage du tambour |
| 66 | Draps | 64 | Rinçage + essorage |
| 5e | Délicat | 6c | Jean |
| 5f | Spécial bébé | 65 | Laine |
| 67 | Synthétiques | 68 | Coton Éco |

Essorage : `rinse_hold` (arrêt cuve pleine), `no_spin`, `400` à `1400`.

Rinçages : `0` à `3` (entité `select.…_nombre_de_rincages`).

## Le lancement automatique

On prépare la machine (linge, lessive, programme, porte fermée, Smart Control activé), on **arme** « Lave-linge - lancement auto », et Home Assistant la lance :

- **dès que la maison se vide en journée** (entre 8h et 16h), pour profiter du solaire ;
- sinon **à 22h**, au début des heures creuses.

Il vérifie 12 secondes plus tard que la machine tourne vraiment : si oui, il **désarme** et prévient (avec l'heure de fin) ; sinon il prévient et **reste armé**.

## Bon à savoir (mesuré sur le WW6500)

- Le **programme choisi** depuis Home Assistant est **retenu puis envoyé au moment du « Démarrer »**, avec les réglages par défaut de ce programme.
- La **liste des températures change selon le programme** (Super Éco : froid seulement ; Draps : froid, 20, 30, 40). La fenêtre n'affiche que celles qui existent.
- **« Arrêter » sur une machine au repos** la met en pause et remet les réglages par défaut du programme.
- **Smart Control se désactive** quand la machine reste éteinte un moment ou après une coupure de courant : il faut le réactiver sur la machine avant un lancement à distance.
- **Consommation** sans prise de mesure : Powercalc (500 W quand elle tourne, 1 W sinon). Attention, si on change ensuite l'entité source de Powercalc, il crée des doublons (`_2`, `_3`) qu'il faut supprimer dans les entités.

## Le piège des fenêtres Browser Mod

Une tuile `custom:button-card` qui ouvre une fenêtre **calcule elle-même tous les codes `[[[ ... ]]]` écrits dans la fenêtre**, avec **sa propre entité**, au moment du clic. Chez nous, la rubrique Température affichait « idle / active / pause » (les états de la machine) au lieu des températures.

**La règle : aucun `[[[ ]]]` directement dans la fenêtre.** Tout le code est rangé dans des **modèles** (`button_card_templates` : `ll_tete`, `ll_temp`, `ll_auto`…), que la fenêtre ne fait qu'appeler. (Même piège déjà décrit dans le dossier 06.)

## À adapter

- Le **préfixe des entités** LocalThings (`samsung_washer_tp6x_ww6500_`), qui dépend du modèle.
- `notify.mobile_app_mon_gsm`, `binary_sensor.quelqu_un_a_la_maison` (présence), l'heure des heures creuses (22h).
- `sensor.lave_linge_power` dans l'en-tête de la fenêtre (mesure réelle ou estimation Powercalc).
- Sur **téléphone** : rayon 22 px, pas de largeur minimale, programmes sur 2 colonnes, température, rinçages et essorage sur 3, et en-tête en une colonne (voir les commentaires du fichier).
