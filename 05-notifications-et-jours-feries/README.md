# Notifications groupées et jours fériés belges

Deux petits outils réutilisables qui ont permis d'alléger une quinzaine d'automatisations.

## 1. Script « Notifier les GSM » (`packages/notifier.yaml`)

Avant, chaque automatisation recopiait sa propre boucle :

```yaml
- repeat:
    for_each: [mobile_app_gsm_parent_1, mobile_app_gsm_parent_2]
    sequence:
      - action: "notify.{{ repeat.item }}"
        data: { title: …, message: … }
```

Maintenant, la liste des téléphones n'existe qu'**à un seul endroit** et chaque automatisation appelle :

```yaml
- action: script.notifier
  continue_on_error: true
  data:
    qui: parents          # parents (défaut), famille, parent_1, [parent_1, enfant_1]…
    titre: "🗑️ Poubelles"
    message: "Sortir les PMC ce soir"
    donnees:              # facultatif : le bloc data habituel de l'appli
      tag: poubelles
      channel: Rappels
```

- `qui` accepte un groupe (`parents`, `famille`), un prénom court, une **liste**, ou directement un nom de service `mobile_app_…`.
- `titre` est facultatif.
- `donnees` est transmis tel quel (boutons d'action, image, tag, canal Android…). `message: clear_notification` + `tag` efface une notification.
- Mode `parallel` : plusieurs automatisations peuvent notifier en même temps.

**À adapter** : l'annuaire (`annuaire`) et la liste `parents` dans la variable `cibles`.

Astuce : si une notification « n'arrive pas », vérifiez la trace du script. Si l'appel est parti sans erreur, le retard vient du téléphone (économie de batterie Android : mettre l'appli Home Assistant en « Non limitée »).

## 2. Jours fériés belges (`custom_templates/jours_feries.jinja`)

Macros Jinja globales (Home Assistant ≥ 2023.4) :

- `paques(annee)` → date de Pâques `'AAAA-MM-JJ'` (algorithme de Meeus/Jones/Butcher, grégorien) ;
- `est_ferie('AAAA-MM-JJ')` → `True` / `False` pour les **10 jours fériés légaux belges** : 1er janvier, lundi de Pâques, 1er mai, Ascension (Pâques + 39), lundi de Pentecôte (Pâques + 50), 21 juillet, 15 août, 1er et 11 novembre, 25 décembre.

Installation : copier le fichier dans `/config/custom_templates/`, puis appeler l'action `homeassistant.reload_custom_templates` (ou redémarrer).

Utilisation :

```jinja
{% from 'jours_feries.jinja' import est_ferie, paques %}
{{ est_ferie(now().date() | string) | bool }}      {# aujourd'hui férié ? #}
{{ paques(2027) }}                                  {# 2027-03-28 #}
```

> Une macro renvoie toujours du **texte** : ajoutez `| bool` pour obtenir un vrai booléen.

Exemples d'usage : ne pas faire sonner les réveils un jour férié, ne pas préchauffer la voiture, décor de Pâques sur un tableau, capteur « jour de repos ».

Vérifié : Pâques 2026-04-05, 2027-03-28, 2028-04-16 ; lundi de Pâques, Ascension et Pentecôte 2027 reconnus.
