# 🔥 Renascor — Défis sportifs de 30 jours

**Renascor** est une application web progressive (PWA) pour se mettre au sport chez soi, sans matériel ou avec le tien (haltères, corde à sauter, tapis de course, vélo d'appartement). Choisis un défi de 30 jours ou combine-en plusieurs dans un programme fait pour ton objectif, suis la séance du jour guidée par la minuterie, et regarde tes jours se cocher un à un. Quelques minutes par jour suffisent. Disponible en 9 langues. Sans compte, sans publicité, sans abonnement : tes données restent sur ton téléphone.

🔗 **Accéder à l'app** : [https://renascor.vercel.app](https://renascor.vercel.app)

---

## 👀 Aperçu de l'app

<table>
  <tr>
    <td align="center"><img src="screenshots/1-defis.png" alt="Écran Défis : la séance du jour du programme en grand avec le bouton Continuer, puis Mes séances et les défis seuls en liste, et la barre du bas en verre" width="240"><br><b>Les défis</b></td>
    <td align="center"><img src="screenshots/2-grille-30-jours.png" alt="Grille des 30 jours du défi Abdos : jours faits en vert, jours de repos avec une lune, jour du moment entouré" width="240"><br><b>Les 30 jours</b></td>
    <td align="center"><img src="screenshots/3-seance-du-jour.png" alt="Aperçu de la séance du jour : liste des exercices avec leur durée ou leur nombre de répétitions" width="240"><br><b>La séance du jour</b></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/4-minuterie.png" alt="Séance en cours : démonstration de l'exercice, minuterie ronde, boutons pause, précédent et suivant" width="240"><br><b>La minuterie</b></td>
    <td align="center"><img src="screenshots/5-progression.png" alt="Écran Progression : jours d'affilée, nombre de séances, minutes et calendrier du mois" width="240"><br><b>La progression</b></td>
    <td align="center"><img src="screenshots/6-poids.png" alt="Suivi du poids : dernier poids en grand, évolution, courbe et bouton Noter mon poids" width="240"><br><b>Le poids</b></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/7-programme.png" alt="Mon programme : légende des couleurs, défi prioritaire et planning de 30 jours où chaque jour a la couleur et l'initiale de son défi" width="240"><br><b>Mon programme</b></td>
    <td align="center"><img src="screenshots/8-creer-programme.png" alt="Création du programme : choix du défi prioritaire et semaine type en couleurs" width="240"><br><b>Créer son programme</b></td>
    <td align="center"><img src="screenshots/9-regles.png" alt="Carte Mes règles : prochaines règles dans combien de jours, frise du cycle avec la période fertile et l'ovulation, bouton Début de mes règles, effet des règles sur le poids" width="240"><br><b>Mes règles</b></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/10-naissance.png" alt="Panneau Mes infos : date de naissance choisie en faisant défiler 3 colonnes (jour, mois, année), sexe et taille" width="240"><br><b>Date de naissance</b></td>
    <td align="center"><img src="screenshots/11-imc.png" alt="Carte Mon IMC : valeur en grand, règle en dégradé avec une bulle sur la valeur, et légende des zones de l'insuffisance pondérale à l'obésité morbide" width="240"><br><b>L'IMC</b></td>
    <td></td>
  </tr>
</table>

*Captures réalisées avec des données d'exemple.*

---

## 📱 Les 4 onglets

On passe de l'un à l'autre avec la barre du bas : 4 icônes sur une pilule en verre qui flotte au-dessus de la page (l'icône de la page ouverte est pleine). Le titre de chaque onglet reste en haut quand on fait défiler, dans un rectangle du même verre ; les panneaux qui montent du bas sont du même verre, et un curseur dans Paramètres règle la transparence des trois. Paramètres est rangé en listes : on touche une ligne pour la changer dans un panneau qui monte du bas.

| Onglet | Description |
|---|---|
| 🔥 **Défis** | **J'ai mal à…** tout en haut (les exercices qui forcent sur la zone sont remplacés par une version douce), **Mon programme** (plusieurs défis dans un même planning en couleurs), tes séances perso, puis les 9 défis seuls (Perte de poids, Musculation, Prise de masse, Abdos, Fessiers, Corps entier, Jambes, Bras, Dos), chacun en 3 niveaux. Grille des 30 jours avec les jours faits, les jours de repos et le jour à faire. |
| 📊 **Progrès** | Jours d'affilée, nombre de séances, minutes et calories estimées, calendrier du mois avec un point de couleur par défi (touche un jour pour voir ses séances, son poids et le total de la semaine, ou supprimer une séance), suivi du poids avec sa courbe et ton IMC, et pour les femmes la carte **Mes règles** (début et fin, prochaines règles, ovulation, effet sur le poids). |
| 🥗 **Nutrition** | Tes calories du jour selon ton objectif et le rythme choisi (perdre, garder ou prendre du poids), ta journée (assis, debout, physique) et les calories de tes séances ; tes repas (matin, midi, soir, collation) avec protéines, glucides et lipides, à choisir dans une liste de plus de 3 000 aliments. |
| ⚙️ **Paramètres** | **Mes infos** (date de naissance choisie en faisant défiler jour, mois, année ; sexe ; taille), **Ma séance** (ton objectif, ton matériel, le nombre de séries, la durée du repos, la voix du coach : femme, homme ou voix du téléphone, les bips), le rappel dans ton agenda (jours de sport seulement, jusqu'à la fin du défi), puis l'apparence : thème (auto, clair ou sombre), style complet de l'app choisi sur des mini-images (Énergique, Nuit OLED, Bauhaus, Bien-être lavande, Miami : couleurs, police et formes), transparence du verre de la barre du bas, du titre et des panneaux (curseur), langue, **rapport PDF** (période et blocs au choix), sauvegarde et restauration de tes données, numéro de version tout en bas. |

---

## ✨ Fonctionnalités principales

- 🌍 **9 langues** : allemand, anglais, espagnol, français, italien, néerlandais, polonais, portugais, turc (choisie au premier lancement, modifiable dans Paramètres)
- 🏋️ **9 défis de 30 jours** : Perte de poids, Musculation, Prise de masse, Abdos, Fessiers, Corps entier, Jambes, Bras, Dos, chacun en niveau débutant, intermédiaire ou avancé
- 🗓️ **Mon programme** : combine 2 ou 3 défis ; l'appli construit un planning de 30 jours d'après ton objectif et donne le plus de jours au défi qui compte le plus pour toi. Chaque défi a sa couleur et son initiale sur le calendrier
- 📆 **De 2 à 6 jours de sport par semaine** au choix : l'appli te dit si c'est peu, idéal ou beaucoup pour ton objectif, et pourquoi
- 🏠 **Ton matériel compte** : avec des haltères, une corde à sauter, un tapis de course ou un vélo d'appartement, les exercices s'adaptent (et tu peux toujours revenir à la version sans matériel)
- 🩹 **J'ai mal à…** : genou, dos, épaule, poignet, cheville ou nuque ? Les exercices et les étirements qui forcent dessus sont remplacés tout seuls par une version douce (10 exercices doux en plus), et tu peux toujours revenir à l'exercice prévu
- 🥗 **Ma nutrition** : combien manger par jour pour ton objectif, et tes repas notés en quelques touchers grâce à une liste de plus de 3 000 aliments (calories, protéines, glucides, lipides)
- ✍️ **Mes séances** : crée ta propre séance en choisissant tes exercices, ton ordre et ton niveau
- 🎯 **Objectif modifiable** à tout moment : le défi prioritaire et la suite du planning s'adaptent, les jours déjà faits restent
- 📈 **Difficulté qui monte en douceur** jour après jour, avec un jour de repos tous les 4 jours
- 🔄 **Changer de niveau sans perdre ses jours** : tu gardes ta progression
- 🔁 **Séries** : 1 à 5 par exercice, au choix, avec un repos entre chaque ; l'appli te propose d'en ajouter ou d'en retirer selon tes réponses
- ⏱️ **Séance guidée** : décompte « Prêt ? », minuterie ou compteur de répétitions, repos avec l'exercice suivant, pause, précédent, suivant
- ➕ **+20 s de repos** quand tu en as besoin, et durée du repos réglable
- 🔁 **Remplacer un exercice** par une variante plus facile ou plus dure
- 🧘 **Étirements** à la fin de chaque séance
- 🙂 **« C'était comment ? »** après la séance : la suite s'adapte si c'était trop facile ou trop dur
- 🔊 **Voix et bips** pour suivre la séance sans regarder l'écran (activables dans Sport)
- 💡 **L'écran reste allumé** pendant la séance
- ▶️ **Reprendre une séance coupée** (appel, appli fermée) là où tu t'étais arrêté
- 📅 **Rappel** ajouté à l'agenda de ton téléphone, à l'heure de ton choix, chaque jour de sport jusqu'à la fin du défi (pas les jours de repos), avec le lien pour ouvrir l'app
- 📸 **Partage ta réussite** : une image « Jour 12/30 » avec tes stats, prête pour WhatsApp, Instagram ou TikTok
- 🗓️ **Calendrier et série** de jours d'affilée pour garder la motivation
- ⚖️ **Suivi du poids et IMC** : note ton poids quand tu veux, regarde ta courbe évoluer et ton IMC se mettre à jour
- 🌗 **Thème clair ou sombre** au choix, ou automatique comme ton téléphone
- 📄 **Rapport PDF** : choisis la période (cette semaine, ce mois, le mois dernier, depuis le début ou des dates au choix) et ce que tu y mets (résumé, programme et défis, calendrier, détail des séances, poids et IMC, nutrition, règles, infos) ; le PDF est fabriqué sur le téléphone, dans les 9 langues
- 💾 **Sauvegarde et restauration** des données dans un fichier
- 🎬 **Écran de démarrage animé** aux couleurs du logo, à chaque ouverture : une étincelle devient un anneau qui compte jusqu'à 30, éclate en lumière, puis le logo apparaît (un toucher pour le passer)
- ✈️ **Fonctionne hors connexion** une fois installée

---

## 🗓️ Historique des versions

| Version | Date | Nouveautés |
|---|---|---|
| **1.22** | 27 déc. 2026 | **Séries** : de 1 à 5 séries par exercice (3 au départ), à régler dans Paramètres → Ma séance ; « 3 × 10 » et durée recalculée avant la séance, un rond par série pendant l'exercice, repos entre les séries ; après 2 « Trop facile » ou 2 « Trop dur » de suite, l'appli propose une série de plus ou de moins |
| 1.21.4 | 27 déc. 2026 | Rapport PDF corrigé : « Détail des séances » ne bloque plus la création quand un jour de repos a été validé, et les repos ne comptent plus comme des séances |
| 1.21.3 | 26 déc. 2026 | Noms des aliments aussi en polonais : les 9 langues sont complètes |
| 1.21.2 | 26 déc. 2026 | Noms des aliments aussi en néerlandais (il ne reste que le polonais) |
| 1.21.1 | 26 déc. 2026 | La règle de l'IMC est aussi dans le rapport PDF, sous la courbe du poids |
| **1.21** | 26 déc. 2026 | **Règle de l'IMC** dans Progrès, validée sur maquette : bande en dégradé, bulle sur ta valeur et légende des zones, avec « Obésité morbide » à partir de 40 ; dans les 9 langues |
| **1.20** | 17 déc. 2026 | **Rapport PDF** dans Paramètres → Mes données, validé sur maquette : période au choix et 8 blocs à cocher (retenus pour la prochaine fois) ; fabriqué sur le téléphone, sans serveur, dans les 9 langues |
| 1.19.1 | 17 déc. 2026 | Dans Paramètres → Ma séance, les bips passent avant la voix du coach |
| **1.19** | 17 déc. 2026 | Onglets rangés, validé sur maquette : 4 onglets au lieu de 5 (Défis, Progrès, Nutrition, Paramètres) ; Sport et Réglages réunis dans **Paramètres** (Mes infos, Ma séance, rappel, apparence, données) ; « J'ai mal à… » monte en haut de Défis |
| 1.18.2 | 17 déc. 2026 | Le cercle à cocher des poids est bien rond (il était en ovale) et se colore quand tu le coches |
| 1.18.1 | 17 déc. 2026 | Noms des aliments aussi en allemand, espagnol, italien et portugais (néerlandais et polonais arrivent) ; pour effacer un aliment, un poids, une séance ou des règles : bouton « Sélectionner », tu coches, puis « Supprimer » (fini les petites croix) |
| **1.18** | 16 déc. 2026 | Nouvel onglet **Nutrition** : calories du jour selon ton objectif et ton rythme, repas de la journée avec protéines, glucides et lipides, plus de 3 000 aliments (noms en français, anglais et turc ; les autres langues arrivent, en attendant les noms sont en anglais) |
| 1.17 | 15 déc. 2026 | « J'ai mal à… » : coche où tu as mal (dans le questionnaire ou dans Sport), les exercices et étirements qui forcent dessus sont remplacés par une version douce ; 10 nouveaux exercices doux, avec leur dessin et la voix du coach |
| 1.16.4 | 12 déc. 2026 | Rappel d'agenda : seulement les jours de sport (pas les jours de repos), et il s'arrête tout seul à la fin du défi |
| 1.16.3 | 12 déc. 2026 | Vraie voix de femme pour le coach en turc (avant, c'était la voix d'homme pour les deux) ; langues rangées par ordre alphabétique |
| 1.16.2 | 12 déc. 2026 | Les panneaux qui montent du bas sont aussi en verre, réglés par le même curseur de transparence que la barre et le titre |
| 1.16.1 | 12 déc. 2026 | Le titre des 4 onglets reste en haut quand on fait défiler, dans un rectangle en verre réglé par le même curseur que la barre du bas ; curseur « Transparence » avec « Opaque » et « Transparent » aux deux bouts |
| **1.16** | 12 déc. 2026 | Curseur « Transparence de la barre » dans Réglages → Apparence (de 10 à 90 %, la barre du bas change en direct), validé sur maquette |
| 1.15.2 | 12 déc. 2026 | Style Nuit OLED : néon bleu des titres plus marqué |
| 1.15.1 | 12 déc. 2026 | Style Nuit OLED : les grands titres brillent en néon bleu (comme le néon rose du style Miami) |
| **1.15** | 12 déc. 2026 | Nouvel écran de démarrage, choisi sur maquette : une étincelle devient un anneau qui compte jusqu'à 30, éclate en lumière orange, le coureur sort de la lumière, puis l'écran se lève comme un rideau sur l'appli |
| 1.14.2 | 12 déc. 2026 | Sur iPhone aussi, les panneaux du bas redescendent en glissant au lieu de disparaître d'un coup |
| 1.14.1 | 12 déc. 2026 | Les panneaux du bas montent en glissant à l'ouverture et redescendent en glissant à la fermeture |
| **1.14** | 12 déc. 2026 | Nouvelle présentation, plus épurée : barre du bas en pilule de verre avec des icônes seules, séance du jour en grand sur l'accueil, listes groupées dans Sport et Réglages (on touche une ligne pour la changer), choix du style sur des mini-images ; Mes règles : « prochaines règles dans X jours » et frise du cycle avec la période fertile |
| 1.13.3 | 22 nov. 2026 | Captures refaites (dont la date de naissance en colonnes) ; texte « Mes infos » mis à jour |
| 1.13.2 | 22 nov. 2026 | Les téléphones rechargent les voix corrigées au lieu de garder les anciennes en mémoire |
| 1.13.1 | 22 nov. 2026 | Voix du coach corrigées : plus de sons en trop, et les noms d'exercices anglais (Jumping jacks, Squat, Plank…) prononcés comme dans chaque langue |
| **1.13** | 22 nov. 2026 | Voix du coach enregistrées, plus naturelles (femme ou homme, 9 langues, marchent hors connexion après la 1re écoute) ; 5 styles complets au choix ; date de naissance en colonnes qui défilent |
| 1.12 | 22 nov. 2026 | Touche un jour du calendrier : séances (durée, calories, ressenti), poids, règles et total de la semaine, avec suppression d'une séance ; jours de règles marqués dans le calendrier ; calories calculées selon ton poids ; note « ce sont des estimations » ; bleu et rouge vifs pour le programme ; jour actuel entouré en noir ou blanc |
| 1.11 | 22 nov. 2026 | Date de naissance au lieu de l'âge ; carte **Mes règles** pour les femmes : début et fin, prochaines règles et ovulation prévues dès la 1re date (28 jours puis ta moyenne), effet sur le poids |
| 1.10 | 18 nov. 2026 | Nouvel onglet **Sport** (objectif, matériel, séance, rappel, mes infos) ; **Réglages** ne garde que les réglages de l'app |
| **1.9** | 18 nov. 2026 | Écran de démarrage animé : le coureur du logo arrive en courant, les lettres de RENASCOR apparaissent une par une (on peut le passer d'un toucher) |
| 1.8.1 | 18 nov. 2026 | Nouveau logo de l'app (icône sur l'écran d'accueil et dans le navigateur) |
| **1.8** | 18 nov. 2026 | Objectif Prise de masse et son défi, question sur ton matériel (6 exercices avec haltères, corde, tapis ou vélo), 2 à 6 jours de sport par semaine avec un conseil selon ton objectif |
| 1.7.1 | 18 nov. 2026 | Rappel : retour à l'agenda à la place de la notification (rien n'est envoyé sur internet), rappel chaque jour sans fin, avec le lien de l'app |
| **1.7** | 18 nov. 2026 | Mes séances (crée ta propre séance), défis Jambes, Bras et Dos, vraie notification de rappel, image de réussite à partager |
| **1.6.2** | 18 nov. 2026 | Nouvelle adresse : renascor.vercel.app (l’ancienne adresse est fermée) |
| **1.6** | 18 nov. 2026 | L’appli s’appelle maintenant **Renascor** |
| **1.5.1** | 14 nov. 2026 | Bloc « Mes infos » dans Réglages pour changer âge, sexe et taille |
| **1.5** | 14 nov. 2026 | Choix de la langue au premier lancement, questionnaire « Et toi ? » (âge, sexe, taille, poids), IMC dans Progression |
| **1.4.1** | 14 nov. 2026 | Corrections : « Arrêter le programme » revient bien aux défis, meilleure lecture par les lecteurs d'écran |
| **1.4** | 14 nov. 2026 | Mon programme (plusieurs défis dans un planning selon ton objectif, code couleur), défis Perte de poids et Musculation, 5 nouveaux exercices, objectif modifiable |
| **1.3** | 14 nov. 2026 | Suivi du poids avec courbe, choix du thème clair ou sombre |
| 1.2.1 | 14 nov. 2026 | Démo de la planche corrigée (avant-bras posés vers l'avant) |
| **1.2** | 14 nov. 2026 | Nouvelles démos animées pour les 22 exercices |
| **1.1** | 14 nov. 2026 | 9 langues (la voix parle aussi la langue choisie), numéro de version dans Réglages |
| **1.0** | 14 nov. 2026 | Première version : 3 défis en 3 niveaux, séance guidée, étirements, variantes, ressenti, rappel quotidien, sauvegarde |

Le numéro de version s'affiche tout en bas de l'onglet **Réglages**.

🥗 Valeurs nutritionnelles : Anses. 2025. Table de composition nutritionnelle des aliments Ciqual (Licence Ouverte). Noms des aliments traduits par Renascor.

---

## 📲 Installation sur mobile

### 🍏 iPhone (Safari)

1. Ouvre [https://renascor.vercel.app](https://renascor.vercel.app) dans **Safari**
2. Appuie sur l'icône **Partage** (le carré avec une flèche vers le haut) 🔗
3. Sélectionne **Sur l'écran d'accueil** ➕
4. Confirme en appuyant sur **Ajouter**

L'application apparaît alors comme une app native sur ton écran d'accueil. 🎉

### 🤖 Android (Chrome)

1. Ouvre [https://renascor.vercel.app](https://renascor.vercel.app) dans **Chrome**
2. Appuie sur le menu **⋮** (les 3 points en haut à droite)
3. Sélectionne **Ajouter à l'écran d'accueil** (ou **Installer l'application**)
4. Confirme l'ajout

L'application s'installe comme une app classique, avec son icône dédiée. 🎉

🔊 Pour entendre la voix et les bips, monte le son du téléphone et, sur iPhone, désactive le mode silencieux.

💾 Pense à faire une sauvegarde de temps en temps (onglet **Réglages**, en bas) : tes données sont perdues si tu désinstalles l'app.
