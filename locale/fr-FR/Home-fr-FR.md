# ![logo](images/application-card-banner.png)<br/>Chords Grid Crafter ‐ Extension Google Docs

## Description et motivation
Cette extension Google Docs va vous aider à écrire votre musique sous forme de grilles d'accords telle que la notation est décrite [ici](https://en.wikipedia.org/wiki/Chord_chart#Grid_notation) ou [là](https://www.imusic-school.com/blog/fr-guitare/debuter-guitare/grille-accords/)

<img src="locale/fr-FR/images/overview.png" width="800px"/> 

## Comment l'installer
L'extension peut être installée depuis le [Google Workspace Marketplace](https://workspace.google.com/marketplace/app/chords_grid_crafter/288629459826)

## Comment l'exécuter
Une fois installée vous pouvez utiliser l'extension depuis tout document Google docs. Lorsqu'un document est ouvert cliquez dans le menu sur The add-on can be used from any opened Google document in the menu `Extensions -> Chords Grid Crafter -> Afficher le panneau`. Cela ouvrira le panneau latéral de l'extension dans lequel vous pouvez créer vos grilles d'accords.

## Comment cela fonctionne
L'extension vous permet de décrire votre grille d'accords qui sera ensuite insérée sous forme d'image à l'endroit sélectionné dans le document courant. L'image de grille contient tous les détails nécessaires pour que vous puissiez par la suite continuer à l'éditer.

## Comment l'utiliser
Chaque champ de texte représente une mesure de votre musique.  
Saisissez dans le champ texte vos accords séparés par des espaces.  
<img src="locale/fr-FR/images/basic_usage.png" width="200px"/>  
Vous vous saisir jusqu'à 4 accords par mesure, ils seront automatiquement arrangés comme suit:
| Nombre d'accords | Aperçu                                             | Détails                                                                                                                                                                               |
| ---------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1                | <img src="images/1_chord.png" width="100px"/>      |                                                                                                                                                                                       |
| 2                | <img src="images/2_chords.png" width="100px"/>     |                                                                                                                                                                                       |
| 3                | <img src="images/3_chords.png" width="100px"/>     |                                                                                                                                                                                       |
| 3 alternative    | <img src="images/3_chords_alt.png" width="100px"/> | Quand vous saisissez 3 accords vous pouvez choisir une disposition alternative en cliquant sur le bouton à droite du champ de texte: <img src="images/alt_layout.png" width="200px"/> |
| 4                | <img src="images/4_chords.png" width="100px"/>     |                                                                                                                                                                                       |

Une fois la saisie d'une mesure terminée cliquez sur `+` ou `Entrée` pour comment l'édition d'une nouvelle mesure:  
<img src="locale/fr-FR/images/add_row.png" width="200px"/>
> [!TIP]
> Vous pouvez naviguer entre les différentes mesures en utilisant les flèches haut/bas de votre clavier.

Une fois que vous avez saisi toutes les mesures désirées vous êtes prêt à insérer la grille dans votre document. Placez le curseur à l'endroit voulu de votre document et cliquez sur le bouton `Insérer / Remplacer`:  
| Input                                                     | Result                                            |
| --------------------------------------------------------- | ------------------------------------------------- |
| <img src="locale/fr-FR/images/insert.png" width="200px"/> | <img src="images/simple_grid.png" width="200px"/> |



### Editer une grille d'accords existante
Si vous voulez apporter des modifications à une grille d'accords précédemment créée il vous suffit de la sélectionner dans votre document et de cliquer sur le bouton `Charger la sélection`. Le panneau latéral de l'extension sera rempli par les mesures constituant la grille sélectionnée qui est de nouveau prête à être modifiée en conservant toutes les options sélectionnées (échelle, police etc).  
<img src="locale/fr-FR/images/re_edit.png" width="500px"/>

## Options
### Forme
Chaque mesure peut être générée sous forme:
- D'un carré
  - <img src="images/square.png" width="100px"/>
- D'un rectangle
  - <img src="images/rectangle.png" width="100px"/>

### Police
Choisissez la police de caractère que vous désirez pour dessiner votre grille. L'aperçu utilise également la police sélectionnée.

### Ordre de lecture des accords
Choisissez dans quel ordre vous désirez lire les accords pour chaque mesure:
- Sens horaire
  - <img src="images/4_clockwise.png" width="100px"/> <img src="images/3_clockwise.png" width="100px"/>
- Sens non horaire
  - <img src="images/4_non_clockwise.png" width="100px"/> <img src="images/3_non_clockwise.png" width="100px"/>

### Echelle de sortie
Choisissez comment la grille sera dimensionnée au moment de l'insertion dans le document.

## Issues or ideas for improvement
The plugin is just a hobby project of mine and is non-profitable. The code is open source and can be found [here](https://github.com/the8tre/gdocs-chords-grid-crafter) on GitHub. It does not collect any data of yours or read documents outside the document being edited. If you have any idea for improvement or encounter any issue, please let me know, and I’d be happy to resolve it if my time schedule allows me to.
