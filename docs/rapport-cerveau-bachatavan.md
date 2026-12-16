# Rapport : le « cerveau » BachataVan

Rapport préparé par Claude Code le 08/12/2026 à partir des vraies données de BachataVan (paiements SumUp et Google Sheet « BachataVan Reservation »), lues sans rien modifier. À transmettre tel quel à Claude.

## 1. Le contexte

BachataVan est une petite entreprise de Barcelone. Des vans de 15 places emmènent les danseurs de bachata depuis la **Sagrada Família** jusqu'aux soirées autour de Barcelone, puis les ramènent :
- **ACM City** (Cerdanyola), le jeudi ;
- **Quechimba** (Terrassa), le vendredi et le dimanche ;
- **Manisero / Sala 7PK2** (Sant Quirze), le samedi ;
- des sorties spéciales (La Frasera, Réveillon du 31/12).

Le slogan est « More than a ride. It's a community. ». La communauté WhatsApp compte plus de 300 danseurs.

**Ce qui tourne déjà :**
- un **bot WhatsApp** construit avec **Make** qui répond aux clients, prend les réservations et donne les règles d'entrée de chaque soirée ;
- le **paiement par lien SumUp** et la confirmation automatique ;
- une **carte de fidélité** automatique (5 trajets payés = le 6e offert) ;
- un **Google Sheet** avec les onglets Slots, Bookings, Récap, Semaine, Fidelite et Liste d'attente. Il calcule les places restantes et met à jour la liste publiée dans le groupe WhatsApp ;
- le **site bachatavan.com** (Vercel), qui affiche les départs et les places en direct depuis le Sheet ;
- des **vidéos Instagram** montées avec Claude Code et HyperFrames.

## 2. L'argent : semaine du 30/11 au 06/12/2026

| | Cette semaine | Semaine d'avant |
|---|---|---|
| Encaissé sur SumUp (paiements réussis) | **1 635 €** | 808 € |
| Places réservées | 66 (dont 2 offertes) | — |
| Remplissage moyen | 73 % | — |

**Remplissage par soirée** (onglet Récap du Sheet, 15 places par van) :

| Soirée | Places | Remplissage |
|---|---|---|
| Jeudi · ACM | 11 / 15 | 73 % |
| Vendredi · Quechimba | 21 / 15 | **140 %** (complet, 2e van) |
| Samedi · Manisero (2 départs) | 20 / 30 | 67 % |
| Dimanche · Quechimba (2 départs) | 14 / 30 | **47 %** (le point faible) |

**Trois constats importants :**

1. **Le récap du Sheet sous-estime l'argent.** Il calcule « 15 € × places payées » = **960 €**. Les vrais encaissements SumUp sont de **1 635 €**, parce que le récap ne compte pas :
   - les sorties à un autre prix (La Frasera à 27,50 € la place, Réveillon à 18 €) ;
   - les paiements de plusieurs places en une fois (30 €, 45 €…) ;
   - les paiements encaissés sur place au terminal (environ 268 € cette semaine) ;
   - les places déjà payées pour la semaine suivante.

2. **Beaucoup de paiements échouent.** Il y en a eu 18 sur la période. La plupart des clients réessaient et finissent par payer, mais certains abandonnent après plusieurs essais. Par exemple, une cliente a essayé 4 fois pour La Frasera sans réussir. Ce sont des places perdues.

3. **Le dimanche à Quechimba est le moins rempli (47 %).** C'est la soirée à mettre en avant en priorité sur Instagram et dans le groupe WhatsApp.

## 3. L'idée : un « cerveau » et des départements automatisés

C'est inspiré d'une vidéo (« 137 AI agents that run your entire company »), mais adapté à une petite entreprise. Il ne s'agit pas d'installer 137 agents : **8 à 10 automatisations bien choisies suffisent**.

- **Au centre, le cerveau :** une seule source que tout le monde lit. On y trouve le Google Sheet des réservations, les soirées et horaires, les règles d'entrée, la fiche marketing, les règles de style et les clients fidèles.
- **Autour, les départements :**

| Département | Déjà en place | À construire | Le patron valide |
|---|---|---|---|
| Clients | bot WhatsApp, règles d'entrée | réponses aux DM Instagram (ManyChat), demande d'avis Google le lendemain | — |
| Paiements | lien SumUp, fidélité | **relance automatique** des paiements échoués ou pas terminés | remboursements, remises |
| Opérations | places en direct, liste du groupe | **liste des passagers envoyée au chauffeur**, **rappel aux clients 2 h avant le départ** | — |
| Marketing | vidéos, règles de style, skills marketing | planning Instagram hebdomadaire, alerte « soirée pas remplie » | publications |
| Rapport du lundi | récap dans le Sheet | **vrais chiffres SumUp**, envoi sur WhatsApp le lundi à 9 h, comparaison avec la semaine d'avant | — |
| Festivals (B2B) | pitch vidéo | liste des festivals à contacter, devis | — |
| Site | horaires en direct, pass VIP | nouvelle version | mise en ligne |

**Règle d'or : l'IA prépare, le patron décide.** Aucune annulation, remise, remboursement ou publication ne se fait sans son accord.

## 4. Ordre de construction proposé

1. **Le rapport du lundi.** Il est en lecture seule, donc sans risque. Il prend les vrais montants SumUp (et plus seulement 15 € × places), le remplissage par soirée, les paiements échoués et la comparaison avec la semaine d'avant. Il est envoyé chaque lundi à 9 h sur le WhatsApp du patron via Make.
2. **La relance des paiements échoués.** Quand un paiement échoue ou n'est pas terminé, le client reçoit un nouveau lien après quelques minutes. Si ça ne marche toujours pas, le patron est prévenu.
3. **Le rappel aux clients et la liste du chauffeur.** 2 h avant chaque départ, chaque passager reçoit « Départ 22:30, Sagrada Família, 5 min avant », et le chauffeur reçoit la liste des passagers.
4. **Les avis et Instagram.** Une demande d'avis Google le lendemain de la soirée, des réponses automatiques en DM Instagram, et un planning de posts.

## 5. Contraintes à respecter

- **Ne rien modifier dans le Sheet, Make ou SumUp sans l'accord du patron.** Proposer d'abord, puis tester sur un seul cas.
- **Coût :** chaque automatisation consomme des opérations Make, et éventuellement des appels IA. Il faut vérifier l'abonnement Make avant d'en ajouter.
- **Langue :** le patron parle français. Les messages aux clients sont en anglais, et en espagnol si besoin.
- **Dans les contenus publics** (vidéos, flyers, posts) : jamais de prix, jamais le logo plaque ajouté en surimpression, texte en anglais.

## 6. Questions encore ouvertes

- Quel est le bon numéro WhatsApp à afficher ? Il y a +34 634 060 972 (bot et site) et +34 603 190 476 (un ancien flyer).
- Quel est l'objectif de places par semaine ?
- À quelle heure le van repart-il, et que se passe-t-il si un client veut rentrer plus tôt ?
- Quel est l'abonnement Make actuel, et combien d'opérations reste-t-il chaque mois ?

**Demande à Claude :** aide-moi à construire l'étape 1 (le rapport du lundi), en m'expliquant simplement quoi ajouter dans Make, et à vérifier que mon récap compte bien les vrais montants.
