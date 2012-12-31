### Introduction

Blind Crossword 3D is a crossword puzzle game made to enable blind and partially sighted solvers to solve puzzles. The program is voiced using speech engines (SAPI on Windows), and is licensed under the GPLv3.

### Binaries

Github no longer provides a convenient place to put files. For now, binaries will be placed elsewhere in the near future, maybe on Dropbox. They will also be available on the http://www.calendarpuzzles.co.uk/ website.

### How to contribute to Blind Crossword 3D?

Pull requests, suggestions and feedback are all welcomed. The issue tracker is likely to contain plenty of stuff that needs doing and help would be hugely appreciated and encouraged.


Non-technical feedback emails can be sent via the program itself. Or, you can always create an issue on the issue tracker if you like. Thanks!

***

### Documents and Specifications


"Documentation" //to be built
"Explanation and example of file format" //todo

### Build Instructions


This program is written in portable C++ except for the text to speech component - but this is abstracted from the implementation so that a text to speech engine with similar capabilities could be dropped in for OSX or Linux. 


It has been built with the MSVC compiler but has not been tried with GCC or other compilers, yet. So, for now, here are just the build instructions for Windows using Qt Creator and MSVC.

**Windows**


* Get the Qt **4.8.x** libraries for **VS 2010** from the [Qt Project homepage](http://qt-project.org/downloads#qt-lib).
* Get Qt Creator, found further down [the page](http://qt-project.org/downloads#qt-creator).

* Get the MSVC compiler. It ships with Visual Studio. Note that the Professional and Ultimate 2010 versions also include the required atlcom.h and atlbase.h headers mentioned below.

* Get sapi.h, the speech engine header file used for text to speech. This comes with the Microsoft Windows 7 SDK. On my system the header can be found here:

> C:\Program Files (x86)\Microsoft SDKs\Windows\v7.0A\Include

* You also need atlcom.h and atlbase.h. Unfortunately these do not come with the Windows 7 SDK. However, if you have a non-Express version of Visual Studio (also remember, trial downloads are free), these headers may be included. On my system with VS2010 Ultimate, the include files are located at:

> C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\atlmfc\include

An alternative is to get the headers from this free download:

> Windows Driver Kit Version 7.1.0: http://www.microsoft.com/en-us/download/details.aspx?id=11800


* Phew! Alright, now pull the repo and run the included Qt Creator project file. It may be necessary to tweak the settings under the Projects tab on the left pane in the IDE. Possible issues will be remembering to set the compiler to MSVC, and adding the paths for the headers mentioned above to the build environment.

**Linux** Todo

**OSX** Todo

***

### Screenshots

 Here are some screenshots of the program in action:

![Blind Crossword 3D screenshot0](http://2.bp.blogspot.com/-KkYQlFyJePU/UODMnPxR0HI/AAAAAAAAAHQ/9l_A0-RZvlI/s1200/blindcrossword1.0capture0.jpg)

![Blind Crossword 3D screenshot1](http://2.bp.blogspot.com/-szI8WC9qgIA/UODMo3PMohI/AAAAAAAAAHY/UKBi8ypLXa0/s1200/blindcrossword1.0capture2.jpg)