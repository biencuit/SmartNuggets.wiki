## Le problème

Quand on a des poules, il faut ouvrir le poulailler le matin et le refermer le soir. Si on oublie, ou si on rentre tard, les poules restent dehors et le renard passe. Les portes automatiques qui existent déjà fonctionnent souvent juste avec une minuterie ou un capteur de lumière : elles ne savent pas si toutes les poules sont rentrées, et elles ne font pas la différence entre une poule et un renard.

## Notre idée

Une porte qui "voit" ce qui se passe devant elle :

- un capteur détecte un mouvement et allume la caméra ;
- la caméra reconnaît une poule et la porte s'ouvre pour la laisser passer, puis se referme ;
- on compte les entrées et les sorties pour savoir combien de poules sont à l'intérieur ;
- si c'est un prédateur, la porte ne s'ouvre pas et on reçoit une notification avec une photo.

L'application sert à suivre tout ça depuis son téléphone et à ouvrir ou fermer la porte à distance si besoin.

## Ce qu'on vise

Pour le MVP : la porte s'ouvre quand une poule est détectée, le comptage marche dans les cas simples et l'application affiche les compteurs.

Ensuite (V1) : la détection des prédateurs, les notifications, la fermeture le soir et l'historique.

Le reste (reconnaître chaque poule, faire fuir le renard avec une lumière, etc.) viendra seulement si on a le temps.
