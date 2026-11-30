# Home Assistant – partages d'une maison belge

Quatre réalisations Home Assistant testées en conditions réelles (Belgique, novembre 2026), partagées telles quelles pour aider d'autres utilisateurs.

| Dossier | Contenu |
|---|---|
| [`01-vaillant-ebus-eau-chaude`](01-vaillant-ebus-eau-chaude) | Programme d'eau chaude pour chaudière **Vaillant ecoTEC** via **ebusd** (adaptateur eBUS Shield C5), qui cohabite avec un thermostat **Tado** branché sur la borne 24V RT. Pression du circuit, flamme, alerte pression basse. |
| [`02-batterie-virtuelle-engie-flextime`](02-batterie-virtuelle-engie-flextime) | **Simulation d'une batterie domestique** (Zendure, Marstek…) à partir d'un compteur **P1 HomeWizard**, avec les tranches du tarif **ENGIE Flextime** (pleines / creuses / super creuses), recharge de nuit selon **Solcast** et plafond du tarif capacitaire. Pour savoir si une batterie est rentable *avant* de l'acheter. |
| [`03-echo-show-toujours-allume`](03-echo-show-toujours-allume) | Garder un tableau Home Assistant affiché en permanence sur un **Echo Show 15** (Silk + Browser Mod) : vidéo noire en boucle, son de silence, « signe de vie » et réouverture automatique. |
| [`04-tesla-lfp-charge`](04-tesla-lfp-charge) | Gestion de la limite de charge d'une **Tesla à batterie LFP** : 90 % au quotidien, 100 % une fois par semaine (de préférence un jour de soleil), 99 % compté comme charge complète, et mode « Départ 100 % » avec préchauffage — compatible avec une planification de charge gérée par le fournisseur (ENGIE). |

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

*English summary: four tested Home Assistant packages from a Belgian home — Vaillant eBUS hot-water schedule alongside a Tado 24V thermostat, a virtual home battery simulator for the Belgian ENGIE Flextime tariff, keeping an Echo Show 15 dashboard always on, and LFP-friendly Tesla charge limits. Comments and docs are in French.*
