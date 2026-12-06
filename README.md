# Maison 3D, 21 rue Maria Casarès (Angers)

**Ouvrir la maquette : https://ronanleonardpro-gif.github.io/maison3Dpublic/**

Maquette 3D interactive de la maison du lot B16 (ZAC des Capucins) et de son voisinage. Elle reprend les cotes du dossier de construction et permet de simuler l'ensoleillement, les ombres et des aménagements, directement dans un navigateur.

![Vue d'ensemble de la maquette](docs/img/vue-ensemble.png)

## Utiliser l'outil

La scène se manipule à la souris : **clic gauche** pour tourner, **molette** pour zoomer, **clic droit** pour déplacer. Toutes les commandes sont dans le panneau de gauche. Sur téléphone, le bouton « Options » ouvre ce panneau.

### Maquette : extérieur ou intérieur

- **Extérieur** : la maison et son voisinage, avec les cotes extérieures.
- **Intérieur RDC** et **Intérieur R+1** : la maison est coupée à 2,20 m au-dessus du plancher (réglable de 0,80 à 2,45 m). Les murs coupés apparaissent en noir. Chaque pièce porte son nom et sa surface habitable. Portes, débattements, escalier et équipements fixes sont représentés.

![Coupe du rez-de-chaussée](docs/img/coupe-rdc.png)

### Aménager : créer et placer des objets

Pour tester un meuble, un équipement de jardin ou une cuve avant de l'acheter.

1. Choisissez le niveau : **Intérieur RDC**, **Intérieur R+1** ou **Extérieur** pour le jardin. L'objet sera posé à ce niveau.
2. Dans **Nouvel objet**, partez d'un modèle de la **bibliothèque** (lit, canapé, table, chaises, fauteuil, tabouret de bar, armoire, salon de jardin, trampoline, cuves…) ou saisissez nom, forme, dimensions en cm, hauteur de pose et couleur.
3. Cliquez sur **Ajouter**. L'objet est posé au premier emplacement libre près du centre de la pièce de vie, de la chambre gauche (R+1) ou du jardin.
4. **Déplacer** : cliquez l'objet dans la scène et faites-le glisser ; la caméra ne bouge pas pendant le glisser. Il s'aimante aux murs à moins de 6 cm. Pour un réglage fin, utilisez les **flèches du clavier** (5 cm par appui, 1 cm avec Maj) ou les flèches du panneau de l'objet sélectionné (pas de 1 à 50 cm). Les flèches suivent le sens de l'écran.
5. **Tourner et retirer** : **R** et **Maj+R** tournent l'objet de 15°, le curseur du panneau règle la rotation par pas de 5°. **Suppr** retire l'objet.

![Placement d'une table au rez-de-chaussée, avec cotes et contrôle de passage](docs/img/amenager.png)

Pendant le placement :

- **Cotes en direct** : des traits orange donnent l'espace libre devant chaque face de l'objet sélectionné, jusqu'au mur, à l'équipement ou à l'objet le plus proche.
- **Contrôles** : le contour au sol de l'objet passe en **rouge** en cas de chevauchement (mur, cloison, équipement fixe, autre objet, maison). Il passe en **orange** en cas d'empiètement sur le débattement d'une porte, de passage plus étroit que le seuil choisi (90 cm par défaut) ou de débordement hors de la parcelle. Le détail s'affiche sous l'objet sélectionné.
- **Ombres** : les objets portent ombre et comptent dans l'exposition et les ombres heure par heure (parasol, trampoline, potager…).

**Depuis une fiche produit (Leroy Merlin ou autre).** Collez le lien de la fiche et le texte de son bloc « Caractéristiques », puis cliquez sur **Lire la fiche et préremplir**. L'outil repère longueur, largeur ou profondeur, hauteur, diamètre et couleur (en cm, mm ou m), et tire le nom du lien. Les valeurs sont à vérifier avant d'ajouter. La page ne lit pas le site marchand elle-même : seul le texte collé est analysé. Le lien reste attaché à l'objet (bouton **Voir la fiche**).

**Scénarios.** Chaque aménagement est un scénario nommé : **Nouveau**, **Dupliquer**, **Renommer**, **Supprimer**. Les scénarios sont gardés dans le navigateur. **Exporter** produit un fichier `.json` à conserver ou à transmettre ; **Importer** le recharge sur un autre poste.

### Mesurer

1. Cliquez sur **Activer**.
2. Cliquez deux points sur une surface : sol, mur, toiture ou terrain.
3. La distance s'affiche dans la scène. Le panneau donne aussi ses parts horizontale (h) et verticale (v).
4. Pour corriger une mesure, faites glisser l'un de ses points ; le curseur devient une main au survol.

**Effacer** supprime toutes les mesures.

### Vues des pièces

Un clic suffit pour se placer au-dessus d'une pièce, au bon niveau, en vue plongeante :

| Rez-de-chaussée | Étage | Extérieur |
| --- | --- | --- |
| Pièce de vie, Cuisine, Chambre RDC, Entrée et cellier | Chambre gauche, Chambre droite, Bureau, Salle de bains | Terrasse, Jardin |

**Mes vues** : cadrez la scène à la souris, donnez un nom puis **Enregistrer**. La vue (cadrage et niveau) se rappelle d'un clic et se retire avec **Retirer**. Les vues sont gardées dans le navigateur.

### Vues générales

Cinq cadrages prédéfinis : vue d'ensemble, façade sur rue, côté droit (rue Jean-Claude Brialy), aérienne (nord en haut) et arrière (jardin). Choisir une vue repasse en mode extérieur.

### Soleil à Angers

- **Date** et **heure légale** : le soleil, les ombres et la course du jour se mettent à jour. Les heures d'été et d'hiver sont prises en compte.
- **Préréglages** : aujourd'hui, équinoxe, solstices d'été et d'hiver.
- **Animer la journée** : fait défiler la journée du lever au coucher, par pas de 15 minutes.
- La course du soleil porte des repères à chaque heure pleine. La boussole indique le nord vrai.

### Exposition au soleil

**Calculer pour cette date** donne, pour chaque façade, les deux versants de toit et la terrasse :

- les heures de soleil direct ;
- la plage horaire d'ensoleillement ;
- une carte au sol des heures de soleil sur toute la parcelle, par carrés de 1 m.

Le calcul tient compte des ombres de la maison, des voisins, des arbres, des clôtures, de l'abri et de la voile.

### Ombres au fil de l'année

- **Mois** : chaque bouton place la date au 21 du mois.
- **Tracer les ombres heure par heure** : dessine au sol la limite de l'ombre portée à chaque heure pleine, du bleu (matin) à l'orange (soir). L'heure réglée sur le curseur ressort. Le tracé se met à jour quand on change de mois.
- **Comparer l'ensoleillement des 12 mois** : heures moyennes de soleil du jardin et de la terrasse pour chaque mois. Un clic sur un mois affiche sa carte au sol, avec la même échelle de 0 à 12 h pour tous les mois.

![Ombres heure par heure le 21 décembre](docs/img/ombres-decembre.png)

### Voile d'ombrage

**Dépliée**, **Repliée** ou réglage fin du déploiement. Son ombre est prise en compte en direct et dans les calculs d'exposition.

### Calques

Affichent ou masquent les cotes extérieures et intérieures, les annexes, les maisons mitoyennes, le bâti environnant, les clôtures, la végétation, les limites de parcelles, la course du soleil et les étiquettes. Un calque masqué ne compte plus dans les calculs d'exposition : c'est un moyen simple de mesurer l'effet d'un arbre ou d'une clôture.

### Exemples de simulations

| Question | Réglages |
| --- | --- |
| La voile protège-t-elle la terrasse en été ? | 21 juin, 16 h ; comparer Dépliée et Repliée, puis Calculer pour cette date |
| Le soleil entre-t-il dans la pièce de vie en hiver ? | Intérieur RDC, 21 décembre, Animer la journée |
| Où placer un potager ? | Comparer l'ensoleillement des 12 mois, puis cliquer avril à septembre |
| Un meuble passe-t-il entre deux murs ? | Intérieur RDC ou R+1, Aménager : créer l'objet, le glisser, lire les cotes orange |
| Où mettre un trampoline sans gêner ? | Extérieur, bibliothèque « Trampoline », le glisser, puis Comparer l'ensoleillement des 12 mois |

## Fiabilité des résultats

- **Maison** : implantation, volumes, ouvertures et cloisons viennent du dossier de construction de 2017, lu à environ 5 cm près. Le bâti réel peut différer du projet.
- **Voisinage** : bâti voisin, voies et arbres sont tracés sur vue aérienne, à 1 ou 2 m près, avec des hauteurs estimées. Leurs ombres sont indicatives.
- **Terrain** : un seul plan incliné passant par 4 cotes du plan de masse.
- **Ensoleillement** : soleil direct seulement, sans nuages ni lumière diffuse. Ce n'est pas une étude thermique.

La liste détaillée des hypothèses à vérifier se trouve en bas du panneau et dans la [note méthodologique](#limites-points-à-vérifier-et-évolutions).

## Note méthodologique

Cette note explique comment la maquette est construite (back office), comment elle s'utilise (front office), ce qui a été contrôlé et ce qui reste à vérifier. Le détail technique, formules comprises, est tenu dans la documentation technique du dépôt source.

### Objet et périmètre

La maquette est une page web 3D de la maison du lot B16 (parcelle AS 314, ZAC des Capucins, Angers) et de son environnement immédiat. Elle sert à trois usages : visualiser la maison et le quartier, simuler l'ensoleillement et les ombres à n'importe quelle date, et tester des aménagements à partir des cotes du dossier de construction.

- **Périmètre géographique :** environ 120 m autour de la parcelle, avec les lots voisins B17 à B19, les rues Maria Casarès et Jean-Claude Brialy et les allées Michel Galabru et Serge Reggiani.
- **Périmètre bâti :** enveloppe de la maison, intérieur des deux niveaux (cloisons, portes, escalier, équipements fixes), annexes du jardin (abri, terrasse, voile d'ombrage, clôtures, descentes d'eaux pluviales).
- **Aménagement :** objets ajoutés par l'utilisateur, représentés par des formes simples aux dimensions réelles (pavé, table sur pieds, chaise, cylindre).
- **Hors périmètre :** réseaux enterrés, relevé topographique, calcul thermique réglementaire, modèles 3D détaillés du mobilier.

### Données sources

La géométrie repose d'abord sur deux pièces cotées, complétées par une vue aérienne et des photos pour ce que les plans ne montrent pas.

| Source | Contenu utilisé | Précision retenue |
| --- | --- | --- |
| Plan du terrain du lot B16 (LIGÉIS, décembre 2016) | Sommets de la parcelle en coordonnées Lambert CC47, surfaces, lots voisins B17 et B18 | Centimétrique pour B16 (256,05 m² recalculés pour 256 m² au plan) |
| Dossier de construction (août 2017) : plan de masse, façades, plans RDC et R+1 au 1/50, coupes AA et BB | Implantation, volumes, niveaux NGF, ouvertures, cloisons, escalier, surfaces habitables | Environ 5 cm à la lecture du 1/50 |
| Vue aérienne verticale | Bâti voisin, voies, arbres, terrasse, voile d'ombrage | 1 à 2 m |
| Photos de la rue et du jardin | Teintes, volets, clôtures, abri de jardin, descentes d'eaux pluviales | Indicative, sans cote |
| Relevés du propriétaire (décembre 2026) | Terrasse 6,00 x 4,00 m, renfoncement de l'entrée 1,20 x 0,60 m, séparateur bois de 1,70 m | Cotes données, priment sur les plans pour ces éléments |

En cas de désaccord, l'ordre de priorité est : coupes, puis plans, puis façades, puis photos. Les photos priment pour l'état réel (couleurs, annexes ajoutées après 2017). Les pièces sources ne sont pas publiées.

### Back office : construction des données et du modèle

Toute la géométrie est exprimée dans le repère officiel des plans, ce qui permet de superposer sans retouche la parcelle, la maison, les voisins et le soleil.

```mermaid
flowchart LR
  A[Plan de lot 2016] --> P[Préparation du site<br/>calage, tracés, CC47]
  C[Vue aérienne et photos] --> P
  P --> J[site.json]
  B[Dossier 2017<br/>plans, coupes, façades] --> H[Modèle de la maison<br/>enveloppe, intérieur, cotes]
  J --> W[Page web 3D]
  H --> W
```

**Repères et géoréférencement**

- **Repère plan :** RGF93, projection conique conforme CC47 (EPSG:3947), celle du plan de lot. L'origine de la scène est le sommet 410 de la parcelle. Axes : x vers l'est, y vers le haut, z vers le sud.
- **Altitude :** zéro de la scène = sol fini du RDC, soit 42,59 NGF d'après le plan de masse.
- **Nord vrai :** en ce point, le nord de la grille CC47 est décalé de 2,603° vers l'ouest du nord vrai (convergence des méridiens). La boussole et le soleil appliquent cette correction.
- **Coordonnées géographiques :** 47,489° N et 0,559° O, obtenues par conversion CC47 vers WGS84.

**De la donnée à la géométrie**

1. **Parcelle :** les 7 sommets du lot B16 sont repris tels quels du plan de lot ; les lots B17 et B18 sont relevés sur le même plan au 1/250.
2. **Implantation de la maison :** l'axe de la maison est parallèle à la limite est (mur en limite), le mur arrière à 7,42 m du fond de parcelle. Le pignon sur rue regarde le nord-nord-est, à environ 30° du nord vrai.
3. **Vue aérienne :** l'image verticale est calée sur le pignon de la maison (environ 8,95 pixels par mètre). Le bâti voisin, les voies et les arbres y sont tracés, puis convertis en coordonnées CC47.
4. **Terrain :** un plan incliné unique passe par les 4 cotes du terrain naturel du plan de masse (pente d'environ 4 % vers la rue).
5. **Enveloppe :** chaque façade est une face extérieure et une face intérieure percées aux baies, avec tableaux, dormants et vitrages. Les murs font 36 cm en long pan et 32 cm en pignon.
6. **Intérieur :** cloisons de 7 cm, portes, escalier à 16 marches et équipements fixes sont implantés d'après les plans au 1/50 ; les hauteurs viennent des coupes AA et BB. Murs, portes et équipements servent aussi d'obstacles pour les contrôles d'aménagement.
7. **Annexes :** la terrasse mesure 6,00 x 4,00 m (relevé du propriétaire) et couvre toute la largeur de la façade jardin. L'abri de jardin est collé à la clôture et à la haie côté rue Jean-Claude Brialy, et suit l'orientation de la limite, d'environ 11° par rapport à la maison. Les poteaux de la voile d'ombrage sont au sol, juste au-delà du bord de la terrasse. Voile, abri et descentes d'eaux pluviales sont placés d'après les photos et la vue aérienne.
8. **Entrée :** le renfoncement mesure 1,20 m le long de la façade sur 0,60 m de profondeur ; un séparateur en bois de 1,70 m longe la porte d'entrée à droite en entrant, de la façade vers l'escalier, et isole l'entrée de la pièce de vie (relevés du propriétaire).

**Modèle solaire**

- **Position du soleil :** azimut et hauteur sont calculés pour la date et l'heure légale française (passage heure d'été et d'hiver inclus), avec la déclinaison et l'équation du temps. La précision est de l'ordre du degré.
- **Ombres :** une source de lumière directionnelle suit le soleil. Les ombres sont calculées sur toute la maquette, objets d'aménagement compris, même quand la vue intérieure masque la toiture.
- **Exposition :** pour chaque façade, versant de toit et pour la terrasse, des points d'échantillonnage lancent un rayon vers le soleil tous les quarts d'heure. Un point compte comme éclairé si aucun volume ne coupe le rayon : maison, bâti voisin, arbres, clôtures, abri, voile, objets. La carte au sol applique le même principe sur une maille de 1 m et un pas de 30 minutes ; les contours d'ombre heure par heure, sur une grille de 50 cm.

**Chaîne de production**

- **Préparation :** scripts Python (pyproj pour les projections, Pillow pour le calage et le contrôle de l'image aérienne). Ils produisent un fichier unique de données de site (`site.json`), en coordonnées relatives au sommet 410.
- **Application :** React 19, TypeScript et Three.js pour la 3D, Tailwind pour l'interface. L'ensemble est assemblé en une seule page HTML autonome par Parcel. Ce dépôt n'en contient que le résultat, `index.html`, servi par GitHub Pages ; le code source est tenu dans un dépôt séparé.
- **Robustesse :** si la carte graphique du visiteur ne sait pas exécuter le rendu réaliste, la page bascule d'elle-même sur un rendu simplifié, sans ombres portées ni reflets, et l'indique à l'écran.

### Front office : utilisation de la maquette

Le mode d'emploi détaillé est la section [Utiliser l'outil](#utiliser-loutil). En résumé :

| Fonction | Où | Ce qu'elle permet |
| --- | --- | --- |
| Maquette | Extérieur, Intérieur RDC, Intérieur R+1 | Passer de la vue d'ensemble à une coupe horizontale de chaque niveau (2,20 m au-dessus du plancher, réglable de 0,80 à 2,45 m), murs coupés en noir, pièces nommées et surfaces |
| Vues des pièces | 10 boutons, Mes vues | Se placer au-dessus d'une pièce ou de la terrasse en un clic ; enregistrer ses propres cadrages |
| Aménager | Nouvel objet, bibliothèque, fiche produit | Créer des objets aux dimensions réelles, les glisser, les tourner, les contrôler (chevauchements, portes, passages, parcelle), gérer des scénarios |
| Mesurer | Activer, puis deux clics | Distance entre deux points sur toute surface, avec sa part horizontale et verticale ; chaque point se déplace ensuite par glisser |
| Vues générales | Vue d'ensemble, façade sur rue, côté droit, aérienne, arrière | Cadrages préréglés, la vue aérienne étant orientée nord en haut |
| Cotes | Calques « Cotes extérieures » et « Cotes intérieures » | Emprise, niveaux NGF, reculs aux limites, dimensions des pièces et hauteur sous plafond |
| Soleil | Date, heure, préréglages, animation | Position du soleil, course de la journée avec repères horaires, ombres en temps réel, intérieur compris |
| Exposition au soleil | Calculer pour cette date | Heures de soleil direct par façade, versant de toit et terrasse, plage horaire, carte d'ensoleillement du jardin |
| Ombres au fil de l'année | Mois (le 21), ombres heure par heure, comparaison des 12 mois | Contours de l'ombre portée au sol, heures moyennes de soleil du jardin et de la terrasse par mois |
| Voile d'ombrage | Dépliée, repliée, curseur | Effet de la voile sur l'ombre de la terrasse et sur l'exposition de la façade jardin |
| Calques | Annexes, mitoyens, bâti, clôtures, végétation, parcelles, soleil, étiquettes | Isoler ce qui intéresse ; un calque masqué ne compte plus dans les calculs d'exposition |
| Points à vérifier | Bas du panneau | Liste des hypothèses et écarts connus |

Aménagements, scénarios et vues enregistrées sont gardés dans le navigateur de chaque visiteur ; l'export JSON permet de les conserver ou de les transmettre.

### Contrôles réalisés

Les contrôles chiffrés concordent avec les pièces cotées à quelques centimètres près, sauf un écart de 4 cm sur un recul.

| Contrôle | Valeur de référence | Valeur de la maquette |
| --- | --- | --- |
| Surface de la parcelle B16 | 256 m² (plan de lot) | 256,05 m² |
| Recul arrière de la maison, côté rue Jean-Claude Brialy | 4,55 m (plan de masse) | 4,55 m |
| Recul avant, côté rue Jean-Claude Brialy | 2,14 m (plan de masse) | 2,18 m |
| Recul au fond de parcelle | 7,42 m (plan de masse) | 7,42 m |
| Lever et coucher du soleil à Angers, 21 juin | 6 h 05 et 22 h 03 (éphémérides publiées) | Identiques à la minute près |
| Lever et coucher, 21 décembre | 8 h 48 et 17 h 14 | Identiques à la minute près |
| Direction du soleil plein sud vrai | Vecteur décalé de 2,6° dans la grille CC47 | −0,045 est, 0,999 sud |

- **Superposition :** la parcelle, la maison et les lots voisins ont été superposés à la vue aérienne ; les contours coïncident.
- **Rendus de contrôle :** chaque vue (extérieur, coupes RDC et R+1, aérienne, arrière, vues des pièces) a été rendue et comparée aux photos et aux plans, puis corrigée.
- **Aménagement :** 10 tests unitaires (lecture de fiches produit, emprises tournées, recouvrements, contrôles, chaises) et un parcours automatisé avec glisser-déposer réel d'un objet non sélectionné, sans erreur JavaScript.
- **Robustesse graphique :** une défaillance du rendu réaliste a été provoquée volontairement ; la page passe bien en rendu simplifié et la maquette reste complète.
- **Calcul d'exposition :** environ 0,3 seconde pour les façades et la carte du jardin sur un poste courant ; à l'équinoxe, le pignon sur rue n'a le soleil que de 7 h 21 à 9 h 36.

### Limites, points à vérifier et évolutions

La maquette est fiable pour l'implantation, les volumes et le soleil. Les détails relevés sur image et le terrain restent des approximations.

**Points à vérifier sur place**

- [ ] **Hauteurs des fenêtres :** les coupes donnent des allèges à 1,20 m au RDC, environ 20 cm plus haut que la lecture des façades.
- [ ] **Épaisseur des murs :** 36 cm en long pan, déduits des cotes intérieures ; 32 cm en pignon, estimés.
- [ ] **Sens d'ouverture de certaines portes :** cellier et chambre gauche, déduits du dessin au 1/50.
- [ ] **Volets :** le plan prévoit du bois naturel, les photos montrent du graphite.
- [ ] **Élément en toiture côté nord-ouest :** panneau photovoltaïque de 1,7 x 0,93 m au plan, mais l'élément paraît plus grand sur la vue aérienne.
- [ ] **Abri et voile :** dimensions de l'abri (2,00 x 2,40 m) et position des poteaux de la voile estimées sur photos, à environ 30 cm près ; hauteurs d'accroche de la voile supposées (2,95 m au mur, 2,35 m aux poteaux).
- [ ] **Séparateur bois de l'entrée :** longueur (1,70 m) et position (à droite de la porte, entre la porte et l'escalier) relevées ; hauteur (du sol au plafond) supposée.
- [ ] **Clôtures du fond et de la limite est :** supposées identiques à celle du côté nord-ouest.

**Limites de méthode**

- **Dossier de 2017 :** l'intérieur suit le projet ; les modifications faites en chantier ne sont pas connues.
- **Environnement :** bâti voisin, voies et arbres sont tracés sur image (1 à 2 m près), avec des hauteurs estimées. Leur effet sur l'ombre est donc indicatif.
- **Terrain :** un seul plan incliné, sans relevé topographique.
- **Ensoleillement :** soleil direct seulement, sans nuages ni lumière diffuse. Ce n'est pas un calcul d'apports solaires ni une étude thermique.
- **Fiches produit :** la page ne lit pas les sites marchands ; seul le texte collé est analysé, et les valeurs sont à vérifier.

**Évolutions possibles**

- Hauteurs du bâti voisin reprises de la BD TOPO de l'IGN (données ouvertes) pour fiabiliser les masques.
- Relevé des menuiseries et des teintes sur place pour remplacer les hypothèses ci-dessus.
- Partage des aménagements entre plusieurs personnes (stockage en ligne plutôt que dans chaque navigateur).

**Sources**

- Plan du terrain du lot B16, LIGÉIS, décembre 2016, et dossier de construction de la maison, août 2017 (documents du propriétaire).
- [Calendrier solaire d'Angers](https://www.calendriersolaire.com/), éphémérides utilisées pour contrôler les heures de lever et de coucher.

## Licence

Tous droits réservés. Les données décrivent un bien privé ; toute réutilisation demande l'accord du propriétaire.
