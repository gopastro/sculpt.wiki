# Introduction
This guide will take you through both installing a virtual machine to handle all of your dependencies (heavily recommended) and getting all of the packages which SCULPT needs to operate. Advanced users may find much of this self-evident, but this aims to be a useful guide even for users who have done similar activities before. This guide is aimed primarily at early users and developers of SCuLPT.

### Virtual Environment

In order to make sure SCULPT works accurately and has all the appropriate versions of the modules on which it depends, it is useful to set up a Virtual Environment to contain and control all of them. When working in this Virtual Environment, you can still access all of your files and directories as normal, but the Python modules you are able to use are determined by the Virtual Environment, not your conventional Python modules. (Big advantage: you aren't going to test a program and have it work only due to some other module you've installed but forgotten about. You're fully aware of what you need to run it!)

1. The first step is to install 'virtualenv'. For pip users (recommended), it's the same as usual:

`$ pip install virtualenv`

for more information on installing virtualenv, see [here.](https://virtualenv.pypa.io/en/latest/installation.html)

2. After you've installed virtualenv, you can create your own personal Virtual Environment. (Upon creation, it makes a directory containing the files related to initialization, so it might be useful to give these new files their own directory.)