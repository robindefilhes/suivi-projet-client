# Tableau de suivi client

Page de suivi d'avancement à partager avec un client : planning par sprint, étape en cours, travaux, validations, livrables et dossiers (comptes rendus, palettes, liens).

Une seule page statique, sans back-end. Elle est servie par GitHub Pages.

## Mettre à jour le contenu

Tout le contenu est dans `data.json`. La page le charge à chaque ouverture.

1. Ouvrir `data.json` sur GitHub, cliquer sur le crayon.
2. Modifier, puis « Commit changes ».
3. La page en ligne est à jour une à deux minutes plus tard.

Champs principaux :

| Champ | Rôle |
|---|---|
| `project.client`, `project.title` | En-tête de page |
| `project.startDate` | Lundi de la semaine 1, au format `AAAA-MM-JJ` |
| `project.updated` | Date affichée en haut à droite |
| `project.example` | `true` affiche la mention « Données d'exemple » |
| `events[]` | Échanges à venir : `label`, `date` (`AAAA-MM-JJ` ; laissée vide, l'échange s'affiche « À définir »), `time` facultatif (`HH:MM`, affiché « 14 h 30 ») et `url` facultatif (lien de visio en https). Le prochain s'affiche dans « Prochaine échéance », avec la validation du sprint en cours |
| `sprints[].status` | `done`, `current` ou `upcoming` |
| `sprints[].w0`, `w1` | Première et dernière semaine du sprint (du lundi au vendredi) |
| `sprints[].start`, `end` | Facultatif : dates précises `AAAA-MM-JJ`, prioritaires sur `w0` / `w1` pour le planning et les échéances |
| `sprints[].weight` | Facultatif : poids du sprint dans l'avancement global, en semaines (par défaut, sa durée) |
| `sprints[].tasks[]` | `t` (intitulé) et `done` ; l'avancement en est déduit |
| `sprints[].progress` | Facultatif : avancement fixé à la main, en % (0 à 100), prioritaire sur le calcul par les tâches |
| `sprints[].validation` | `label`, `done`, `date` |
| `sprints[].deliverables[]` | `label` et `url` (https) |
| `sprints[].needs[]` | Ce qui est attendu du client |
| `sprints[].log[]` | `date` et `text` |
| `sprints[].folders[]` | `kind` (`cr`, `livrable`, `doc`), `title`, `date`, `body`, `colors[]` (`name`, `hex`), `links[]` (`label`, `url`) |

## Limites de cette version hébergée

- Pas de mode édition dans la page : il n'existe que dans la version publiée comme artefact Claude.
- Pas de dépôt de fichiers : pour une image ou un PDF, mettre un lien dans `links`.
- Le dépôt et la page sont publics. Ne rien y mettre de confidentiel.
