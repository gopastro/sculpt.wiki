#Getting SCULPT

SCULPT can be installed just like most other github projects, and there are a variety of ways to do so. To get it for the first time, and to update it afterwards, users can enter

`pip install git+https://YOURGITUSERNAME@github.com/gopastro/sculpt.git`

into their terminals. This should grab updates when you run it at a later time after more changes have been committed.

Another way to get SCULPT for the first time is:

`$ pip install https://github.com/gopastro/sculpt/zipball/master`

However, to update SCULPT later, users should instead input:

`$ pip install https://github.com/gopastro/sculpt/zipball/master --upgrade`

If you want to edit your source code within sculpt, test it within your virtual environment before committing:

Within your sculpt top level source directory (same directory that has setup.py):

`$ tar --exclude .git -cvO .|gzip > /pathto/sculpt.tar.gz`

and then within your activated virtual environment:

`$(astroenv) pip install /pathto/sculpt.tar.gz --upgrade`