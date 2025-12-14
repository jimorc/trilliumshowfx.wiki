# Building 

## Requirements

The following tools and libraries are required to build `trilliumshowfx`:

* OS-specific development tools
* Java Development Kit (JDK) version 25 or later.
* JavaFx. The version must match the Java version.
* Maven
* git
* wix-cli (on Windows)

and optionally, your IDE of choice.

## VSCode

If you do not use VSCode, you can ignore this section.

I use Visual Studio Code. Because of this, I have provided a `launch.json` file. Because it is
necessary to specify the location of the JavaFX library files when running or debugging
`trilliumshowfx` from within VSCode, the `launch.json` file includes `vmArgs` name-value pairs
that specify where the libraries are located. You must modify the value to the location where you
have downloaded the JavaFX libraries.

If you provide a pull request for changes to `trilliumshowfx`, please DO NOT include your
updated `launch.json` file.

## Mac OS

I only have access to an Apple Silicon Mac running Mac OS 26 (Tahoe). The instructions below
apply only to that hardware and operating system version. If you are using an Intel Mac,
or running a Mac OS version prior to 26, you are on your own.

### Development Tools

The following tools are required:

* XCode Command Line Tools. This is available in the Mac App Store.

#### Java JDK

XCode for Mac OS 26 (Tahoe) includes JDK 25, so no action should be required on you part. To
check, enter the following at a terminal prompt:

```zsh
java --version
```

This should return something similar to:

```
javs 25.0,.1 2025-10-21 LTS
Java(TM) SE Runtime Environment (build 25.0.1+8-LTS-27)
Java HotSpot(TM) 64-Bit Server VM (build 25.0.1+8-LTS-27, mixed mode, sharing)
```

The version and data information may vary slightly from this. If it reports OpenJDK, you may
run into problems depending on how the OpenJDK was built. If you installed OpenJDK via
Homebrew, either directly, or as part of another Homebrew package, you will have problems
with the `trilliumshowfx` DMG file. Solving this is left to you.

#### JavaFX

The JavaFX SDK is available from the
[JavaFX download page](https://gluonhq.com/products/javafx/). 
Be sure to download the *SDK* and not the *jmods*. Make sure that you download the version
that matches your Java version.

#### Maven

Maven is installed with XCode. At a terminal prompt, enter:

```zsh
mvn --version
```

This should return something similar to:

```
Apache Maven 3.9.11 (3E54c93a784957b63ee34943413a2b544fd3d825b)
Maven home: /opt/local/share/java/maven3
Java version: 25.0.1, vendor: Oracle Corporation, runtime: /Library/Java/JavaVirtualMachines/jdk-25.jdk/Contents/Home
Default local: en_CA, platform encoding: UTF-8
OS name: "mac os x", version: "25.1", arch: "aarch64", family: "mac"
```

If the Java version mentions OpenJDK, then you could have the problem outlined in
[Java JDK, above](#Java-JDK).
It is left to you to solve this problem since you may have installed Maven and OpenJDK for
other projects.

#### git

git is provided as part of XCode, so no action should be required on your part. To ensure
that it is available, enter the following at a terminal prompt:

```zsh
git --version
```

This should return the following information:

```
git version 2.50.1 (Apple Git-155)
```

Alternatively, if git was installed using Homebrew, you will get:

```
git version 2.5.1
```

You can, if you wish, remove the Homebrew version. However, this is not required.

## Windows 11

### Java JDK

To determine if you have a Java JDK installed, enter the following at a command or
PowerShell terminal:

```cmd
java --version
```

The response should be similar to:

```
openjdk 25.0.1 2025-10-21 LTS
OpenJDK Runtime Environment Microsoft-12574223 (build 25.0.1+8-LTS)
OpenJDK 64-Bit Server Microsoft-12574223 (build 25.0.1+8-LTS, mixed mode, sharing)
```

Even though most builds of the JDK use the code for OpnJDK, the builds may vary
depending on how they link various external libraries. Some builds will link the
libraries statically, and some link libraries dynamically. In order to build a completely
contained executable, it is necessary to use a JDK that links libraries statically.
I recommend the
[Microsoft build of OpenJDK](https://learn.microsoft.com/en-us/java/openjdk/download).
Download an LTS version, version 25 or later.

During the installation, when the
*Select Additional Tasks* pane appears, check the
*Sets or overrides JAVA_HOME environment variable the JDK installation directory.*
checkbox. This is required for the `trilliumshowfx` build steps to work properly.

### JavaFX

The JavaFX SDK is available from the 
[JavaFX download page](https://gluonhq.com/products/javafx/). 
Be sure to download the *SDK* and not the *jmods*. You must download the version that matches
your Java version.

### Maven

To check if `maven` is installed, enter the following at a command or PowerShell prompt:

```cmd
mvn --version
```

The simplest way to install `maven` is to use either the 
[chocolatey](https://chocolatey.org/install) or [scoop](https://scoop.sh) installer. Follow
the installation instructions provided on either site.

Then, to install `maven`, enter either of the following at a PowerShell prompt:

```cmd
choco install maven
```

or 

```cmd
scoop install maven
```

### git

To determiine if `git` is already installed, enter the following at a command or PowerShell
prompt:

```cmd
git --version
```

On Windows 11, it is recommended that you install `git` using `winget`. `winget` is installed
automatically when Windows 11 is installed.

The following command line installs `Git for Windows`:

```cmd
winget install --id Git.Git -e --source winget
```

### Wix

[Wix](https://github.com/wixtoolset/wix/releases) is required for building a Windows
installer for `trilliumshowfx`. On the referenced web page, download and install
`wix-cli-x64.msi`.

Then at a command prompt, enter:

```cmd
wix extension add --global WixToolset.Util.wixext/6.0.2
wix extension add --global WixToolset.Ui.wixext/6.0.2
```

changing `6.0.2` to the version of the `wix-cli` that you downloaded.

## Linux

### Debian-based distros

Just enter the following at a terminal prompt:

```bash
sudo apt update
sudo apt install build-essential openjdk-25-jdk maven git
```

Once that is complete, enter the following to ensure that the tools have been installed:

```bash
java --version
maven --version
git --version
```

Make sure that the version reported by `java --version` is at least 25.

#### JavaFX

The JavaFX SDK is available from the 
[JavaFX download page](https://gluonhq.com/products/javafx/). 
Be sure to download the *SDK* and not the *jmods*.

#### JavaFX

The JavaFX SDK is available from the 
[JavaFX download page](https://gluonhq.com/products/javafx/). 
Be sure to download the *SDK* and not the *jmods*. Make sure that you download the version
that matches your Java version.

## Building trilliumshowfx

You can use any IDE that supports Java and Maven. Once you have made source code changes and
tested them within your IDE, run the following at the terminal prompt, based on operating
system:

### Mac OS

```zsh
mvn clean
mvn package
mvn jpackage:jpackage@mac
```

### Windows 11

If this is the first time that you are building Java apps on your Windows system, you will
need to enter the following at a command prompt:

```cmd
cd ~
mkdir &lt;your-java-projects-directory&gt
```

Use `java` or `Projects` or similar for &lt;your-java-projects-directory&gt;

```cmd
cd &lt;your-java-projects-directory&gt;
git clone https://github.com/jimorc/trilliumshowfx.git
cd trilliumshowfx
mvn clean
mvn package
mvn jpackage:jpackage@win
```

### Linux

To be added: an additonal step is required on Linux to build the Flatpak file.

This set of commands deletes all previous build artifacts, compiles the source code and builds
jar files, and finally, creates an installer (DMG for Mac OS, MSI for Windows, and Flatpak for
Linux). On Mac OS, only the DMG installer is created, on Windows, only the MSI installer is
created, and on Linux, only the Flatpak installer is created.

## Pull Requests

If you submit a pull request, please test on all hardware types and operating systems that you
can. Submit a pull request for the Wiki as well.
