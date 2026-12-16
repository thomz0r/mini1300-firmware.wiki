**Français** · [English](The-Mini1300-and-me)

# Le Mini1300 et moi : pourquoi ce firmware

## Un appareil que j'utilise depuis des années

J'ai ce Mini1300 depuis quelques années et je m'en sers souvent : réglage d'antennes HF, vérification de câbles,
mise au point de boîtes d'accord, petits filtres. C'est un appareil plutôt bien conçu : un vrai pont de mesure, une
grande prise N, un écran tactile de 4,3 pouces lisible, une batterie, une carte microSD, et un firmware riche
(balayage, abaque de Smith, TDR, quartz, L/C-mètre, générateur, et même un keyer vocal et un émetteur WSPR/FT8).

Mais avec le temps, les défauts se sont accumulés : quelques mesures bizarres (une réactance qui change de signe
sans raison sur une antenne très désadaptée), des plantages dans certains écrans, une interface datée avec des
polices pixelisées, et aucun moyen confortable de travailler depuis un ordinateur. Le matériel méritait mieux : il
était temps de relifter un peu le produit.

Ce wiki raconte ce travail : ce que l'appareil sait faire, ses limites, comment il se situe face aux petits VNA
actuels, et ce qui a été corrigé et ajouté jusqu'à la version 2.4.2.

## Ce qu'il y a dans la boîte

Le Mini1300 est un clone commercial de l'analyseur **EU1KY AA v3** de Yury Kuchura, un projet ouvert construit sur
une carte **STM32F746G-Discovery**. Le firmware livré est la version **1.0A de KD8CEC**, qui reprend le travail
d'EU1KY et de DH1AKF. Le signal de mesure vient d'un synthétiseur **Si5351**, et le pont mesure la réflexion sur la
prise ANT (S11). Une seconde prise (VNA) permet une mesure de transmission simple (S21).

## Les limites de l'appareil

Il faut connaître ces limites pour bien s'en servir :

- **Le Si5351 produit un signal carré**, et sa fréquence fondamentale plafonne vers 200 à 300 MHz selon les
  puces (l'écran « Oscillator Test » de Settings le mesure). Au-delà, l'appareil travaille sur les **harmoniques**
  (3e, 5e…), beaucoup plus faibles. Jusqu'à 1300 MHz, cela suffit pour trouver une résonance ou comparer deux
  réglages, mais la précision et la dynamique baissent nettement en UHF. Les « 1300 MHz » du nom sont donc à
  prendre avec recul : c'est en **HF et en bas de VHF** que l'appareil est vraiment précis.
- **Un seul port de mesure complet.** La mesure S21 existe, avec un simple étalonnage de référence, mais ce n'est
  pas un VNA deux ports étalonné : pour caractériser finement un filtre ou un amplificateur, un vrai VNA fait mieux.
- **La précision dépend de l'étalonnage OSL.** Il faut le refaire au bout du câble utilisé ; sans lui, les mesures
  dérivent dès que la fréquence monte.
- **Vitesse modeste** : environ 50 points par seconde en balayage, bien assez pour régler une antenne, lent pour
  des balayages très fins.
- **Puissance de sortie faible**, et pas d'isolation entre les prises : pas question de mesurer en présence d'un
  émetteur voisin.

## Et les petits VNA actuels ?

Depuis quelques années, des VNA très bon marché ont changé la donne. Ordres de grandeur, d'après les fiches des
fabricants (les clones varient beaucoup) :

| Appareil | Gamme | Ports | Dynamique annoncée | Remarques |
|---|---|---|---|---|
| **Mini1300** | 0,1 – 1300 MHz | S11 + S21 simple | bonne en HF, faible au-delà de ~300 MHz | Si5351, harmoniques au-delà de 200–300 MHz, gros écran, prise N |
| **NanoVNA-H / H4** | 10–50 kHz – 1,5 GHz | 2 ports (S11, S21) | ~70 dB jusqu'à 300 MHz, ~60 dB jusqu'à 900 MHz, ~40 dB au-delà | Si5351 aussi, harmoniques au-delà de 300 MHz ; très répandu, nombreux clones |
| **NanoVNA V2 (S-A-A-2, V2 Plus4)** | 50 kHz – 3 à 4,4 GHz | 2 ports | 70 dB sans moyennage, jusqu'à ~90 dB avec moyennage (< 1 GHz) | synthétiseur ADF4350, signal fondamental, bien plus juste en UHF |
| **LiteVNA 62/64** | 50 kHz – 6,3 GHz | 2 ports | > 70 dB sous 3 GHz, > 50 dB au-dessus | descendant du V2, compact, très bon rapport prix/gamme |

Ce qu'il faut en retenir :

- En **HF**, le Mini1300 tient très bien la comparaison : son pont est bon, sa prise N est robuste et son grand
  écran est confortable sur le terrain.
- En **VHF haute et UHF**, un NanoVNA V2 ou un LiteVNA est bien plus précis, parce qu'il produit directement le
  signal au lieu d'utiliser des harmoniques.
- Les NanoVNA ont surtout un **écosystème logiciel** : NanoVNA-Saver, extension de port, export Touchstone,
  pilotage par script. C'est précisément ce qui manquait au Mini1300, et ce que la version 2 lui apporte.

## Le travail réalisé

Tout est parti d'une sauvegarde complète de la flash d'origine, puis de la recompilation des sources 1.0A sur Mac,
en vérifiant que le binaire reconstruit fonctionnait comme l'original. Ensuite, par étapes, chaque version étant
flashée, relue et testée sur l'appareil :

### Corrections de bugs (1.0B)

Une revue du code a mis en évidence plusieurs vrais défauts, corrigés et proposés au projet d'origine :

- **Moyennage des phases** : des phases proches de ±180° étaient moyennées comme de simples nombres, ce qui donnait
  environ 0° ; sur les charges à fort ROS, la réactance pouvait changer de signe. La phase est maintenant
  « déroulée » avant le filtrage.
- **Interpolation de l'étalonnage OSL** : en haut de bande, le calcul lisait une case au-delà du tableau et
  utilisait de mauvaises fréquences.
- **Boucle de remesure infinie** sans signal, **débordement du tampon série**, réponses `ERROR` parasites du
  protocole AA-600, bornage faux dans l'émulation miniVNA, indicateurs audio partagés avec les interruptions sans
  `volatile`, et diverses corrections plus petites.

### Nouvelle interface (1.0D à 1.0F)

Polices **Roboto** lissées à la place des polices pixelisées, nouveau **menu principal** avec une couleur vive et
une icône par fonction, boutons arrondis, écran de démarrage intégré. Tous les graphismes sont générés par des
scripts Python, donc modifiables. La mise à jour de la 2.0 étend ce thème aux écrans Settings, Quartz, TDR,
RF Generator et Snapshots, avec un bandeau de titre de la couleur de la fonction.

### Plantages corrigés

Certains écrans d'origine dessinaient hors de l'écran : un rectangle vide donnait une taille négative, donc un
remplissage géant qui écrasait la mémoire voisine. Sans conséquence visible tant que cette mémoire était libre, ce
défaut faisait planter l'appareil (Single Freq., Find Freq.) dès qu'elle a servi au réseau. Les fonctions de dessin
sont maintenant bornées à l'écran.

Une dernière revue du code a encore corrigé quelques points : l'API réseau qui pouvait se bloquer quand l'appli
abandonnait des requêtes, un petit débordement de mémoire à l'affichage de la batterie (présent depuis la 1.0A),
un arrêt complet si on réglait le câble à distance sans carte SD, et le refus des requêtes lancées par d'autres
sites web. Les bugs déjà présents dans la 1.0A d'origine ont été proposés au projet de KD8CEC / DH1AKF.

## La version 2 : des fonctions reprises des VNA

L'idée de la version 2 est simple : donner au Mini1300 ce qui rend les NanoVNA si pratiques au quotidien.

- **Compatibilité NanoVNA-Saver** : le Mini1300 comprend les commandes du shell NanoVNA (`info`, `sweep`, `scan`,
  `frequencies`, `data`…). NanoVNA-Saver le pilote donc comme un NanoVNA pour les mesures S11 : balayages, abaque de
  Smith, ROS, export Touchstone.
- **Extension de port (compensation de câble)** : on indique la longueur du câble jusqu'à l'antenne, et
  l'appareil retire son déphasage de chaque mesure, comme la fonction « electrical delay » des VNA. On lit
  l'antenne elle-même, pas l'ensemble câble plus antenne.
- **Ethernet** : la carte Discovery a une prise RJ45 qui n'était pas utilisée. La 2.0 ajoute une pile réseau
  (LwIP), le DHCP et le nom `mini1300.local`. Le protocole série passe aussi par **TCP, port 5025** :
  NanoVNA-Saver s'y connecte directement, sans câble USB.
- **API JSON et appli de pilotage** : plutôt qu'un site web embarqué, une API légère et une appli sur l'ordinateur
  (`tools/mini1300_app.py`, Python sans dépendance) : balayages avec ROS, R/X, abaque de Smith et pertes de retour,
  export CSV et `.s1p`, générateur, et surtout **l'écran du Mini1300 en direct**, où un clic de souris est un appui
  sur l'écran tactile. Tout l'appareil se pilote depuis le bureau.
- **Mémoire** : les tables d'étalonnage ont été déplacées dans la SDRAM pour faire de la place au réseau.
- **Audio et PTT par le réseau** : l'onglet Audio / PTT de l'appli transporte le son dans les deux sens (UDP 5026) et
  passe l'émetteur en émission par la sortie PB4, avec des sécurités qui relâchent le PTT dès que le flux s'arrête.
- **Correctifs du firmware officiel EU1KY 1.04** : blocage de la carte SD dans les rappels DMA, tampons des écrans
  dans le tas SDRAM, analyse d'en-tête BMP, écrans des captures dans la couleur du thème, format Touchstone
  `Z RI R 50`.

Après la 2.0, quelques étapes de plus :

- **2.1, plus de scintillement** : chaque mise à jour de l'écran est dessinée dans la couche d'affichage cachée,
  puis montrée au retour vertical suivant, avec une couche par banc de SDRAM comme dans le firmware EU1KY d'origine.
  Plus les correctifs EU1KY 1.05.
- **2.2, longueur et Z0 d'un câble** : la longueur électrique d'une ligne ouverte en degrés dans Single Freq., et un
  bouton **Line Z0** dans l'écran TDR qui trouve la fréquence du quart d'onde et donne le Z0 et la longueur du câble.
  Plus la boucle audio du codec coupée et un correctif du clavier à l'écran.
- **2.2-1, plus robuste** : si le Si5351 bloque le bus I2C, le firmware le libère et recommence au lieu d'échouer ;
  l'écran Audio DSP s'écoute depuis l'ordinateur ; la calibration OSL devient un assistant pas à pas (consigne,
  progression, contrôle de chaque étalon, vérification avant d'enregistrer) ; la calibration matérielle est protégée
  par des copies ; l'heure se règle par NTP, à la demande ou dès que l'Ethernet est branché.
- **2.2-2** : corrections trouvées en relisant le code (valeur de la charge contrôlée pendant la calibration,
  pas d'enregistrement d'une calibration matérielle hors limites, NTP relancé et resynchronisé chaque jour).
- **2.3, nouvel aspect** : thème sombre et courbes lissées sur tous les écrans, une seule barre du bas (Home, Back, ?)
  et une aide intégrée en français et en anglais sur la carte SD.
- **2.4.0, mises à jour depuis GitHub** : aide, images et certificats téléchargés en HTTPS, une pastille orange quand
  un nouveau firmware sort ; calculs revus (réponse indicielle du TDR par somme cumulée, moyennage par médiane avec
  rejet à 3σ, Fs et Fp du quartz interpolés) ; nouveaux écrans de réglage.
- **2.4.1, une calibration plus claire** : un menu Calibration en quatre tuiles avec leur état, un avertissement avant
  de mesurer sans calibration, le dessin de l'étalon à visser dans l'assistant OSL, et l'adresse du flasheur web avec
  un QR code quand un nouveau firmware sort.
- **2.4.2, de l'aide pour régler** : Tune SWR trouve la résonance et dit de raccourcir ou de rallonger l'antenne, le
  curseur du balayage se place sur le ROS minimum, un réglage d'atténuateur en S21, des fichiers OSL nommés, un écran
  Settings > Info, et le même protocole série sur la prise USB de la carte.

Le résultat, c'est un analyseur que je continue d'utiliser sur le terrain avec son écran, et que je peux aussi
piloter depuis le PC comme un NanoVNA, avec ses limites connues en UHF.

## Liens

- Code, firmware et manuels : [dépôt GitHub](https://github.com/thomz0r/mini1300-firmware) ·
  [dernière release (2.4.2)](https://github.com/thomz0r/mini1300-firmware/releases/tag/v2.4.2)
- Manuel d'utilisation 2.4.2 : [PDF en français](https://github.com/thomz0r/mini1300-firmware/releases/download/v2.4.2/manuel-mini1300-2.4.2-fr.pdf) ·
  [English PDF](https://github.com/thomz0r/mini1300-firmware/releases/download/v2.4.2/mini1300-2.4.2-manual-en.pdf)
- Projet d'origine : [EU1KY AA v3](https://github.com/EU1KY/eu1ky_aa_v3) ·
  [version KD8CEC / DH1AKF](https://github.com/maker99/antennaanalyzer-eu1ky-kd8cec---dh1akf)
- [NanoVNA-Saver](https://github.com/NanoVNA-Saver/nanovna-saver)
