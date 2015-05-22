When you’re working on Python code, the server needs to be restarted every time the code is changed to reload it. To make life easier for developers an **--auto-reload** option is available. It monitors the source code and automatically reloads it if changes are detected.

Here is an example of it’s usage:

`$ ./odoo.py -d DB_NAME --auto-reload`

But this is a Linux-only feature. If you are using Debian/Ubuntu box to run the server, as recommended in Chapter 1, Getting Started with Odoo Development, it should work for you. The pyinotify Python package is required, and it should be installed either through apt-get or pip, as shown here:

`$ sudo apt-get install python-pyinotify # using OS packages`

`$ pip install pyinotify # using pip, possibly in a virtualenv`
