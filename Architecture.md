Première version, elle va sûrement bouger une fois le matériel choisi.

```
Capteur de présence -> Caméra -> Unité de traitement (détection)
                                        |
                  +---------------------+---------------------+
                  |                     |                     |
           Moteur de porte        Backend / API            Alertes
                                        |
                                   Application
```

## Les blocs

**Dispositif (sur le poulailler)**
Le capteur de présence réveille la caméra, l'unité de traitement analyse l'image et décide d'ouvrir ou non. Toute la détection se fait sur place : la porte doit continuer à marcher même sans Internet.

**Backend**
Reçoit les événements du dispositif (passage d'une poule, prédateur détecté, état de la porte), les enregistre et les met à disposition de l'application. Il transmet aussi les commandes manuelles vers la porte.

**Application**
Affiche le nombre de poules dedans/dehors, l'historique et les alertes, et permet de commander la porte.

## Communication

Pas encore tranché. On pense à MQTT entre le dispositif et le serveur (léger, adapté aux objets connectés) et une API REST pour l'application.

## À décider

- langage et framework du backend
- application mobile ou web
- base de données
- où tourne le serveur
