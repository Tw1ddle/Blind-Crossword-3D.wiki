### Introduction

Blind Crossword 3D is a crossword puzzle game made to enable blind and partially sighted solvers to solve puzzles. The program is voiced using speech engines (SAPI on Windows), and is licensed under the GPLv3.

### Documents and Specifications


"Documentation" //to be built

### Build Instructions


This program is written in portable C++ except for the text to speech component - but this is abstracted from the implementation so that a text to speech engine with similar capabilities could be dropped in for OSX or Linux. 


It has been built with the MSVC compiler but has not been tried with GCC or other compilers, yet. So, for now, here are just the build instructions for Windows.

**Windows**


* Get the Qt 4.8.x libraries for VS 2010 from the [Qt Project homepage](http://qt-project.org/downloads#qt-lib).
* Get Qt Creator found further down [the page](http://qt-project.org/downloads#qt-creator).

* Get the Microsoft Windows SDK. In my case, the Windows 7 SDK includes sapi.h, the speech engine header file used for text to speech. On my system the header can be found here:

> C:\Program Files (x86)\Microsoft SDKs\Windows\v7.0A\Include

* You also need atlcom.h and atlbase.h. Unfortunately these do not come with the Windows 7 SDK. To get it, you should download this:

> Windows Driver Kit Version 7.1.0: http://www.microsoft.com/en-us/download/details.aspx?id=11800



* Phew! Alright, now pull the repo and run the included Qt Creator project file. It may be necessary to tweak paths depending on your setup, but otherwise it will just work.

**Linux**


Todo

**OSX**


Todo

***


### How to contribute to Blind Crossword 3D?

Pull requests, suggestions and other feedback is welcomed. Non-technical feedback emails can be sent via the program itself. Create an issue on the issue tracker if you like. Thanks!

### Screenshots



 Here are some screenshots of the program in action:

![Blind Crossword 3D screenshot0](http://2.bp.blogspot.com/-KkYQlFyJePU/UODMnPxR0HI/AAAAAAAAAHQ/9l_A0-RZvlI/s1200/blindcrossword1.0capture0.jpg)

![Blind Crossword 3D screenshot1](http://2.bp.blogspot.com/-szI8WC9qgIA/UODMo3PMohI/AAAAAAAAAHY/UKBi8ypLXa0/s1200/blindcrossword1.0capture2.jpg)