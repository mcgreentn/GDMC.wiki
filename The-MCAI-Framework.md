# 'A Framework to Test AI in Minecraft'
The Minecraft Artificial Intelligence Competition Framework (MCAI) is designed to facilitate the exploration of new possibilities in the realm of 3-dimensional world generation and manipulation. Currently, the competition only has one track: [Settlement Generation](https://github.com/mcgreentn/MCAI/wiki/Settlement-Generation) although we do plan to have more. 

If you are interested in participating, check out the section titled [MCEdit Overview](https://github.com/mcgreentn/MCAI/wiki/MCEdit-Overview) which will explain the framework you must have in order to test and build your agent.

If you want to learn how to make an MCEdit filter (which you submit to the competition for judging), head on over to our [Creating a Filter for MCEdit](https://github.com/mcgreentn/MCAI/wiki/Creating-a-Filter-for-MCEdit) section, which will teach you the basics of MCEdit filters.

The following section was written by Michael C. Green ([mcgreentn](https://github.com/mcgreentn)) which will help everyone set up the framework on their personal machine.
## First steps
The first thing you need to do is clone this repo to get the latest version of the MCAI Framework. This is an adapted version of the MCEdit-1 repository [found here](https://github.com/mcedit/mcedit), with some extra functionality we added in.

To clone, use the recursive option of the clone command:
`git clone --recursive https://github.com/mcgreentn/MCAI`

After cloning to your computer, there are a few packages you will need to install. We recommend setting up and activating a [virtualenv](https://pypi.python.org/pypi/virtualenv), which will allow you to simplify development by creating an isolated and barebones Python environment. Anything you install while in virtualenv is active will not affect your system-wide Python installation. MCAI uses _**python 2.7**_, so you will need that version of python on your machine.Here's how to install and set up virtualenv:

`cd MCAI`

`pip install virtualenv`

`virtualenv --python=path/to/python27/file ENV`

`. ENV/bin/activate`

(Note if you are on Windows, activate your new ENV by typing `ENV\Scripts\activate` instead!)

## Installing packages
You will need PyOpenGL, numpy, pygame, and pyyaml to run mcedit. Install them inside your virtualenv by running:

`pip install PyOpenGL`

`pip install numpy`

`pip install pygame`

`pip install pyyaml`

`pip install pillow`

`pip install ftputil`

_From the official mcedit wiki page:_
"Ubuntu Linux users can install the following packages via apt-get to grab all the dependencies easily and install them into the system python. This also downloads all libraries required to build these modules using pip install
`apt-get install python-opengl python-pygame python-yaml python-numpy`
"

If everything was installed correctly, you should now be able to run MCEdit with `python mcedit.py`.

**_IMPORTANT NOTE: mcedit MUST be run with python2.7! It will not work with python 3!_**

## Windows only section
You will also need to install the pypiwin32 package with
`pip install pypiwin32`

## Mac only section
If you are getting a _ValueError: unknown locale: UTF-8 in Python_, edit your bash profile and add these two lines:

`export LC_ALL=en_US.UTF-8`

`export LANG=en_US.UTF-8`

Then remember to reload your profile.