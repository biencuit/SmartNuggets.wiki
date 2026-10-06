# Présentation du projet

## En une phrase

Une porte de poulailler intelligente qui s'ouvre pour les poules, reste fermée devant un renard, et te dit combien de poules sont rentrées.

## Le problème

Quand on a des poules, il faut ouvrir le poulailler le matin et le fermer le soir. Si on oublie, ou si on rentre tard, deux choses peuvent arriver : les poules restent dehors, ou le poulailler reste ouvert toute la nuit. Dans les deux cas, un renard ou une fouine peut venir.

Les portes automatiques qui existent déjà sont « aveugles » : elles s'ouvrent et se ferment à heure fixe, ou selon la lumière. Elles ne savent pas si toutes les poules sont rentrées, et elles ne font pas la différence entre une poule et un prédateur.

## Notre solution

Une porte équipée d'une petite caméra, qui regarde ce qui se présente devant elle.

1. **Elle détecte** : quand quelque chose bouge devant la porte, la caméra se réveille.
2. **Elle reconnaît** : si c'est une poule, la porte s'ouvre, la laisse passer, puis se referme.
3. **Elle compte** : à chaque entrée et sortie, elle met à jour le nombre de poules à l'intérieur.
4. **Elle protège** : si c'est un prédateur, la porte reste fermée et tu reçois une notification avec une photo.

Une application sur téléphone permet de tout suivre : combien de poules sont rentrées, si la porte est ouverte ou fermée, et d'ouvrir ou fermer la porte à distance si besoin.

## À qui ça s'adresse

À toute personne qui élève des poules et qui veut les protéger sans avoir à être là matin et soir, par exemple pour les éleveurs amateurs qui travaillent, partent en week-end ou en vacances.

## À quoi s'attendre

Le projet avance par étapes. Chaque étape ajoute des fonctions.

| Étape | Ce que ça apporte |
|---|---|
| **Prototype (MVP)** | La porte s'ouvre quand une poule se présente. Le comptage fonctionne dans les cas simples. L'application affiche le nombre de poules à l'intérieur. |
| **Version 1** | Détection des prédateurs, notifications avec photo, fermeture automatique le soir, historique des événements. |
| **Plus tard, si on a le temps** | Reconnaître chaque poule individuellement, faire fuir un renard avec une lumière, etc. |

## Ce que le prototype ne fait pas (encore)

- Il ne détecte pas encore les prédateurs.
- Il n'envoie pas encore de notifications.
- Il ne ferme pas encore la porte tout seul le soir.
- Le comptage peut se tromper dans les situations compliquées (plusieurs poules qui passent en même temps, par exemple).

Le prototype sert à vérifier que l'idée de base fonctionne : une porte qui reconnaît une poule et compte celles qui rentrent.