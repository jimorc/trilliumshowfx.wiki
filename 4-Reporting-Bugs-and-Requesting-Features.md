# Reporting Bugs and Requesting New Features

Reporting bugs and requesting new features may be done in two different ways:

1. Go to the [Issues](https://github.com/jimorc/trilliumshowfx/issues) tab on the GitHub 
repository website. Since you are reading this on the
repository's GitHub page, you will find the `Issues` tab near the upper left corner of the
web page. Click on the tab. When the Issues page opens, search to see if the bug or feature
request has already been posted. If not, then provide the information as requested in the
appropriate subsection, below. 

Note that you must create a GitHub account to post an issue this
way. It's free. It also has the advantage that you can watch the repository to be informed of
changes.

2. Send me an email. That only works if you have other ways of getting my email. No, I am not
going to post my email address, so don't ask.

## Reporting a Bug

Before reporting a bug, please do the following:

Make sure you are using the latest release of `trilliumshowfx`.

1. If the program aborts:
    * Open a terminal window (on Windows 11 it is called a command prompt (cmd) or
PowerShell). Enter the command shown below based on the operating system you are using.
`trilliumshowfx` contains a large number of logging messages; the command below saves the logging
data to a file called `trilliumshowfx.log` in your home directory.
   * Perform the same steps as you did to make the program abort.
   * Open the log file. It is just a text file, so it will open as any text file would. However, it may
   have many, many lines of text in it. It may be possible to delete many of the lines, but err on the
   side of caution here. It is always better to provide too many lines than it is to delete a line
   that is critically important in debugging the problem.
   * Go through the log file and obfuscate any information that you do not want to be seen by others,
   including the maintainer.
   * Provide a description of the problem.
   * Provide the steps necessary to repeat the problem.
   * Include the CSV file if necessary. Reduce the CSV file to the minimum number of lines needed to
   illustrate the problem.
2. If the program does not abort, but exhibits unexpected behavior:
    * Provide a description of the problem.
    * Provide the steps necessary to repeat the problem.
    * Include the CSV file if necessary. Delete lines in the CSV file to the minimum neceessary to
    illustrate the problem.

### Generating the Log File for a Bug

`trilliumshowfx` generates a large number of logging messages. They can be very helpful in determining
the cause of bugs. Logging files are not normally saved by the program; it is necessary to start
the program from the command line in order to save the log messages. In all cases, the log file is
`trilliumshowfx.log` and will be stored in your home directory.

The command line is slightly different on each operating system, so they are provided separately below.

#### Mac OS

1. Open a terminal.
2. Enter the following at the terminal prompt
```zsh
/Applications/trilliumshowfx.app/Contents/MacOS/trilliumshowfx 2>&1 > ~/trilliumshowfx.log
```

#### Windows 11

1. Open a command prompt.
2. Enter the following:
```cmd
"C:\\Program Files\trilliumshowfx\trilliumshowfx.exe" 2>&1 > C:\Users\<your-user-name>\trilliumshowfx.log
```

Replace &lt;your-user-name&gt; with your Windows user name.

#### Linux

To be added.

## Requesting a Feature

Check the Issues to see if the feature has already been requested. If it has, do you have more
information to add to clarify the request?

1. Provide as clear an explanation of the request as you can. The more back and forth that is
necessary for me to understand what is being requested, the longer it will take to actually start 
working on the request.
2. Provide a criticality level for the request (Low, Medium, High). Provide your reasons for 
a High criticality level. I reserve the right to change the criticality level, and to work on
requests of the same level in any order.
