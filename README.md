# BREIZH IPTV — releases

APK de l'app IPTV perso (client Xtream Codes / M3U, usage privé famille).

## Page d'installation et de mise à jour

**https://breizh-iptv.pages.dev** : toujours la dernière version.

| Adresse à taper dans Downloader | APK |
|---|---|
| `breizh-iptv.pages.dev/tv` | arm64-v8a (64 bits) |
| `breizh-iptv.pages.dev/tv32` | armeabi-v7a (32 bits, ou si « app non installée ») |

Sources de la page : `site/` (Cloudflare Pages, redirections vers `apk/maj/`).

## Code Downloader (Android TV / Fire TV)

Dans l'app **Downloader**, taper simplement le code :

| Code | APK | Pour |
|---|---|---|
| **`9436702`** | arm64-v8a | TV/box 64 bits — **cas général, essayer d'abord** |
| **`9562453`** | armeabi-v7a | TV/box 32 bits ancienne (si « app non installée » avec l'autre) |

Équivalents navigateur : https://aftv.news/9436702 · https://aftv.news/9562453

## Téléchargement Downloader (v0.9.1)

Ces fichiers restent en **0.9.1** : première installation seulement. Les versions
suivantes s'installent depuis l'appli (fenêtre à l'ouverture, ou Paramètres → Mise à jour),
qui les télécharge dans `apk/maj/`.

| Appareil | APK | Lien direct |
|---|---|---|
| Android TV / box / téléphone récent (64 bits) | `fredyiptv-arm64-v8a.apk` | https://github.com/fredy29840/fredyiptv/raw/main/apk/fredyiptv-arm64-v8a.apk |
| TV/box ancienne 32 bits (ex. TCL) | `fredyiptv-armeabi-v7a.apk` | https://github.com/fredy29840/fredyiptv/raw/main/apk/fredyiptv-armeabi-v7a.apk |
| Émulateur PC | `fredyiptv-x86_64.apk` | https://github.com/fredy29840/fredyiptv/raw/main/apk/fredyiptv-x86_64.apk |

En cas de doute sur l'architecture : prendre **arm64-v8a** d'abord ; si
« app non installée », prendre **armeabi-v7a**.

## Installation sur Android TV (Downloader)

1. Installer **Downloader** (AFTVnews) depuis le store de la TV.
2. Autoriser les sources inconnues pour Downloader
   (Paramètres → Applications → Accès spécial → Installer apps inconnues).
3. Entrer l'URL du lien direct ci-dessus (arm64-v8a en général).
4. Installer, ouvrir, se connecter au serveur.

## Nouveautés v0.9.12 (mise à jour depuis l'appli seulement)

- **Fiches de films** : « Réponse illisible » corrigé sur le serveur Rapido, avec l'image de fond
- **Séries** : même tolérance pour les fiches au format inhabituel

## Nouveautés v0.9.11 (mise à jour depuis l'appli seulement)

- **Paramètres** en grandes tuiles, sections plus courtes, textes plus lisibles
- **Écran Groupes** : afficher, masquer et ranger les groupes, par langue
- **Guide** : noms de chaînes lisibles (« FR - » et « FHD » retirés, colonne plus large)
- **Panne du serveur** : le guide, les films et les séries réessaient seuls
- **Lecture refusée (401)** : le message dit si l'abonnement est expiré, le mot de passe refusé ou la ligne sans doute déjà utilisée
- **Mise à jour** : une fenêtre l'annonce à l'ouverture

## Nouveautés v0.9.10 (mise à jour depuis l'appli seulement)

- **Veille** : la TV ne se met plus en veille pendant une chaîne lancée depuis le guide
  (l'aperçu annulait la demande du plein écran en se fermant).
- **Son** : certaines chaînes envoient l'audio très décalé de l'image ; l'appli le recale
  (chaînes muettes, ou image sans son).
- **Guide** : plus de lignes vides après la fin des données du programme TV, remplies de
  cases « Pas d'information » ; DROITE depuis les groupes arrive sur la case en cours,
  DROITE au bout d'une ligne ne saute plus sur la ligne du dessus, RETOUR revient bien à
  l'heure actuelle ; défilement plus fluide.
- **Barre latérale** : GAUCHE met le focus sur la rubrique en cours (TV, Films, Séries).
- **Enregistrements** : ● rouge devant la chaîne en cours d'enregistrement dans le guide ;
  retour du lecteur sur la ligne lue ; dossiers vides supprimés ; enregistrement refusé
  s'il reste moins de 700 Mo, arrêté sous 400 Mo.
- **Ligne occupée** : sur un refus du serveur (403), l'appli dit si l'abonnement a expiré
  ou si la ligne est sans doute déjà utilisée sur un autre appareil.
- **Mise à jour** : l'appli vérifie l'empreinte de l'APK téléchargé avant de l'installer.

## Nouveautés v0.9.9 (mise à jour depuis l'appli seulement)

- **Port bloqué** : si le port du serveur ne répond pas (bloqué par la box ou le
  fournisseur d'accès, ou HTTPS annoncé mais fermé), l'appli essaie toute seule le port
  8080 puis 80, en http, et enregistre dans le profil celui qui marche. Le port saisi
  n'est plus remplacé par celui annoncé par le serveur.
- **Contrôle parental** : après le code PIN, les chaînes d'un groupe verrouillé
  s'affichent tout de suite (le groupe restait vide jusqu'au rechargement du guide).
- **Chaînes bloquées en chargement** : certains flux ont l'audio et la vidéo décalés ;
  ExoPlayer restait en chargement puis affichait « Flux bloqué ». L'appli bascule
  maintenant toute seule sur VLC au bout de 3 secondes.

## Nouveautés v0.9.8 (mise à jour depuis l'appli seulement)

- **Diagnostics** : le test de débit ne télécharge plus tout le catalogue pour trouver un
  flux à mesurer. Sur les gros serveurs (Rapido) et les boîtiers peu puissants, il
  affichait à tort « Aucun flux testable sur ce compte ».

## Nouveautés v0.9.7 (mise à jour depuis l'appli seulement)

- **Diagnostics** : le test de connexion utilise le HTTPS quand le serveur est réglé en
  HTTPS, et le test de débit affiche « Serveur injoignable » au lieu de « Aucun flux
  testable » quand le serveur ne répond pas.
- **Fluidité** : moins de redessins inutiles dans les listes et le guide.

## Nouveautés v0.9.6 (mise à jour depuis l'appli seulement)

- **Plus rapide** : démarrage et premiers défilements accélérés (profil de précompilation
  pour le guide, les chaînes et la recherche). Le gain complet arrive après la première
  nuit, quand Android a recompilé l'appli.

## Nouveautés v0.9.5 (mise à jour depuis l'appli seulement)

- **Choix du serveur depuis le menu** : item « Serveur : … » (dès 2 serveurs), OK ouvre la
  liste, OK sur un serveur bascule tout de suite, sans tout recharger. Profil enfant : PIN.
- Écran des serveurs : OK sur toute la ligne active le serveur ; suppression confirmée,
  le dernier serveur ne se supprime plus (utiliser « Déconnexion »).
- **Lecteur** : après un changement de chaîne (CH+ / CH-), une coupure ou « Réessayer »
  ne ramène plus sur la chaîne de départ.

## Nouveautés v0.9.4 (mise à jour depuis l'appli seulement)

- **Plusieurs serveurs sur la même TV** : les groupes, chaînes, films et séries d'un serveur
  ne sont plus écrasés par ceux d'un autre quand les numéros se recoupent (groupes ou
  séries qui disparaissaient). Après la mise à jour, faire « Mettre à jour » sur chaque
  profil pour retrouver ce qui avait disparu.
- **Guide** : Paramètres → EPG → « Groupes du guide » pour ne charger les programmes que
  des groupes choisis ; sources de guide par défaut pour tout serveur.
- Mise à jour automatique : ne se relance plus à chaque démarrage après une mise à jour
  coupée ou en échec.
- ⚠️ La base passe en v18 : ne pas réinstaller la 0.9.3 ou plus ancienne par-dessus.

## Nouveautés v0.9.3 (mise à jour depuis l'appli seulement)

- **Tablette** : même interface que la TV (guide, Films, Séries, enregistrements, tous les
  Paramètres, **contrôle parental**), utilisable au doigt : toucher = afficher les
  commandes du lecteur, glisser vers le haut / le bas = chaîne suivante / précédente,
  toucher ou glisser la barre de progression pour avancer dans un film, appui long =
  menu (comme l'appui long OK de la télécommande), code PIN au clavier.
- **Téléphone** : boutons de changement de chaîne qui marchent, commandes du lecteur TV.
- Mise à jour depuis l'appli aussi sur tablette et téléphone.

## Nouveautés v0.9.2 (mise à jour depuis l'appli seulement)

- **DNS chiffré** : l'appli trouve les serveurs par DNS chiffré (Cloudflare, puis Google),
  plus par le DNS de la box. Contourne les blocages de certains fournisseurs (Free :
  « Réponse illisible : pas un panel Xtream »). Lecteur VLC non couvert.
- Guide : les chaînes « NO MATCH » (créneaux d'événement vides) sont écartées, et
  l'aperçu ne se lance plus seul à l'ouverture quand le contrôle parental est actif.

## Nouveautés v0.9.1

- **Mise à jour depuis l'appli** : Paramètres → Général → « Rechercher une mise à jour »,
  puis « Installer la version … ». L'appli télécharge la nouvelle version et ouvre
  l'écran Android « Installer ? » : il reste à confirmer. Profils et historique gardés.
- La première fois, Android demande d'autoriser BREIZH IPTV à **installer des applis
  inconnues** : activer une seule fois. Sur certaines TV (Android 8 à 11), l'appli se
  ferme à ce moment : la rouvrir, le téléchargement reprend seul.
  Fire TV : Paramètres → Ma Fire TV → Options pour les développeurs → Installer des
  applis inconnues.
- Cette version s'installe encore par **Downloader** ; les suivantes, depuis l'appli.

## Nouveautés v0.9.0

Contrôle parental :
- **« Ma liste »** ne montre plus les favoris d'un groupe verrouillé.
- **P+ / P-** et le guide sautent les groupes verrouillés.
- Une **reco** vers un groupe verrouillé demande le code PIN (refusée sur téléphone).
- Après **5 codes faux**, nouvel essai possible au bout de 30 s.

Lecteur :
- **Bascule automatique** ExoPlayer ↔ VLC quand un flux refuse de se lire
  (message « Lecture via VLC » / « Lecture via ExoPlayer »).
- **Son** : l'appli rend la main quand une autre appli joue du son, et reprend au retour.
- Un **film coupé par le réseau** reprend tout seul où il en était.
- La TV ne se met plus en veille pendant l'**aperçu** d'une chaîne.

Mise à jour du serveur et guide :
- **Plus rapide** : seules les chaînes, films et séries modifiés sont réécrits.
- Option **« groupes visibles seulement »** (Paramètres → Apparence) : les groupes masqués
  ne sont plus chargés, utile sur les gros serveurs.
- **Guide fusionné** choisi selon le serveur du profil.

Divers :
- Séries : l'entrée « Historique » est toujours là, GAUCHE et la catégorie sont gardées.
- Enregistrements : avertissement si la veille basse consommation d'Android 14 est active.

## Nouveautés v0.8.2

- **Rechercher une mise à jour** : Paramètres → Général → Application. L'appli dit si une
  version plus récente est sortie, avec ses nouveautés et le code Downloader à utiliser.
  Elle vérifie aussi d'elle-même au lancement (une fois par jour) et prévient par un court
  message.
- Rien d'autre ne change par rapport à la v0.8.1.

## Nouveautés v0.8.1

Enregistrements, réveil, rappels :
- Sur les TV récentes (Android 12 et plus), l'appli **se fermait** en programmant un
  enregistrement, un réveil, un minuteur de veille ou un rappel de programme. Corrigé.
- Un enregistrement continue désormais **TV en veille et appli quittée** (il s'arrêtait
  au bout de quelques minutes), et supporte mieux les coupures réseau.

⚠️ TV sous **Android 14 ou plus** : en veille, Android coupe le réseau des applis
installées à part, l'enregistrement s'arrête au bout de 10 s. À régler une fois par TV,
depuis un ordinateur avec ADB :
`adb shell settings put global low_power_standby_enabled 0`

⚠️ **Réveil** (allumer la TV sur une chaîne à l'heure) : sur Android 10 et plus, autoriser
l'appli à « s'afficher par-dessus les autres applis » (Paramètres → Applis → Accès spécial
aux applis), sinon la TV reste en veille. Ou, par ADB :
`adb shell appops set com.fred.iptv SYSTEM_ALERT_WINDOW allow`

## Nouveautés v0.8.0

Enregistrements :
- **Programmer un enregistrement** depuis le guide : MENU sur un programme à venir →
  « Programmer l'enregistrement ». Il démarre tout seul à l'heure (2 min avant, 5 min de
  marge à la fin), même appli fermée. Une pastille ● rouge marque le programme.
- **Enregistrement manuel** pour les chaînes sans guide : MENU → « Programmer un
  enregistrement… », jour, heure et durée réglés avec GAUCHE / DROITE.
- **« Enregistrer maintenant »** aussi sur une case « Pas d'information ».
- Liste **« Prévus »** en tête de l'écran Enregistrements (OK pour annuler).
- Au démarrage d'un enregistrement programmé, la lecture en cours est coupée pour lui
  laisser la connexion (abonnement à 1 connexion).
- Chaque utilisateur (« Qui regarde ? ») ne voit que **ses** enregistrements ; un profil
  enfant ne voit plus ceux des autres.

Guide TV :
- **Badge de qualité** SD / HD / FHD / 4K à côté du nom de la chaîne : en contour quand il
  vient du nom, plein une fois la chaîne regardée (qualité réelle).
- **Renommer une chaîne** : MENU → « Renommer » (par utilisateur).
- **Déplacer une chaîne** dans son groupe : MENU → « Déplacer », HAUT / BAS puis OK. Le
  zapping CH+ / CH- suit le nouvel ordre. « Ordre d'origine des chaînes » dans les options
  du groupe pour revenir à l'ordre du serveur.

Lecteur :
- Badge **HDR10 / HLG / Dolby Vision** dans le bandeau (lecteur par défaut).

⚠️ Après cette version, ne pas réinstaller une version plus ancienne par-dessus : la base
de l'appli a changé.

## Nouveautés v0.7.1

Guide TV :
- **GAUCHE recule dans le temps** : après avoir avancé dans la grille, GAUCHE revient en
  arrière par pas de 30 min au lieu de renvoyer aux catégories.
- Sur une chaîne **avec replay**, GAUCHE continue dans le passé (jusqu'à 3 h) : les
  programmes déjà diffusés sont accessibles, avec « Regardez depuis le début ».
- Plus de **faux programmes** sur les créneaux vides et les séparateurs du serveur
  (« NO MATCH », « ##### … ##### »). Faire « Mettre à jour » une fois après l'installation.

Contrôle parental :
- **Réactivé à chaque ouverture** de l'appli : s'il avait été désactivé, il se remet en
  route et redemande le code PIN.

## Nouveautés v0.7.0

Chaînes :
- **Masquer des chaînes** : appui long sur un groupe → « Masquer des chaînes », un
  interrupteur par chaîne (le même écran sert à les réafficher). Ou appui long sur une
  chaîne → « Masquer la chaîne ». Une chaîne masquée disparaît du guide, de la recherche,
  des favoris et du zapping. Propre à chaque utilisateur.
  Tout réafficher : Paramètres → Apparence → « Réafficher les chaînes masquées ».

Lecteur :
- Nouveau réglage **« Langue audio préférée »** (Paramètres → Lecteur) : un film ou une
  série multi-langue démarre dans cette langue. Si elle n'existe pas en audio, ses
  sous-titres sont activés.
- Lecteur VLC : **HDR et HLG** de nouveau actifs (films 4K et chaînes en direct),
  **badges de qualité** affichés aussi en direct, piste surround par défaut reconnue.

Films et séries :
- Rangée **« Pour vous » dans Séries**, d'après les genres regardés et les pouces 👍 / 👎.
- **Affiches manquantes** retrouvées (plusieurs milliers de séries et films).
- Monter ou descendre dans les catégories ne saute plus dans les affiches après être
  revenu d'une fiche.

Sauvegarde :
- Les **pouces 👍 / 👎** et les **chaînes masquées** font partie de la sauvegarde.

## Nouveautés v0.6.0

Plusieurs utilisateurs sur le même serveur, façon Netflix :
- Écran **« Qui regarde ? »** au lancement (dès 2 utilisateurs).
- Chacun a **ses favoris, son historique, « Continuer à regarder », ses pouces
  (donc « Pour vous »), ses chaînes récentes et ses recherches**. Le catalogue reste commun.
- **Pastille** de l'utilisateur dans le menu de gauche : OK pour changer, ajouter,
  renommer ou supprimer un utilisateur.
- Les favoris et l'historique d'avant deviennent ceux du premier utilisateur.

Profil enfant :
- Groupes +18 et bloqués **toujours masqués**, aucun déverrouillage, VOSTFR masqués.
- **PIN enfant** (distinct du code PIN des catégories) pour quitter le profil ou gérer
  les utilisateurs. Paramètres sous code.

Films et séries :
- Nouveau réglage **« Masquer les VOSTFR »** (Paramètres → Apparence), activé par défaut :
  les films/séries en VO sous-titrée rangés dans les catégories FR disparaissent.

## Nouveautés v0.5.0

Paramètres façon TiviMate :
- **Plusieurs sources EPG**, reconnues aussi par le nom de la chaîne : guide plus complet.
- **Fréquence d'images automatique** (l'écran se cale sur la vidéo, 25 i/s → 50 Hz).
- **Décodeurs vidéo et audio** réglables séparément, avec repli automatique
  matériel ↔ logiciel si l'un plante. Piste audio surround choisie par défaut.
- **Couleurs du thème** et **transparence** de l'interface.
- Plafond de résolution jusqu'à la **4K**, tri des chaînes, « Retour → programmes en cours ».
- **Replay** : durée et décalage de l'heure de début par profil.
- **Sauvegarde** des réglages vers un partage réseau (SMB).

Films et séries :
- **Pouces 👍 / 👎** sur les fiches, pris en compte par « Pour vous ».
- **Appui long sur un groupe** : bloquer, masquer, gérer les groupes (comme dans le guide).

Contrôle parental :
- Les **groupes bloqués disparaissent** des listes (et leurs chaînes de « Toutes » et
  « Favoris ») tant que le code n'est pas saisi. Menu d'un groupe →
  « Afficher les groupes bloqués » + code PIN pour les faire revenir.
- Après le bon code, on reste sur la catégorie débloquée (il fallait le retaper sans fin).
- L'aperçu ne relance plus une chaîne bloquée et se coupe quand son groupe se reverrouille.
- L'appui long sur un groupe ne le bloque plus par erreur.

Lecteur :
- **Pause quand on quitte l'appli** (Accueil, Source → TV…) : plus de son en fond.
  Reprise au retour, au direct pour les chaînes.
- Suppression de l'incrustation (PIP), inutile sur TV.
- Enregistrements : lecture des fichiers avec espaces, suppression par appui long.

## Nouveautés v0.4.0

Guide TV :
- **Un seul appui OK** lance la chaîne dans l'aperçu (il en fallait deux), **avec le son**.
  L'aperçu se met en pause quand on quitte l'appli.
- La grille reste calée sur l'heure en cours quand on monte ou descend dans les chaînes.
- Nouveau groupe **« Chaînes récentes »**.
- Touche **MENU** (ou OK maintenu) sur un groupe : bloquer, masquer, gérer les groupes.

Contrôle parental façon TiviMate :
- Code PIN à la **roulette** (HAUT/BAS pour chaque chiffre, OK pour valider) ou au clavier.
- Changer le code PIN, durée avant de redemander le code (par défaut : toujours demander),
  code PIN exigé pour les Paramètres, les listes de lecture, l'EPG, les options de chaîne
  et de groupe.
- Le contenu +18 n'apparaît plus dans l'Historique ni dans les chaînes récentes.

Paramètres, beaucoup plus complets :
- **Lecteur** : pas de la barre de progression et des boutons avance/retour, délai
  d'affichage des panneaux, horloge permanente, résolution réelle ou « FHD ».
- **Apparence** : aperçu, noms de chaînes, titres sur 2 lignes, progression des
  programmes, trait de l'heure actuelle, tri des groupes, cache des logos.
- **Listes de lecture** : mise à jour automatique (12 h à 1 semaine) ou au démarrage.
- **Télécommande** : touches de couleur réglables (rouge = Favoris, bleue = Paramètres),
  restaurer les réglages par défaut.
- **Avancés** : historique des recherches, chaînes favorites d'abord, rappels
  (délai, ouverture directe de la chaîne).
- **Décalage audio** dans le menu Pistes du lecteur.

Films et séries :
- « Pour vous » tient compte des genres regardés et de la note.
- Épisode suivant / précédent dans le lecteur, badges de résolution et de son, horloge.

## Nouveautés v0.3.0

Nouvelle interface TV inspirée de TiviMate :

- **Guide TV** refait : catégories, aperçu et grille des programmes sur un seul écran,
  menu contextuel (appui long OK) avec replay, favoris, recherche.
- **Films et Séries** : grille d'affiches avec note, fiche du titre en haut de l'écran,
  icônes Recherche et Tri, option « Tous » regroupé en rangées par catégorie.
  L'appli rouvre sur la dernière catégorie visitée.
- **Fiches film et série** plein écran : Regarder / Reprendre, bande-annonce YouTube
  (RETOUR revient sur la fiche), **ouvrir dans un lecteur externe** (VLC, MX Player…),
  saisons et épisodes.
- **Paramètres** dans un panneau à droite, par-dessus l'écran, rangés comme TiviMate.
- Base de données allégée au lancement et guide plus rapide à charger.

## Nouveautés v0.2.5

- Messages d'erreur clairs au lieu de codes bruts : « Serveur injoignable »,
  « Le serveur ne répond pas », « Accès refusé : identifiants ou abonnement expiré »…
- Abonnement expiré : l'app affiche **« Abonnement expiré le … »** avec la date,
  dès la connexion et lors des mises à jour.
- « Mettre à jour » indique la cause d'un échec, ex. « chaînes (délai dépassé) ».
- Écran Profils : un serveur en panne n'y bloque plus l'affichage (10 s maximum).

## Nouveautés v0.2.4

- Logo **BREIZH IPTV** au démarrage.
- Erreur **504** (serveur surchargé) : l'app réessaie toute seule 2 fois en quelques
  secondes avant d'afficher l'erreur.
- Écran Profils plus rapide : l'état d'abonnement est gardé 15 min au lieu d'être
  redemandé à chaque ouverture.

## Nouveautés v0.2.3

- L'app s'appelle désormais **BREIZH IPTV** (bandeau TV aux couleurs du Gwenn-ha-du).
  Mise à jour par-dessus l'ancienne version, sans perte de données.
- Films et Séries : la rangée **Historique** (ex-« Continuer » dans Séries) se nettoie
  à la télécommande :
  - rester appuyé sur **OK** sur une affiche → la retirer de l'historique ;
  - rester appuyé sur **OK** sur le libellé « Historique » → tout effacer.

## Nouveautés v0.2.2

- Films et Séries : en **restant appuyé** sur DROITE/GAUCHE, les affiches
  défilent toutes seules (et accélèrent si on garde la touche enfoncée).
- Recherche : les catégories masquées n'apparaissent plus dans les résultats,
  et l'écran s'ouvre sur les onglets Chaînes / Films / Séries (HAUT pour écrire).
- Diagnostics réseau : nouveau **test de débit** (serveur IPTV vs ligne internet)
  et écran TV sur deux colonnes, entièrement visible.

## Nouveautés v0.2.1

- Les listes ne repartent plus au début : en revenant d'un film, d'une série ou
  d'une chaîne, on retrouve sa place **et** la vignette d'où l'on vient.
- Écran Profils : formulaire navigable à la télécommande (HAUT/BAS entre les
  champs, sans passer par le clavier), état d'abonnement lisible et bouton
  « Activer » de nouveau visible sur un profil inactif.

## Notes

- Signé clé debug — distribution privée uniquement, pas de Play Store.
  Une mise à jour s'installe par-dessus sans perte de données.
- Version : 0.8.1 (versionCode 15).
