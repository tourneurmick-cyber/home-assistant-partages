# Home Assistant – partages d'une maison belge

Dix réalisations Home Assistant testées en conditions réelles (Belgique, novembre–décembre 2026), partagées telles quelles pour aider d'autres utilisateurs.

| Dossier | Contenu |
|---|---|
| [`01-vaillant-ebus-eau-chaude`](01-vaillant-ebus-eau-chaude) | Programme d'eau chaude pour chaudière **Vaillant ecoTEC** via **ebusd** (adaptateur eBUS Shield C5), qui cohabite avec un thermostat **Tado** branché sur la borne 24V RT. Pression du circuit, flamme, alerte pression basse. |
| [`02-batterie-virtuelle-engie-flextime`](02-batterie-virtuelle-engie-flextime) | **Simulation d'une batterie domestique** (Zendure, Marstek…) à partir d'un compteur **P1 HomeWizard**, avec les tranches du tarif **ENGIE Flextime** (pleines / creuses / super creuses), recharge de nuit selon **Solcast** et plafond du tarif capacitaire. Pour savoir si une batterie est rentable *avant* de l'acheter. |
| [`03-echo-show-toujours-allume`](03-echo-show-toujours-allume) | Garder un tableau Home Assistant affiché en permanence sur un **Echo Show 15** (Silk + Browser Mod) : vidéo noire en boucle, son de silence, « signe de vie » et réouverture automatique. |
| [`04-tesla-lfp-charge`](04-tesla-lfp-charge) | Gestion de la limite de charge d'une **Tesla à batterie LFP** : 90 % au quotidien, 100 % une fois par semaine (de préférence un jour de soleil), 99 % compté comme charge complète, et mode « Départ 100 % » avec préchauffage — compatible avec une planification de charge gérée par le fournisseur (ENGIE). |
| [`05-notifications-et-jours-feries`](05-notifications-et-jours-feries) | Un **script de notification** réutilisable (une seule liste de GSM, groupes « parents » / « famille ») et des **macros Jinja des jours fériés belges** (calcul de Pâques) à importer dans n'importe quel modèle. |
| [`06-alarmo-fenetre-et-armement`](06-alarmo-fenetre-et-armement) | Fenêtre **Alarme** complète autour de **alarmo-card** (détecteurs, Frigate, fumée, caméras, actions, journal) et automatisation qui **refuse le mode Nuit** si une porte est ouverte. Avec le piège du code `[[[ ]]]` dans les fenêtres Browser Mod. |
| [`07-chauffage-relance-gps-waze`](07-chauffage-relance-gps-waze) | **Relance anticipée du chauffage** au retour d'absence : destination GPS de la **Tesla** et temps de route **Waze** comparés au temps de chauffe estimé, sans se faire piéger par les arrêts Superchargeur. |
| [`08-batterie-zendure-flextime`](08-batterie-zendure-flextime) | Pilotage d'une vraie **Zendure SolarFlow 2400 AC+** selon **ENGIE Flextime** : recharge de nuit juste suffisante selon le solaire attendu, respect du tarif capacitaire, consigne −5 W. |
| [`09-chauffage-par-piece-selon-reveil`](09-chauffage-par-piece-selon-reveil) | **Chauffage pièce par pièce piloté par les réveils Sonos** : chaque pièce calcule son heure de départ d'après sa **vitesse de chauffe apprise** chaque matin, pour être à température au lever (salon, salle de bain, chambres, entrée), plus un horaire d'après-midi « chaud au bon moment ». |
| [`10-lave-linge-samsung-local`](10-lave-linge-samsung-local) | **Lave-linge Samsung en local** avec **LocalThings** depuis que l'API SmartThings est payante : programmes en clair (table des codes), **lancement automatique** quand la maison se vide ou en heures creuses, annonce de fin, et une **fenêtre de commande** (programme, température selon le programme, essorage, Démarrer/Pause/Arrêter) avec le lave-linge dessiné et animé. |

## Installation

Chaque dossier contient un fichier *package* Home Assistant (`packages/*.yaml`) et un `README.md` qui explique le fonctionnement et ce qu'il faut adapter.

1. Activer les packages dans `configuration.yaml` (une seule fois) :
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. Copier le fichier voulu dans `/config/packages/`.
3. **Remplacer les noms d'entités** marqués `# À ADAPTER` par les vôtres.
4. Vérifier la configuration, puis redémarrer Home Assistant.

## Avertissements

- Ces fichiers proviennent d'**une** installation : vérifiez chaque entité et chaque seuil avant de les utiliser chez vous.
- La partie eBUS **écrit dans une chaudière**. Lisez entièrement le README du dossier 01 et faites d'abord le test encadré décrit.
- Aucune garantie : utilisation à vos risques (voir [LICENSE](LICENSE)).

---

*English summary: ten tested Home Assistant packages from a Belgian home — Vaillant eBUS hot-water schedule alongside a Tado 24V thermostat, a virtual home battery simulator for the Belgian ENGIE Flextime tariff, keeping an Echo Show 15 dashboard always on, LFP-friendly Tesla charge limits, a reusable notify script and Belgian public-holiday Jinja macros, an Alarmo popup with arm-blocking, early heating restart from Tesla GPS destination and Waze travel time, and a Zendure SolarFlow battery driven by the Flextime tariff, and per-room heating driven by Sonos alarms with a learned warm-up speed for each room, and a Samsung washer controlled locally with LocalThings (SmartThings API now paid): readable programme names, automatic start when the house empties or at off-peak time, and a control popup. Comments and docs are in French.*
