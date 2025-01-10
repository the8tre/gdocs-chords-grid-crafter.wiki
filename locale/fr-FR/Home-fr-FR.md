# ![logo](images/application-card-banner.png)<br/>Chords Grid Crafter ‐ Extension Google Docs

## Description et motivation
This add-on is meant to help you to write your music using the Chords grid notation as it's described [here](https://en.wikipedia.org/wiki/Chord_chart#Grid_notation)

<img src="locale/fr-FR/images/overview.png" width="800px"/> 

## How to install it
Just install it from the [Google Workspace Marketplace]()

## How to run it
The add-on can be used from any opened Google document in the menu `Addons -> Chords Grid Crafter -> Show panel`. This will open a sidebar with all the functionality provided.

## How it works
The add-on let's you write all the chords that make your grid and then inserts the grid as an image into the document being edited. The generated image holds the full grid description allowing for it to be edited again later.

## How to use it
Enter your chords into the text field and separate them with a space.<br/>
<img src="locale/fr-FR/images/basic_usage.png" width="200px"/><br/>
You can enter up to 3 chords per field which will be automatically arranged into the grid as follows:
| Chords count  | Preview                                            | Details                                                                                                                                               |
| ------------- | -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1             | <img src="images/1_chord.png" width="100px"/>      |                                                                                                                                                       |
| 2             | <img src="images/2_chords.png" width="100px"/>     |                                                                                                                                                       |
| 3             | <img src="images/3_chords.png" width="100px"/>     |                                                                                                                                                       |
| 3 alternative | <img src="images/3_chords_alt.png" width="100px"/> | When you entered 3 chords you can select an alternative split of the bar using the dedicated button: <img src="images/alt_layout.png" width="200px"/> |
| 4             | <img src="images/4_chords.png" width="100px"/>     |                                                                                                                                                       |

Once you're done with this first bar click the `+` button or hit the `[Enter]` key to add a new row and start editing it:  
<img src="locale/fr-FR/images/add_row.png" width="200px"/>
> [!TIP]
> You can navigate through the rows using your keyboard arrow key up/down.

Once you're done entering all you bars you're ready to insert it into your document. Place the cursor in the document where you want to insert your drid and click the `Insert / Replace` button:  
| Input                                                     | Result                                            |
| --------------------------------------------------------- | ------------------------------------------------- |
| <img src="locale/fr-FR/images/insert.png" width="200px"/> | <img src="images/simple_grid.png" width="200px"/> |



### Re-edit an existing Chords Grid
If you need to make some changes to a Chords Grid you previously created simply select it in your document and click the `Load selection` button.  
The editor will be populated with the content of your grid, keeping track of all initial settings (scale, font etc).  
<img src="locale/fr-FR/images/re_edit.png" width="500px"/>

## Settings
### Shape
Choose to render each cell of the grid as:
- A square
  - <img src="images/square.png" width="100px"/>
- A Rectangle
  - <img src="images/rectangle.png" width="100px"/>

### Font
Choose the output font from the dropdown. The font is used in the preview panel at the some.

### Chords reading order
Choose from dropdown whether the chords should be read clockwise or not:
- Clockwise
  - <img src="images/4_clockwise.png" width="100px"/> <img src="images/3_clockwise.png" width="100px"/>
- Non-clockwise
  - <img src="images/4_non_clockwise.png" width="100px"/> <img src="images/3_non_clockwise.png" width="100px"/>

### Output scale
Scales the grid to the specified percentage.

## Issues or ideas for improvement
The plugin is just a hobby project of mine and is non-profitable. The code is open source and can be found [here](https://github.com/the8tre/gdocs-chords-grid-crafter) on GitHub. It does not collect any data of yours or read documents outside the document being edited. If you have any idea for improvement or encounter any issue, please let me know, and I’d be happy to resolve it if my time schedule allows me to.
