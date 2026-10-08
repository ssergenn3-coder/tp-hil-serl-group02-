# Observations des entraînements — groupe 02

**Date :** 4 octobre 2026  
**Matériel :** PC Windows avec WSL2 (Ubuntu), NVIDIA GeForce RTX 5070 Ti, 64 Go de RAM.

Ce document présente les observations personnelles recueillies pendant les entraînements. Les horaires et les nombres de succès notés sont approximatifs : certains événements ont pu être oubliés. Les heures ci-dessous sont des heures de la journée. Les résultats exacts du compte rendu sont établis à partir des fichiers enregistrés.

## 1. Entraînement HIL

**Début de l’observation : vers 15 h 33.**

L’intervention consistait à positionner la pince pour que le cube se trouve entre ses doigts, puis à rendre le contrôle au robot pour qu’il termine la saisie et le soulèvement. Une seule prise de contrôle était effectuée par épisode assisté. La durée habituelle était estimée entre 3 et 5 secondes, sans chronométrage individuel.

### Succès relevés au début de la session

| Heure approximative | Succès notés pendant cette minute | Assistance indiquée dans les notes |
| --- | ---: | --- |
| 15 h 36 | 1 | Avec assistance : premier succès observé |
| 15 h 38 | 1 | Aucune assistance notée |
| 15 h 39 | 2 | Un succès assisté ; un sans assistance notée |
| 15 h 40 | 1 | Aucune assistance notée |
| 15 h 41 | 1 | Avec assistance |
| 15 h 42 | 2 | Les deux avec assistance |
| 15 h 46 | 1 | Avec assistance |

Ces notes mentionnent six succès assistés. Les aides apportées pendant les épisodes échoués n’ont pas été comptées sur le moment. L’absence d’une mention d’assistance ne constitue pas, à elle seule, une preuve d’autonomie.

### Passage aux réussites autonomes

À partir de **15 h 47**, je n’ai plus aidé le robot. Vers **15 h 48**, il a commencé à enchaîner rapidement les succès.

| Heure approximative | Succès relevés dans les notes |
| --- | ---: |
| 15 h 47 | 3 |
| 15 h 48 | 5 |
| 15 h 49 | 5 |
| 15 h 50 | 10 |
| 15 h 51 | 8 |
| De 15 h 51 à 15 h 58 | Succès répétés jusqu’à la fin ; comptage individuel interrompu |

Les huit succès relevés à 15 h 51 font partie de la période de réussites répétées : il ne faut pas additionner les deux descriptions comme des événements distincts. Ces comptes sont ceux des notes personnelles, et non un recensement complet des épisodes.

## 2. Entraînement sans intervention — noHIL

**Début de l’observation : vers 16 h 08.**

Le robot a été laissé agir sans aide humaine. Le premier succès a été observé vers **16 h 13**. Les succès sont ensuite devenus plus fréquents, avec une accélération observée autour de **16 h 20**.

| Heure approximative | Succès relevés dans les notes |
| --- | ---: |
| 16 h 13 | 1 — premier succès observé |
| 16 h 15 | 1 |
| 16 h 16 | 1 |
| 16 h 17 | 1 |
| 16 h 18 | 2 |
| 16 h 20 | 1 |
| 16 h 21 | 7 |
| 16 h 22 | 3 |
| De 16 h 23 à 16 h 33 | Succès répétés jusqu’à la fin ; comptage individuel interrompu |

Ces observations décrivent l’évolution perçue pendant la session. Les nombres ne doivent pas être utilisés comme un total exhaustif ni comme un taux de réussite sur les dix derniers épisodes.

## 3. Expérience B — exploration accrue

L’expérience B augmentait la température initiale de 0,01 à 0,1.

### Succès assistés relevés

| Heure approximative | Observation |
| --- | --- |
| 16 h 52 | Succès avec assistance |
| 16 h 54 | Succès avec assistance |
| 17 h 00 | Succès avec assistance |
| 17 h 05 | Succès avec assistance |

J’ai pu manquer d’autres événements : ces quatre observations ne représentent donc pas nécessairement tous les succès enregistrés.

### Comportement observé et changement de stratégie

Lorsque je rendais le contrôle après avoir placé le cube entre les doigts de la pince, le robot continuait à effectuer des mouvements exploratoires et ne soulevait généralement pas le cube au-dessus du seuil de 10 cm.

J’ai alors changé ma manière de corriger : je contrôlais presque toute la séquence, de l’approche à la saisie et au soulèvement, puis je validais le succès manuellement. Cette description repose sur mes observations et mon souvenir de la session ; les validations effectivement enregistrées sont à vérifier dans les logs.

## Précautions pour l’utilisation dans le compte rendu

- Utiliser les logs pour les horaires précis, les récompenses et les nombres d’épisodes.
- Utiliser ces observations pour décrire la stratégie d’aide et le comportement visible du robot.
- Présenter les durées de 3–5 secondes comme des estimations humaines, et non comme des mesures chronométrées.
- Ne pas confondre les succès notés pendant une minute avec les succès parmi les dix derniers épisodes.
