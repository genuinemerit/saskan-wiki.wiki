# Technology Stack

Programming language: Python 3.12

GUI engine: PyGame

![](https://i.imgur.com/t2tVbt5.jpg)

Backend data are managed in a SQL database. At present this is implemented using SQLite. A data model is defined in python code; it is used to create all database objects. Upon reaching maturity, the data base engine will likely we tranferred to a more robust database engine, probably Postgres.

Basic bootstrap configuration data is defined in JSON files and there may be a few options, such as location of the SQLite database file, that will be handled as installation options.

Development programming is done in Python3.12 under an anaconda (mamba) virtual environment, using the VS Code editor. The app has not yet reached a point where it can be packaged for distribution, but a Makefile and related scripts are in place to make it easier to build a distribution package.

The GUI is implemented as a desktop app, using the PyGame library. After experimenting with a number of GUI libraries, it was decided that PyGame was the best choice for the project. I have not yet explored the various packages on PyPI that claim to provide pygame-based GUI elements, but it is likely that these will be used in the future if they provide a better user experience.  At this point, there is no intention to convert it to a browser-based app.

A formal ontology was defined to provide a foundational basis for describing data structures, relationships and meanings, but it remains just a curiosity at this point.  The ontology is managed as an OWL structure edited using the Protege editor.

Application code is versioned on public GitHub repository [genuinemerit/saskan-app](https://github.com/genuinemerit/saskan-app). GitHub Issues and Pull Requests are defined, but have not yet been systematically used, to identify, track and fix problems and incidents, and to review migration proposals.

Wiki code is managed in a separate public GitHub repository [genuinemerit/saskan-wiki](https://github.com/genuinemerit/saskan-wiki). The wiki is a static site, generated via markdown files in the repository. The actual wiki part of the repo can be cloned, but not managed remotely because the clone is available only via HTTP and GitHub no longer supports password-based pushes, only key-based SSH.  The repo also hosts pdf files, which iirc were generated from the wiki pages. Those can be managed remotely, though I am not yet sure if it is worth the trouble.

All testing and development takes place on Ubuntu Linux at this time. Hoping to eventually find contributors who can help tweak it as needed for MacOS, Windows and other Linux environments.  The intention is that by developing in pure python under a virtual environment, it will be easy to build a distribution package that works for Windows, MacOS and other Linux environments. The project metadata decribes it as a univeral application.

There is also a public GitHub repo called [genuinemerit/saskan-story](https://github.com/genuinemerit/saskan-story). It hold expository material separate from the app, in particular a Scrivener file that contains the working materials for a novel I am writing which is the basis for the game. This repo also contains artwork and sound files.
