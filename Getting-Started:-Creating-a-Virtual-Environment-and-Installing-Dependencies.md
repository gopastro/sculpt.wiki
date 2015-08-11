# Introduction
This guide will take you through both installing a virtual machine to handle all of your dependencies (heavily recommended) and getting all of the packages which SCULPT needs to operate. Advanced users may find much of this self-evident, but this aims to be a useful guide even for users who have done similar activities before. This guide is aimed primarily at early users and developers of SCuLPT.

### Virtual Environment

In order to make sure SCULPT works accurately and has all the appropriate versions of the modules on which it depends, it is useful to set up a Virtual Environment to contain and control all of them. When working in this Virtual Environment, you can still access all of your files and directories as normal, but the Python modules you are able to use are determined by the Virtual Environment, not your conventional Python modules. (Big advantage: you aren't going to test a program and have it work only due to some other module you've installed but forgotten about. You're fully aware of what you need to run it!)

1.) The first step is to install 'virtualenv'. For pip users (recommended), it's the same as usual:

`$ pip install virtualenv`

for more information on installing virtualenv, see [here.](https://virtualenv.pypa.io/en/latest/installation.html)

2.) After you've installed virtualenv, you can create your own personal Virtual Environment. (Upon creation, it makes a directory containing the files related to initialization, so it might be useful to give these new files their own directory.) To create your own virtual environment, find the directory you intend to create it in and enter the following into the terminal:

`$ virtualenv name`

Where 'name' is the name of your personal Virtual Environment. For instance, the following is how I initialized my V.E.:

`$ virtualenv astroenv`

Where 'astroenv' is now the name of my virtual environment. 

Now that your Virtual Environment has been created, you should notice a new folder with the name you picked for your Virtual Environment in the directory in which you created it.

3.) To use your Virtual Environment, simply go to the directory which contains your 'name' folder, and initialize it like this:

`$ source name/bin/activate`

For example, if you've named it like I have:

`$ source astroenv/bin/activate`

Now in your terminal, you should see (name) before the regular prompt - for me, it looks like this:

`(astroenv)theodore@theodore-laptop:~$`

You are now operating inside of your Virtual Environment!

### Installing Dependencies

Like many other packages, SCULPT has a number of dependencies - and many of those dependencies rely on each other. A requirements.txt should be included somewhere within the SCULPT package - it should look something like this:

APLpy==1.0

argparse==1.2.1

astrolib.coords==0.39.5

astropy==1.0.3

And so on. Each of these is a Python module which SCULPT requires and the version which is currently supported. As SCULPT grows, these dependencies may change, grow, and shrinks, so it may be useful to do the following periodically.

To install all relevant packages, open your Virtual Environment as described above and while inside of it, input the following:

`$ pip install -r requirements.txt`

Ideally, this should just work. However, as some of these modules rely on each other, if you encounter an error in installing a particular module (typically SciPy or MatPlotLib), you can try to manually install the packages that come after it that you suspect the module in question might need by doing this:

`$ pip install numpy==1.9.2`

This installs version 1.9.2 of NumPy on its own - many of the packages require NumPy, so this might be the solution to some of your errors. An alternative solution would be to move the modules that are large and have many dependencies (again SciPy and MatplotLib) to the bottom of the requirements.txt


### Additional fixes

In order for MatplotLib figures to work appropriately, users should switch their GUI backend to GTKagg. There are guides for this online, but generally should go as:

1.) `$ apt-get install python-gtk2-dev`

2.) `$ ln -sf /usr/lib/python2.7/dist-packages/{glib,gobject,gdk,cairo,gtk-2.0,pygtk.py,pygtk.pth} $VIRTUAL_ENV/lib/python2.7/site-packages`

Additionally, SciPy or MatplotLib might complain about not having a Linear Algebra backend - this is probably a result of running in a fully independent virtual environment. In order to install a single needed backend, you might do:

`$ apt-get install liblapack-dev`

Other packages that you might need should be installed in a similar way. (gfortran for instance should be installed as a fortran compiler for NumPy.)

With all of this, you now have your environment set up to use SCULPT! (See [future page] on how to get the most up-to-date version.)
