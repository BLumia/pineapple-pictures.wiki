Version applied to this wiki:

 - Platform: Windows
 - Version: >= 0.3.0

In 0.3.0 we introduced a simple config dialog for user who wants to tweak some default behavior to fit their own needs, then these personalize settings must have a place to save. In case some people prefer a *portable* installation of this app (prevent to generate app data files inside their user directory), there are also a portable mode for this app.

To make this app generate config file inside the application directory, you need to create a `data` folder inside the root directory where you installed/unzipped the application. After that, you're done :)

This approace is the same as [what VSCode does](https://code.visualstudio.com/docs/editor/portable).