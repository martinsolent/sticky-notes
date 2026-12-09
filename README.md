# Sticky Notes

A drag and drop sticky note board that works in the browser. Put notes on a graph paper canvas, colour them, group them into sections, add text boxes and pictures, and line everything up. It's a single page with no sign-in.

It was built for sorting ideas and for classroom activities, where a teacher sets up a board and students work on it.

- [About page and video walkthrough](https://martinsolent.github.io/sticky-notes/about.html)
- [Open Sticky Notes](https://martinsolent.github.io/sticky-notes/)

![Sticky Notes with three sections and coloured notes](assets/board.jpg)

## Using it online or on your own computer

You can open the app from the link above, or download `index.html` from this repository and open it in any current browser. The downloaded copy works without an internet connection.

Each browser keeps its own boards, and an online copy and a downloaded copy count as separate places. A board you made in one won't appear in the other. Use Export and Import to move a board between them.

## Getting started

1. Choose a colour from the circles.
2. Press Add note and start typing.
3. Drag the strip along the top of the note to move it.
4. Press Add section to draw a titled border, then drag notes into it.

## What you can do

### Notes

Add note puts a new note on the board in the colour you've selected. Drag the top strip to move it. If you click the strip and then use the arrow keys, the note moves in small steps.

The paint palette on a note changes it to whichever colour is currently selected. The cross deletes it, and asks first if the note has writing on it.

### Sections

Add section draws a bordered area. Type a title into its top strip, such as To do or Done. Drag notes into it, and a blue dashed outline shows which section a note will land in.

Moving a section moves everything inside it: notes, text boxes, pictures and smaller sections. Drag the triangle in the bottom right corner to resize it. Deleting a section leaves its contents on the board.

A note belongs to a section when its centre is inside the border. Drag it out and it's no longer part of that section.

New sections take the colour that is selected when you add them. The paint palette in the section's strip recolours it with whichever colour is selected, and the crossed circle takes the colour off again.

### Text boxes and images

Add text gives you a plain box with no colour, for instructions or descriptions. Resize it from the corner. A− and A+ in its strip make the text smaller or bigger, from small print up to large titles, and the box grows to fit.

Add image lets you choose a picture from your device. Large pictures are shrunk to a sensible size, and the picture keeps its proportions when you resize it. Animated GIFs appear as still images.

### Snapping

Notes, text boxes, images and sections snap to the graph paper squares and to each other.

- Pink lines show when edges or centres line up with another item.
- A blue label shows the gap between two items in pixels. Items snap to gaps already used elsewhere on the board, or to the middle point between two neighbours, so rows stay evenly spaced.
- Hold Alt while dragging to skip snapping for that move.
- The Snap button switches it on or off, and the board remembers your choice.

Resizing sections, text boxes and images snaps to the grid as well.

### Moving around the board

Hold the space bar and drag to pan, or drag with the middle mouse button. There is always empty space past your last item, so you can keep going. Space types a space as normal while you are writing in a note.

### Grid, zoom, layout and dark mode

The Grid button hides or shows the graph paper. With the grid hidden, items no longer snap to its squares, but they still line up with each other.


Zoom with the minus and plus buttons, or hold Ctrl (Cmd on a Mac) and scroll. On a touch screen, pinch. The range is 25% to 200%, and clicking the percentage returns to 100%.

The Layout button cycles through Auto, Side and Top. Auto puts the controls in a side panel on wide screens with a mouse or trackpad, and in a bar across the top on phones and tablets. Side and Top force one or the other.

The Dark button switches to a dark colour scheme. The first time you open the app it follows your device's setting.

### Saving your work

The board saves in your browser automatically as you work. Clearing your browsing data will remove it, so export a copy of anything you want to keep.

- Export downloads the board as `sticky-notes.json`.
- Import loads one of those files. It asks before replacing the board you have open.
- Clear all empties the board, after asking.

Pictures take up the most room. If the browser runs out of space, the app tells you, and Export is the way to keep what you have.

## Running a class activity

1. Set up the board the way you want students to find it: instructions in text boxes, any pictures, sections as headings, and any starter sticky notes.
2. Press Save activity. A file called `activity.html` downloads.
3. Share that file with your students, for example through your VLE. They download it and open it in a browser.

Students see your board with the text boxes, pictures and sections locked in place. The sticky notes, including any starter ones, can be moved, edited and recoloured, and students can add their own.

When they've finished, Save my work gives them a file called `my-work.html` to hand in. Opening it in a browser shows their board. Start again returns them to your original setup.

Opening `activity.html` shows the student version, so keep your own board for making changes and save a new activity each time. It's worth exporting your board too, so you can come back to it later.

## More

The [About page](https://martinsolent.github.io/sticky-notes/about.html) has a narrated video walkthrough and a shorter version of these instructions.
