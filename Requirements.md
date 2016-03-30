Mirador is provided as an Eclipse project, and it has a number of dependencies:

* [miralib](https://github.com/mirador/miralib): The underlying library that handles the data and all the statistical calculations in Mirador.

* [mui](https://github.com/mirador/mui): This library implements a minimal UI system that Mirador uses to create its widgets and plots.

* [processing](http://github.com/processing/processing): the processing-core library, part of the programming language and environment [Processing](https://processing.org/), is needed to handle the rendering and user interaction. The processing-pdf library is also used by Mirador, to export images as pdf files.

These dependent libraries -miralib, mui, processing-core, and processing-pdf- must be imported into Eclipse. The Processing repo contains several other projects, but only core and pdf are needed.

