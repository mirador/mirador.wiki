Mirador is provided as an Eclipse project, and it has a number of dependencies:

* [miralib](https://github.com/mirador/miralib): The underlying library that handles the data and all the statistical calculations in Mirador.

* [mui](https://github.com/mirador/mui): This library implements a minimal UI system that Mirador uses to create its widgets and plots.

* [Processing](http://github.com/processing/processing): the processing-core and processing-pdf libraries part of the Processing project are needed to handle the rendering and user interaction, as well as exporting images as pdf files.

These four dependent libraries -miralib, mui, processing-core, and processing-pdf- must be imported into Eclipse, using the Projects from Git option in the import dialog. The Processing repo contains several other projects, but only core and pdf are needed.

