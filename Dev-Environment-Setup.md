The documents listed below may be useful during the setup or troubleshooting the setup of the repo:

* Use virtualenv

http://docs.python-guide.org/en/latest/dev/virtualenvs/

* Postgis required; Install it if not already installed

https://gist.github.com/mvoto/1885209

* Follow Readme for init

If django error occurs while initializing db:

Fix django gifs error 

https://stackoverflow.com/questions/18643998/geodjango-geosexception-error

* It may be necessary to install GDAL

http://www.kyngchaos.com/software/frameworks

* Install GDAL on Windows

https://sandbox.idre.ucla.edu/sandbox/tutorials/installing-gdal-for-windows

* I also had to use this doc to fix my GDAL install

https://www.alextomkins.com/2017/08/fixing-gdal-geos-django-macos/

* Add DATABASE_URL to your env

I added `export DATABASE_URL=postgresql:///opencivicdata` to my ~/.bash_profile so it is always set.

* Create scrapers

http://docs.opencivicdata.org/en/latest/scrape/new.html
