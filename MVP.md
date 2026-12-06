# MVP.md : Clean the Sky! (Roblox)

> Genre : simulateur de nettoyage multijoueur (même formule que *Clean the Moon* / *Clean all the leaves*)
> Serveurs : un seul ciel partagé, 12 à 20 joueurs
> Cible du MVP : **Version 1** (voir « Périmètre de la Version 1 »)

## Comment utiliser ce document (important pour Claude Code)

Ce document est découpé en **modules indépendants** (M0 à M13). Chaque module contient :

- **Périmètre** : ce qu'il faut faire.
- **Hors périmètre** : ce qu'il ne faut PAS faire dans ce module.
- **Dépendances** : les modules dont il a besoin.

**Règle d'or :** quand on demande de travailler sur un module, on ne touche **qu'à ce module**. Exemple : « Travaille uniquement sur M2 (Aspirateur) » signifie qu'on ne code ni le shop, ni les pets, ni la sauvegarde.

**Règle de complétude :** une feature n'est terminée que si elle a sa logique serveur, son affichage client et a été testée **à plusieurs joueurs** (le ciel est partagé).

Les valeurs chiffrées (prix, vitesses, capacités, taille des vagues) vont dans des **fichiers de configuration**, jamais en dur dans la logique.

---

## M0. Vision et pitch

Une usine mystérieuse a pollué le ciel : les nuages sont gris et sales, le soleil a disparu. Les joueurs volent dans le ciel pour **aspirer la pollution, couche par couche**, des toits jusqu'à l'espace.

**Boucle de jeu**

1. Aspirer la pollution des nuages (smog, suie, fumée…).
2. Réservoir plein : retour à la station pour **vendre**.
3. L'argent sert aux **améliorations** (aspirateur, réservoir, jetpack, pets).
4. Le nuage nettoyé devient **blanc et brillant**. À 100 % d'une zone, le **soleil revient** et un **arc-en-ciel** apparaît.

**Piliers de design**

- **Satisfaisant** : voir les nuages passer du gris au blanc.
- **Coopératif sans friction** : un ciel partagé, chacun est payé pour ce qu'il aspire (pas de vol).
- **Toujours quelque chose à faire** : la pollution revient par vagues.
- **Progression verticale** : plus on monte, plus c'est dur d'accès et plus ça rapporte.

---

## M1. Serveur et ciel partagé

**Périmètre**

- **Un seul ciel partagé par serveur** (pas d'îles privées), **12 à 20 joueurs** maximum.
- L'état de la pollution des nuages est **synchronisé pour tout le serveur** (tous voient les mêmes nuages sales / propres).
- **Serveurs privés** disponibles.
- Gestion de l'arrivée et du départ des joueurs en cours de partie.

**Hors périmètre** : la mécanique d'aspiration (M2), les vagues (M3).

**Dépendances** : aucune (module de base).

**Notes** : beaucoup de nuages = attention aux performances (limiter le nombre de parts, utiliser `StreamingEnabled`).

---

## M2. Aspirateur (gameplay principal)

**Périmètre**

- Le joueur **aspire la pollution** d'un nuage en visant et en maintenant l'action.
- La pollution aspirée **diminue sur le nuage** (gris → blanc, progressif) et **remplit le réservoir** du joueur.
- **Le serveur décide de tout** : il vérifie la **distance joueur / nuage** avant de valider une aspiration.
- Chaque joueur est **payé pour ce qu'il aspire** lui-même (pas de vol possible).
- Plusieurs joueurs peuvent aspirer le même nuage : la pollution est partagée.
- La vitesse d'aspiration dépend du niveau de l'aspirateur (M5).

**Hors périmètre** : stockage et vente (M4), progression de l'aspirateur (M5).

**Dépendances** : M1, M5 (stats).

---

## M3. Vagues de pollution et barre « % propre »

**Périmètre**

- La pollution **revient par vagues** : une usine crache du smog, des nuages sales arrivent. Il y a **toujours quelque chose à nettoyer**.
- Une **barre commune** en haut de l'écran : « Ciel du serveur : XX % propre ».
- À **100 %** : **récompense pour tout le serveur**, puis **nouvelle vague**.
- Les récompenses du MVP : à choisir parmi ×2 argent pendant 5 min, arc-en-ciel, ou boss (voir « Questions ouvertes »).
- À 100 % d'une zone : le soleil revient et un arc-en-ciel apparaît.

**Hors périmètre** : événements serveur (tempête, nuage doré, orage), prévus après la V1 (M13).

**Dépendances** : M1, M2, M7.

---

## M4. Réservoir et station de vente

**Périmètre**

- Le réservoir a une **capacité maximale** (niveau du réservoir, M5).
- Réservoir plein : le joueur doit **retourner à la station** pour **vendre** et récupérer de l'argent.
- Le prix dépend de la **zone** où la pollution a été aspirée (plus haut = plus cher, voir M7).
- La vente est **calculée et validée par le serveur**.

**Hors périmètre** : améliorations (M5), vente à distance (gamepass, M13).

**Dépendances** : M2, M5, M7.

---

## M5. Améliorations

**Périmètre**

Trois catégories avec **~5 niveaux chacune** dans la V1 :

| Catégorie | Effet | Progression |
|---|---|---|
| **Aspirateur** | Vitesse d'aspiration | Paille → Ventilateur à main → Aspirateur de poche → Canon à vent → Tornade portable → Aspirateur céleste |
| **Réservoir** | Capacité | Sac plastique → Bidon → Ballon → Dirigeable → Nuage-réservoir |
| **Jetpack** | Hauteur max | Ballons → Parapluie → Jetpack → Ailes → Fusée |

- Achat avec l'argent, **validé par le serveur**.
- Les statistiques de chaque niveau sont dans un fichier de configuration.

**Hors périmètre** : pets (M8), sorts (hors V1).

**Dépendances** : aucune (données), utilisé par M2, M4, M6.

---

## M6. Jetpack et vol

**Périmètre**

- Le joueur **vole** grâce au jetpack, avec un **carburant limité** : c'est la contrainte principale, il faut **redescendre**.
- La **hauteur maximale** dépend du niveau du jetpack (M5) et conditionne l'accès aux zones (M7).
- Le carburant se **recharge** (lieu et vitesse à préciser, voir « Questions ouvertes »).
- Les **nuages propres servent de trampolines** : rebond quand on atterrit dessus.

**Hors périmètre** : gamepass carburant infini (M13).

**Dépendances** : M5, M7.

---

## M7. Zones

**Périmètre**

La V1 contient **2 zones** (de bas en haut) :

| # | Zone | Particularités |
|---|---|---|
| 1 | **Ciel de la ville** | Smog gris, pigeons. Tutoriel / zone débutants |
| 2 | **Ciel des montagnes** | Nuages d'orage, éclairs qui étourdissent |

- Chaque zone plus haute demande un **meilleur jetpack** pour y accéder.
- **Plus c'est haut, plus ça rapporte** : les débutants restent en bas, les plus avancés montent.
- La **progression d'une zone** (% propre) alimente la barre de M3.

**Zones suivantes (après la V1, une par update)** : couche des avions, ciel du coucher de soleil, haute atmosphère, bord de l'espace.

**Hors périmètre** : zones 3 à 6.

**Dépendances** : M1, M6.

---

## M8. Pets

**Périmètre**

- Créatures du ciel qui **aspirent à la place du joueur** ou **boostent ses gains**.
- **3 à 4 pets simples** dans la V1 (ex : moineau, mouette, aigle, nuage vivant).
- Obtenus dans des **œufs de nuage**.
- Les pets possédés sont **sauvegardés** (M10).

**Hors périmètre** : pets légendaires (phénix, dragon des nuages), œufs en Robux (M13).

**Dépendances** : M5 (économie), M10.

---

## M9. Classement

**Périmètre**

- Classement **« meilleur nettoyeur du serveur »** (basé sur la quantité de pollution aspirée).
- Affichage en jeu, mis à jour pendant la partie.

**Hors périmètre** : classement global entre serveurs, système d'équipe (bonus près des amis, M13).

**Dépendances** : M1, M2.

---

## M10. Sauvegarde

**Périmètre**

Sauvegarde par joueur (DataStore) :

- Argent
- Niveaux d'outils (aspirateur, réservoir, jetpack)
- Pets
- Zones débloquées
- *(Plus tard : pages de journal trouvées)*

Règles :

- Sauvegarde avec **retries**, **sauvegarde automatique** régulière et sauvegarde dans `BindToClose` (éviter les pertes de données).
- Ne jamais écraser une sauvegarde existante par une valeur vide.

**Hors périmètre** : la logique de jeu.

**Dépendances** : tous les modules qui produisent des données joueur (M4, M5, M7, M8).

---

## M11. Interface

**Périmètre**

- **Barre commune** « Ciel du serveur : XX % propre » en haut de l'écran.
- Jauges : réservoir, carburant du jetpack, argent.
- Menu d'améliorations et de pets (œufs).
- Classement du serveur.
- Indicateurs d'aspiration (viser un nuage, progression).

**Hors périmètre** : compatibilité plateformes à préciser (voir « Questions ouvertes »).

**Dépendances** : utilisé par tous les modules.

---

## M12. Direction artistique et audio

**Périmètre**

- Nuages qui passent du **gris sale** au **blanc brillant**.
- Soleil qui revient, **arc-en-ciel** à 100 % d'une zone.
- Ambiance de ciel pollué par zone (ville, montagnes avec éclairs).
- Sons : aspiration, vente, achat, rebond sur un nuage propre, récompense de serveur.

**Hors périmètre** : logique de jeu.

**Dépendances** : aucune (assets).

---

## M13. Après la V1 (non inclus dans le MVP)

À ne pas développer tant que la V1 n'est pas terminée.

**Événements serveur**

- **Tempête de pollution** : grosse vague de smog à nettoyer ensemble avant la fin d'un timer, récompense commune.
- **Nuage doré** : apparaît au hasard, vaut ×10.
- **Orage** : éclairs dangereux, mais les nuages d'orage valent plus cher.

**Histoire / mystère**

- Pages de journal de l'ancien « Gardien du Ciel » à trouver en nettoyant. Elles révèlent qu'une usine flottante cachée produit la pollution.
- Progression **personnelle** : toutes les pages + toutes les zones débloquent l'usine.
- Boss final : nettoyer l'usine, fin secrète / teaser du prochain update.

**Système d'équipe** : bonus quand on aspire près de ses amis.

**Monétisation**

- Gamepasses : ×2 argent, ×2 réservoir, carburant infini, vente à distance.
- Œufs de pets payants en Robux (de plus en plus puissants à chaque zone).
- Codes à chaque palier de likes.

**Contenu**

- Zones 3 à 6, une par update.
- Pets avancés (phénix, dragon des nuages légendaire).
- Sorts.

---

## Périmètre de la Version 1

- [ ] 2 zones : Ville + Montagnes (M7)
- [ ] Aspiration des nuages (gris → blanc), synchronisée pour tout le serveur (M1, M2)
- [ ] Vagues de pollution qui reviennent (M3)
- [ ] Barre « % propre » du serveur + récompense à 100 % (M3, M11)
- [ ] Réservoir + station de vente (M4)
- [ ] 3 catégories d'améliorations (~5 niveaux chacune) (M5)
- [ ] Jetpack avec carburant (M6)
- [ ] Sauvegarde des données joueur (M10)
- [ ] 3-4 pets simples (M8)
- [ ] Classement du serveur (M9)

Ensuite : une nouvelle zone par update.

---

## Ordre de développement conseillé

1. **M1** (serveur partagé) et **M5** (données des améliorations)
2. **M2 + M4** : aspirer, remplir le réservoir, vendre (une zone, un nuage)
3. **M6** (jetpack et carburant) et **M7** (zone 1 puis zone 2)
4. **M3** (vagues et barre « % propre »)
5. **M10** (sauvegarde) et **M11** (interface)
6. **M8** (pets) et **M9** (classement)
7. Polish **M12**, puis **M13** après la V1

---

## Notes techniques

- **Le serveur décide de tout** (aspiration, argent, achats). Le client ne fait qu'afficher : anti-triche.
- Vérifier **côté serveur la distance joueur / nuage** avant de valider une aspiration.
- Sauvegarde avec retries, sauvegarde automatique et `BindToClose`.
- **Performances** : beaucoup de nuages, donc limiter le nombre de parts et utiliser `StreamingEnabled`.
- Valeurs d'équilibrage dans des **ModuleScripts de configuration**.
- Tester systématiquement avec **plusieurs joueurs** dans le même serveur (Studio : Test > Clients and Servers).

---

## Questions ouvertes (à trancher)

1. **Récompense à 100 %** : ×2 argent pendant 5 min, arc-en-ciel, boss, ou une combinaison pour la V1 ?
2. **Vagues** : fréquence, taille, et ce qui les déclenche (timer, % propre atteint, les deux) ?
3. **Pollution partagée** : quand plusieurs joueurs aspirent le même nuage, comment est répartie la pollution ? Premier arrivé, ou répartie selon la vitesse d'aspiration ?
4. **Aspirateur** : la table liste 6 paliers mais la V1 vise ~5 niveaux par catégorie. On en retire un ?
5. **Carburant du jetpack** : où et à quelle vitesse se recharge-t-il (station, au sol, sur un nuage propre) ?
6. **Pets** : combien peut-on en équiper, quels bonus exacts, quel prix des œufs en argent de jeu ?
7. **Zones débloquées** : un seuil de jetpack suffit, ou faut-il aussi un % propre ou un paiement ?
8. **Plateformes** : PC uniquement, ou aussi mobile et console (contrôles et UI à adapter pendant le développement) ?
9. **Vue caméra** : troisième personne classique, ou première personne ?
10. **Équilibrage** : valeurs de départ (gains par aspiration, prix des améliorations, taille des réservoirs, carburant).
11. **Nom officiel** et **identité visuelle** (style des nuages, de l'usine, du personnage).