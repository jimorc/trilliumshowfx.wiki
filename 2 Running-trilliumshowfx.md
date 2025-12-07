As mentioned in the Introduction, trilliumshowfx imports a CSV file, and allows the user to generate and insert additional slides into the
slideshow. This page discusses running trilliumshowfx.

The screenshots below were captured on a computer running Mac OS Tahoe 26.1. The program windows may look somewhat different on Windows 11 and various Linux distros and desktops.
This is especially true of the file chooser dialog, which is system specific.

# The CSV File
## Layout of the CSV File
The first line of the CSV file must be a header. The header must contain 5 or more column titles, with the following titles as a minimum:
* Filename
* Title
* Full Name
* First Name
* Last Name

These titles may be in any order and may be mixed with any other column titles, but at least these 5 column titles must be present.

# Starting trilliumshowfx
trilliumshowfx is a GUI application which can be started via the desktop's menu system, or from the command line (terminal).
## Via the Desktop
### Mac OS
Because trilliumshowfx is installed as an application, it is displayed in the applications App
along with all other installed applications. Double click on the icon to start trilliumshowfx.
### Windows 11
To be added.
### Linux
To be added.
## From the Terminal/Command Line
###Mac OS
#### From Spotlight

Display Spotlight. Start entering trilliumshowfx until `trilliumshowfx.app` appears and double click on that.

#### From the Terminal
Open the terminal app. At the prompt, enter `/Applications/trilliumshowfx.app/Contents/MacOS/trilliumshowfx`.

### Windows 11
To be added

### Linux
To be added

## Quit Button

Many of the windows in the trilliumshowfx program contain a `Quit` button, such as the first window
shown in the next section. Clicking on that button immediately terminates the program.

## trilliumshowfx Initial Window
When trilliumshowfx starts, it opens the following window:

![Start Window](images/start.png)

Here is a closer view of the two buttons in the middle of the window:

![Buttons](images/startbuttons.png)

## Loading the CSV File
To load the CSV file, click the "Load CSV" button. This opens a file chooser with the user's home
directory as the initial directory. Navigate to the directory containing the CSV and image files:

![File Chooser](images/macfilechooser.png)

and select the the CSV file to open.

## Title Slides and Sorting Window

Once the CSV file has been loaded and processed, the Title Slides and Sorting window is displayed:

![Title and Sort Window](images/titleandsort.png)

There are two text entry widgets; one is for entry of the text to be placed in the first slide, and the
second is for entry of the text to be placed in the last slide.

There is also a set of radio buttons to select the sort order for the images. When read in, the rows
in the CSV file are placed into separate lists based on the full name of the person associated with
each image.
These lists will be combined inta a single list based on the selected sort order:
* AsIs
* Alphabetical by Full Name
* Alphabetical by Last Name then First Name
* Alphabetical by Full Name Reverse
* Alphabetical by Last Name then First Name Reverse

To get a better idea of how the sorting works, consider a CSV file that contains the following:

```csv
Filename,Title,Full Name, First Name, Last Name
image1.jpg,Image One,John Doe,John,Doe
image2.jpg,"Image, Two",Jane Smith,Jane,Smith
DSC-0424.jpg,My Image,Fred Flintstone,Fred,Flintstone
IMG-842.jpg,Wifey,Barney Rubble,Barney,Rubble
IMG-276.jpg,My Next Image,Fred Flintstone,Fred,Flintstone
IMG-1022.jpg,Hubby,Wilma Flintstone,Wilma,Flintstone
```

Note that there are two rows for `Fred Flintstone`, but there is a row for `Barney Rubble`
between them.

### Sorting
#### AsIs

By selecting the AsIs radio button, the rows will be sorted into the following order:

```csv
Filename,Title,Full Name, First Name, Last Name
image1.jpg,Image One,John Doe,John,Doe
image2.jpg,"Image, Two",Jane Smith,Jane,Smith
DSC-0424.jpg,My Image,Fred Flintstone,Fred,Flintstone
IMG-276.jpg,My Next Image,Fred Flintstone,Fred,Flintstone
IMG-842.jpg,Wifey,Barney Rubble,Barney,Rubble
IMG-1022.jpg,Hubby,Wilma Flintstone,Wilma,Flintstone
```

Note that the only change is that the two rows for Fred Flintstone are place together in the order
that they originally appeared in the CSV file.

#### Alphabetical by Full Name

Selecting this radio button reorders the rows to be:

```csv
Filename,Title,Full Name, First Name, Last Name
IMG-842.jpg,Wifey,Barney Rubble,Barney,Rubble
DSC-0424.jpg,My Image,Fred Flintstone,Fred,Flintstone
IMG-276.jpg,My Next Image,Fred Flintstone,Fred,Flintstone
image2.jpg,"Image, Two",Jane Smith,Jane,Smith
image1.jpg,Image One,John Doe,John,Doe
IMG-1022.jpg,Hubby,Wilma Flintstone,Wilma,Flintstone
```

Note that the rows are now listed alphabetically by each person's full name, that the two
rows for `Fred Flintstone` are now together, and they appear in the order that they were in
the CSV file.

#### Alphabetical by Last Name then First Name

Selecting this radio button reorders the rows to be:

```csv
Filename,Title,Full Name, First Name, Last Name
image1.jpg,Image One,John Doe,John,Doe
DSC-0424.jpg,My Image,Fred Flintstone,Fred,Flintstone
IMG-276.jpg,My Next Image,Fred Flintstone,Fred,Flintstone
IMG-1022.jpg,Hubby,Wilma Flintstone,Wilma,Flintstone
IMG-842.jpg,Wifey,Barney Rubble,Barney,Rubble
image2.jpg,"Image, Two",Jane Smith,Jane,Smith
```

Note the order of names, and that the two rows for 'Fred Flintstone' are together in the order
that they first appeared in the CSV file.

#### Alphabetical by Full Name Reverse

Selecting this radio button reorders the rows to be:

```csv
Filename,Title,Full Name, First Name, Last Name
IMG-1022.jpg,Hubby,Wilma Flintstone,Wilma,Flintstone
image1.jpg,Image One,John Doe,John,Doe
image2.jpg,"Image, Two",Jane Smith,Jane,Smith
DSC-0424.jpg,My Image,Fred Flintstone,Fred,Flintstone
IMG-276.jpg,My Next Image,Fred Flintstone,Fred,Flintstone
IMG-842.jpg,Wifey,Barney Rubble,Barney,Rubble
```

The rows are now ordered by full name in reverse order. The two
rows for `Fred Flintstone' appear one after the other in the order that they are in the
original file.

#### Alphabetical by Last Name then First Name Reverse

Finally, selecting this radio button reorders the rows to be:

```csv
Filename,Title,Full Name, First Name, Last Name
image2.jpg,"Image, Two",Jane Smith,Jane,Smith
IMG-842.jpg,Wifey,Barney Rubble,Barney,Rubble
IMG-1022.jpg,Hubby,Wilma Flintstone,Wilma,Flintstone
DSC-0424.jpg,My Image,Fred Flintstone,Fred,Flintstone
IMG-276.jpg,My Next Image,Fred Flintstone,Fred,Flintstone
image1.jpg,Image One,John Doe,John,Doe
```

The rows are ordered in reverse order of last name then first name. The two rows for
`Fred Flintstone` are together and in the order that they are in the original CSV

### Tooltips

There are tooltips for each of the text entry fields and radio buttons. A tooltip appears after the
cursor has been pleaced over any of the widgets for approximately 1 second, and is displayed for 5
seconds. Here is the tooltip that is displayed for the start text area:

![Tooltip example](images/tooltip.png)

### Creating Title and Person Slides

Let's say we fill in the start image and end image text entry widgets and select the sort order
radio button as shown in the following image:

![Title and Sort Order Window with Entry](images/filledtitleandsort.png)

Clicking the `Create title and person slides` button will generate an image called `start.jpg`
containing the text from the Start Image Text widget, an image called `end.jpg` containing the
text from the End Image Text widget, and image files containing the full name of each person for the
slides in CSV. For the CSV contents above, image files called `Barney_Rubble.jpg`, 
`Fred_Flintstone.jpg`, `Jane_Smith.jpg`, `John_Doe.jpg`, `Jane_Smith.jpg`, and `Wilma_Flintstone.jpg`
are created and stored in the same directory as the CSV file and other image files.

Here is the `start.jpg` file:

![Sample start.jpg file](images/start.jpg)

and here is the `Fred_Flintstone.jpg` file:

![Fred Flintstone image file](images/Fred_Flintstone.jpg)

Once all of the files have been created, a window containing a CSV list is displayed:

![CSV list](images/outputcsv.png)

The first line, displayed in blue text, is the header line. Lines from the CSV file are displayed
in black text, and generated images are displayed in orange text. Note that the first line below
the header line is `start.jpg`. The next line is `Barney_Rubble.jpg`, the person slide that
introduces Barney's slides. This person slide is then followed by Barney's image. The last line
contains `end.jpg`.

# Selecting, Deselecting, Moving, Deleting, and Inserting Slides

![Selected and highlighted rows](images/selecthighlight.png)

The image above displays three rows that are selected (background is light blue), and a row that is
highlighted (background in light grey). A row is highlighted only when the cursor is over that row.

## Context Menu

When the cursor is over a row, you may display the context menu by clicking the secondary mouse
button (usually the right button), or by tapping the touchpad with two fingers. The menu items that
are displayed in the context menu vary depending on the various selection and highlight states. The
following image shows most of the menu items that may be displayed in the context menu. The actions
they perform which clicked are discussed in the subsections below.

![Context menu](images/contextmenu.png)

## Selecting a Single Row

There are two ways to select a single row in the CSV list window:

1. Move the cursor over the row to highlight it, and then click the primary mouse button (usually
the left mouse button), or tap the touchpad with one finger.
2. Move the cursor over the row to highlight it, display the context menu, and click on the
`Select Single Row` menu item.

The row will now be display with a light blue background. If one or more rows were already
selected, they will be deselected and the single row will then be selected.

## Selecting Multiple Contiguous Rows

To select multiple contiguous rows, start by selecting either the first or last row to be selected.
Move the mouse cursor over the row at other end of the rows to be selected and do one of the
following:

1. Press the Shift key and click the primary mouse button.
2. Display the context menu and click the `Select Range` menu item.

All selected rows will now be displayed with a light blue background. If multiple rows are already
selected, then the selection will either be extended or contracted to the highlighted row.

## Deselecting Selected Rows

To deselect selected rows, move the cursor over any of the selected rows, and display the
context menu. Click on the `Deselect All Rows` menu item.

## Moving Rows

To move rows, first select them. Move the cursor over the row that you want to move the selected
rows after, display the context menu, and select the `Insert Selected Rows After`.

## Deleting Rows

To delete rows, first select them. With the cursor over one of the selected rows, display the
context menu. Click on the `Delete Selected Rows` menu item.

## Inserting New Slides

To insert a new image, move the cursor over the row that you want to insert the image after,
and display the context menu. Click on the `Insert Image After` menu item.

A file chooser dialog will be displayed and opened in the directory containing the CSV file and
other image files. You can select any image in that directory, or navigate to another directory
and select an image there.

If you select an image in a directory other than the directory containing the other files, the
following dialog is displayed:

![Copy file dialog](images/copyfiledialog.png)

Click the `Copy` button to copy the file to the CSV file and images directory and add a row
to the CSV list.

If you click the `Cancel` button, the image is not copied, and a row is not added to the CSV
list.

# Saving the XLS File

Once you have made all changes that you want to make to the CSV list, click the
`Save to slideshow.xls` button.

An XLS file called `slideshow.xls` will be generated and saved to the same directory as all other
files. The following dialog is then displayed:

![Slideshow saved dialog](images/slideshowsaved.png)

Clicking the OK button terminates the program.

Open `slideshow.xls` in the `flexishow` app to run the slide show.
