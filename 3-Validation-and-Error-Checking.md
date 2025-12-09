# Validation and Error Checking

A number of validation and error checks are performed by `trilliumshowfx`. For example, the input CSV
file contents are validated, and the directory containing the CSV file and inages is checked to ensure
that all files mentioned in the CSV file are actually present in the directory.

More information is provided in the subsections below.

## CSV File Validation

When loaded, the CSV file is checked for a number of error conditions. These are discussed in the
subsections below.

### CSV Header Validation

The first line of the header file is checked for the following:
* There are at least 5 fields.
* The following fields are present:
    * Filename
    * Title
    * Full Name
    * First Name
    * Last Name

These fields can be present in any order, and any number of other fields may be present. If these
conditions are not met, the following dialog is displayed:

![Bad header dialog](images/badcsvheader.png)

Clicking the OK button will terminate the program.

### Bad Line in CSV File

Each line must contain at least enough fields to populate all five required fields. If
this requirement is not met, then the following dialog is displayed. In this case, there
are only four fields (the Last Name field is missing). Note that the CSV standard allows rows
to be split over more than one line. This would normally only occur inside unterminated
double quotaton marks.

![Bad line in CSV file](images/badline.png)

Clicking the OK button will terminate the program.

### Checking Presence of Image Files

`flexishow` requires that all images that are to be displayed must be present in the same
directory as the XLS file. `trilliumshowfx` stores the XLS file that it generates 
in the same directory as the CSV file. Therefore, all images must also be located in that
directory. When the CSV file is loaded, `trilliumshowfx` checks that all referenced image
files are present in the directory before proceeding with any other processing. If one or
more image files is missing, a dialog like the following is displayed:

![Missing files dialog](images/missingfiles.png)

This dialog indicates that four image files are not present in the directory.

Clicking the OK button terminates the program.

## Programming Errors

A number of programming errors may be reported, although this is unlikely. It is very
difficult to generate these errors, so no dialogs will be displayed. The follwing is a
list of some of the errors that might ber reported:

* Attempting to retrieve information for a person, but that information does not exist.
* Index out of bounds while trying to insert an image in the CSV list.
* Index out of bounds while trying to retrieve a row in the CSV list.
* Cannot retrieve the CSV rows for a person.
* I/O exception when attempting to write start, end, or person title files.

There are probably some others as well.

If you encounter an error message for any of these conditions or others that make no sense
to you, please report them as outlined in 
[Reporting a Bug](4-Reporting-Bugs-and-Requesting-Features.md).

Include the log file in your bug report. How to generate a log file is described towards the
botton of the Reporting a Bug section on the page referenced in the previous paragraph.

## Program Aborts

Report this as a bug as outlined in
[Reporting a Bug](4-Reporting-Bugs-and-Requesting-Features.md). Include the log file.
This means that you should restart `trilliumsghwofx` from the terminal and repeat the
steps required to get the program to abort. Please include the smallest CSV file that
will still cause the program to abort.