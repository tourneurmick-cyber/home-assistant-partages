# Vaillant ecoTEC + eBUS : programme d'eau chaude avec un thermostat Tado

Home Assistant pilote la **consigne du ballon d'eau chaude** d'une chaudière Vaillant via **ebusd**, tandis que le **chauffage reste commandé par le thermostat** (Tado) branché sur la borne 24V RT. Bonus : pression du circuit, flamme, alerte pression basse.

## Matériel testé

- Chaudière **Vaillant ecoTEC plus VC BE 306/5-5** (régulateur `BAI00`, SW 0604, HW 5502) + **ballon séparé de 150 L**.
- Adaptateur **eBUS Adapter Shield C5** (adapter.ebusd.eu), branché **seul** sur la borne « BUS − + » de la chaudière.
- Module Home Assistant **eBUSd** (dépôt `LukasGrebe/ha-addons`), options `--mqttjson` et `--accesslevel=*` (nécessaire pour écrire).
- Thermostat **Tado** sur la borne « 24V= RT ». Pont d'origine sur « Burner off ».

## Ce qu'on a appris (à lire absolument)

1. **L'adaptateur C5 ne prend AUCUN courant sur le BUS** (isolation galvanique) : alimentation **USB-C 5 V obligatoire**.
2. **Configurer le C5** : la page Wi-Fi `192.168.4.1` n'a jamais réussi à le connecter à une box Proximus. Ce qui a marché :
   brancher le C5 en **USB au PC**, aller avec Chrome sur la page « Firmware » du fabricant, flasher la dernière version en cochant **« Erase device »** (bouton tenu en branchant = mode flashage), puis **WPS** : 1 appui sur le bouton du C5 (LED rouge fixe) + bouton WPS de la box. « Logs & Console » montre le Wi-Fi en direct.
   Bouton tenu **pendant le démarrage** (LED qui « respirent ») = mode secours, point d'accès « EBUS » seul.
3. **Voyant vert « eBUS »** du C5 : **fixe** = pas de tension BUS (fil ou connecteur mal remis), **éteint** = BUS présent sans trafic, **clignotant** = OK.
4. **Aucun réglage simple n'existe pour la seule consigne d'eau chaude** : il faut le message `SetMode` (B510 00), celui qu'envoient les programmateurs Vaillant. Il contient aussi la **température de départ du chauffage** et le mode → on recopie la valeur de la façade.
5. **Test encadré (réussi)** : avec HA qui envoie `SetMode`, la chaudière **ne chauffe pas** sans demande du Tado, **démarre** 35 s après une demande du Tado, et **s'arrête** quand elle cesse. La borne 24V RT reste donc écoutée.
6. **La chaudière garde la DERNIÈRE consigne reçue** : elle ne revient **pas** seule à son réglage quand HA se tait (encore 45 °C après 4 min). D'où le renvoi de « 50 °C » à l'arrêt du programme et l'alerte si la liaison est coupée.
7. **La chaudière plafonne la consigne au bouton d'eau chaude de la façade** (60 °C envoyé → 50 °C retenu avec la façade sur 50). Pour l'anti-légionelle, mettre la façade sur 60 °C.
8. **ebusd oublie les interrogations MQTT (`?1`) à chaque redémarrage** → automatisation qui les redemande.

## Mesures avant le programme (48 h, ballon 150 L)

- Le ballon perd **~1,2 °C par heure** au repos (≈ 210 W, ≈ 2 000 kWh de gaz par an).
- La chaudière le réchauffait **2 fois par jour pour rien** (petit matin et après-midi).
- Gain estimé du programme : **~60-70 € par an** + 2 démarrages de chaudière de moins par jour.

## Mise en route conseillée

1. Installer ebusd, vérifier la lecture (températures, `StorageTempDesired`…).
2. **Test encadré** (20-30 min, quelqu'un à côté de la chaudière) : envoyer `SetMode auto;60;45;…` toutes les 15 s, vérifier que la consigne du ballon passe à 45 °C, puis faire monter et descendre la consigne du thermostat pour vérifier que la chaudière lui obéit toujours. Renvoyer ensuite `auto;60;50;…`.
3. Mettre le bouton d'eau chaude de la façade sur 60 °C.
4. Copier le package, adapter les lignes `# À ADAPTER`, activer `input_boolean.eau_chaude_programme_actif`.

Commande utile (port TCP 8888 d'ebusd) : `find -w -l * -c bai -f SetMode` affiche la définition du message.
