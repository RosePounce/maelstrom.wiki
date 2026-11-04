# Ennemis et patterns d'attaque

Ce document décrit le comportement des Thargoïdes : ennemis courants, vagues, boss Interceptors et Titan final.
La version navigateur reprend exactement le même code Python, empaqueté avec pygbag (`packaging/web/make_web.py`) : tout ce qui suit vaut pour les deux versions.

## Où se trouve le code

| Fichier | Rôle |
|---|---|
| `settings/balance.py` | Tous les chiffres : statistiques des ennemis (`ENEMIES`), des boss (`BOSSES`), des secteurs (`LEVELS`) |
| `maelstrom/enemies.py` | Classes `Enemy`, `Interceptor` (boss) et `Titan` : déplacements et attaques |
| `maelstrom/levels.py` | Formations de vagues et génération du programme d'un secteur |
| `maelstrom/session/combat.py` | Tirs ennemis, collisions, dégâts, récompenses |
| `maelstrom/session/game.py` | Boucle de jeu, enchaînement vagues, alerte puis boss |

Les ennemis ne manipulent pas directement la session : ils passent par `game.enemy_fire`, `game.spawn_enemy` et `game.target`. En coop, `game.target` renvoie le vaisseau vivant le plus proche.

## Règles communes

- **Points de vie** : valeur de base multipliée par `1 + 0,20 x index du secteur` (`LEVEL_HP_SCALE`). Pour les astéroïdes, s'y ajoute un facteur de taille au carré.
- **Dégâts** : contact et tirs multipliés par `1 + 0,18 x index du secteur` (`LEVEL_DAMAGE_SCALE`). Un tir ennemi fait 18 de base (`ENEMY_SHOT_DAMAGE`).
- **Premier tir** : décalé au hasard (entre 40 % et 100 % de la cadence), pour que les tireurs d'une même vague ne tirent pas en même temps.
- **Zone de tir** : un ennemi ne tire que s'il est bien visible à l'écran (x entre 80 et la largeur moins 10).
- **Entrée et sortie** : les ennemis arrivent par la droite et vont vers la gauche. Ils ne reviennent pas de l'autre côté de l'écran et ne rebondissent pas : un ennemi sorti est supprimé, sans compter comme éliminé.
- **Récompenses** : un ennemi détruit rapporte son alliage (`alloy`) et peut lâcher un conteneur, avec une chance égale à son taux `drop` multiplié par le meilleur bonus de drop des vaisseaux.

## Ennemis courants

| Ennemi | PV | Vitesse | Contact | Alliage | Drop | Tir |
|---|---|---|---|---|---|---|
| swarm | 5 | 250 | 14 | 1 | 5 % | Non |
| scout | 16 | 140 | 18 | 2 | 22 % | 1 tir visé / 1,25 s |
| marauder | 26 | 170 (charge 680) | 26 | 3 | 30 % | Non |
| berserker | 70 | 120 | 30 | 6 | 65 % | 3 tirs en éventail / 0,95 s |
| mine | 10 | dérive | 20 | 1 | 0 % | Non |
| asteroid | 40 (selon taille) | dérive | 25 | 0 | 12 % | Non |

### swarm (essaim)

- Avance vers la gauche en ondulant (sinusoïde).
- Dans certaines formations, il glisse doucement vers la hauteur du joueur tant qu'il est encore devant lui (paramètre `home`). C'est un léger guidage vertical, pas une vraie poursuite.
- Attaque uniquement par contact.

### scout (éclaireur)

- Avance en ondulant.
- Tire un projectile unique dirigé vers le joueur toutes les 1,25 s, à 300 px/s.

### marauder (maraudeur)

N'a pas de projectile : son attaque est une charge télégraphiée en quatre temps.

1. **Entrée** : avance rapidement jusqu'à une position comprise entre 72 % et 86 % de la largeur de l'écran.
2. **Suivi** : pendant 1,1 s, s'aligne sur la hauteur du joueur.
3. **Visée** : pendant 0,45 s, une ligne rouge clignote. C'est le signal pour s'écarter.
4. **Charge** : fonce en ligne droite vers la gauche à 680 px/s, sans corriger sa trajectoire.

### berserker

1. **Entrée** : rejoint une position entre 74 % et 86 % de la largeur.
2. **Sur place** : oscille verticalement pendant 11 s en tirant toutes les 0,95 s un éventail de 3 tirs visés sur le joueur, à 285 px/s.
3. **Départ** : repart vers la gauche en accélérant.

### mine (mine caustique)

- Dérive avec le décor en ondulant légèrement.
- Explose au moindre contact avec le joueur.
- Détruite, elle laisse un nuage caustique (rayon 62, 3,2 s). Le traverser inflige l'état caustique : 4 dégâts/s pendant 6 s sur la coque, que le bouclier soit actif ou non.

### asteroid (astéroïde)

- Obstacle destructible qui dérive en tournant. Taille de 16 à 34, ses PV augmentent avec la taille.

## Vagues et difficulté

### Un programme fixe par secteur

`build_script` (`maelstrom/levels.py`) génère toutes les vagues d'un secteur à partir d'une graine fixe. Chaque tentative revoit donc les mêmes vagues, aux mêmes instants : on peut apprendre un secteur par cœur. Seuls les objets lâchés sont aléatoires.

- La première vague arrive à 2,5 s ; la dernière part au plus tard 3 s avant la fin.
- Chaque vague est tirée au sort parmi les formations du secteur, selon leur poids.
- L'écart entre deux vagues vaut `gap x (1 - 0,35 x avancement) x hasard(0,75 à 1,25)` : les vagues se rapprochent jusqu'à 35 % vers la fin du secteur (`GAP_RAMP`).

### Formations

| Formation | Contenu |
|---|---|
| swarm_line | 5 essaims en file, légère ondulation, guidage vertical |
| swarm_wave | 6 essaims en grande ondulation |
| swarm_v | 7 essaims en V, guidage vertical |
| scout_pair | 2 scouts |
| scout_trio | 3 scouts répartis sur la hauteur |
| marauder | 1 maraudeur |
| berserker | 1 berserker |
| mines | 4 mines |
| asteroids | 3 à 5 astéroïdes de tailles variées |

### Secteurs

| Secteur | Durée | Boss | Écart initial | Formations (poids) |
|---|---|---|---|---|
| merope | 120 s | cyclops | 2,0 s | swarm_line 4, swarm_wave 3, scout_pair 3, asteroids 4, marauder 1 |
| oracle | 150 s | basilisk | 1,75 s | swarm_wave 3, swarm_line 2, scout_pair 3, scout_trio 2, marauder 3, mines 2, asteroids 2 |
| pleiades | 150 s | medusa | 1,55 s | swarm_v 3, swarm_wave 2, scout_trio 3, marauder 3, berserker 2, mines 3 |
| maelstrom | 180 s | hydra | 1,45 s | swarm_v 3, swarm_wave 2, scout_trio 3, marauder 3, berserker 3, mines 2, asteroids 1 |
| titan (finale cachée) | 35 s | titan | 1,7 s | scout_trio 2, marauder 3, berserker 2, swarm_v 2, mines 2 |

Le secteur titan n'apparaît pas dans le choix des secteurs : on l'atteint directement après avoir vaincu l'Hydra.

### Arrivée du boss

À la fin de la durée du secteur, le jeu attend que les derniers vaisseaux ennemis aient quitté l'écran, au plus 5 s (`BOSS_CLEAR_WAIT`). Les mines et astéroïdes ne sont pas attendus. Suit une alerte de 9 s (`BOSS_WARNING`), puis le boss entre en scène.

## Boss : les Interceptors

Chaque boss possède plusieurs cœurs à détruire l'un après l'autre.

### Phases

| Phase | Durée | Effet |
|---|---|---|
| Entrée | variable | Glisse depuis la droite jusqu'à 80 % de la largeur |
| Blindé | 5 s | Pétales fermés : ne prend que 9 % des dégâts (`BOSS_ARMOR`) |
| Exposé | 6 s | Cœur ouvert : dégâts pleins, mais il tire 1,35 fois moins souvent |
| Étourdi | 2,2 s | Après la perte d'un cœur : invulnérable, et une onde de choc neutralise les vaisseaux pendant 2 s |

### Déplacement

Il oscille lentement de haut en bas (environ un quart de la hauteur d'écran de part et d'autre du centre) et un peu d'avant en arrière.

### Attaques

Le boss lance une attaque à chaque période, dans un **ordre fixe qui tourne en boucle**, sans tirage au sort.

| Attaque | Description |
|---|---|
| aimed | Éventail de `5 + 2 x (index du secteur / 2)` tirs dirigés sur le joueur, plus rapides que les autres tirs du boss |
| radial | Anneau de `14 + 2 x index du secteur` tirs ; l'anneau tourne un peu à chaque salve |
| spiral | Pendant 1,5 s, deux branches opposées de tirs qui tournent, un tir toutes les 0,055 s |
| swarm | Lâche 5 essaims en colonne devant lui |
| mines | Lâche 2 mines, l'une vers le haut, l'autre vers le bas |

| Boss | Cœurs | PV par cœur | Période | Ordre des attaques |
|---|---|---|---|---|
| cyclops | 2 | 950 | 1,3 s | aimed, radial, aimed, swarm |
| basilisk | 3 | 1600 | 1,15 s | aimed, radial, swarm, spiral |
| medusa | 4 | 1700 | 1,0 s | radial, spiral, mines, aimed, swarm |
| hydra | 5 | 1800 | 0,92 s | spiral, aimed, radial, swarm, mines, spiral |

### Dégâts et récompenses

- Contact avec le boss : 46 (`BOSS_CONTACT`). Tirs du boss : 260 px/s (`BOSS_SHOT_SPEED`).
- Chaque cœur détruit : 8 d'alliage et 2 bonus lâchés.
- Mort du boss : 30 d'alliage, tous les tirs ennemis disparaissent, les ennemis restants sont détruits et le joueur est invulnérable pendant l'animation de 2,4 s.

## Boss final : le Titan

Le Titan reprend le fonctionnement des Interceptors avec quelques différences.

- **6 nodules rouges** à détruire (l'équivalent des cœurs), 1100 PV chacun, période de 0,9 s.
- **Déplacement** : bouge à peine, centré à mi-hauteur.
- **Deux formes** : quand tous les nodules de la première forme sont détruits, il se relève, change de couleur, ses nodules ont 30 % de PV en plus et il attaque plus vite (période multipliée par 0,82). Les tirs à l'écran disparaissent et 3 bonus sont lâchés. Seule la mort de la seconde forme gagne la campagne.

### Ordre des attaques

sweep, beam, radial, caustic, aimed, spiral, sweep, beam, swarm

### Attaques propres au Titan

| Attaque | Description |
|---|---|
| sweep | Pendant 1,4 s, balaie un mur de tirs sur un arc de 1,5 rad du côté du joueur ; 3 tirs côte à côte toutes les 0,06 s |
| beam | Rayon de la mort : se verrouille sur le joueur le plus proche, se charge 1 s (signal visuel), puis reste actif 0,85 s. Largeur de 32 px, 42 de dégâts. Sa direction est fixée au lancement : on peut l'esquiver en se déplaçant pendant la charge |
| caustic | Crache 3 mines en éventail (vers le haut, droit devant, vers le bas) |
| radial | Version plus dense que celle des Interceptors : 22 tirs, 24 en seconde forme |

Les attaques aimed, spiral et swarm sont celles des Interceptors. Le Titan étant au cinquième secteur, son attaque aimed tire 9 projectiles.

## Dégâts subis par le joueur

| Source | Dégâts | Remarque |
|---|---|---|
| Tir ennemi | 18 x mise à l'échelle du secteur | Le tir disparaît s'il touche |
| Contact avec un ennemi | Valeur `contact` du tableau x mise à l'échelle | L'ennemi perd 30 PV en retour (`CONTACT_SELF_DAMAGE`) |
| Contact avec un boss | 46 | |
| Rayon du Titan | 42 | |
| Nuage caustique | 4/s pendant 6 s | Malus « caustic », ignore le bouclier |

- Le bouclier absorbe les dégâts avant la coque, sauf pour l'état caustique.
- Après un coup, le vaisseau est invulnérable 0,6 s (`HIT_INVULN`).
- La zone de touche du vaisseau est volontairement petite (7 px, `SHIP_HITBOX`), comme dans les jeux d'esquive de tirs.

## Résumé : qui attaque comment

- **Tirent sur le joueur** : scout (tir unique) et berserker (éventail de 3).
- **Attaquent par collision** : swarm, et surtout marauder, avec sa charge annoncée par une ligne rouge.
- **Obstacles** : mine (nuage caustique à sa destruction) et asteroid.
- **Patterns complexes** : réservés aux boss. Ils enchaînent toujours leurs attaques dans le même ordre ; le Titan ajoute le balayage, le rayon de la mort et une seconde forme.
