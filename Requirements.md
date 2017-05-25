**Requirements/Dependencies for Pinylib**

The recommended python interpreter is python 2.7

There is 5 dependencies pinylib requires to work, these being:

* [pyamf](https://github.com/hydralabs/pyamf)
* [requests](https://github.com/kennethreitz/requests)
* [colorama](https://github.com/tartley/colorama)
* [BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/bs4/doc/ "beautifulsoup4")
* [selenium](http://selenium-python.readthedocs.io/)

In the case of selenium, you will need a [driver](http://selenium-python.readthedocs.io/installation.html#drivers) to be able to communicate with your preferred web browser. Read the [installation documentation](http://selenium-python.readthedocs.io/installation.html).

The modules stated above can be installed through your command terminal i.e. command prompt (for Windows users) or terminal (Linux/Mac users). 

The normal `pip install modulename`, should be the default command to install a module into your existing Python 2.7 installation. e.g. `pip install requests`. Alternatively, *easy_install* can be used to install these modules with e.g. `easy_install colorama`.

Alternatively you could download each module one by one, unpack them and then place them in the root directory of pinylib.

**NOTE:** The terminal, in the event that python is not a default environmental variable on your computer; should be set to the Python 2.7 installation folder (on Windows: C:\Python27\).