# 'A Framework to Test AI in Minecraft'
The Generative Design in Minecraft Competition is designed to facilitate the exploration of new possibilities in the realm of 3-dimensional world generation and manipulation. Currently, the competition only has one track: [Settlement Generation](https://github.com/mcgreentn/MCAI/wiki/Settlement-Generation) although we do plan to have more. 

If you are interested in participating, check out the section titled [MCEdit Overview](https://github.com/mcgreentn/MCAI/wiki/MCEdit-Overview) which will explain the framework you must have in order to test and build your agent.

If you want to learn how to make an MCEdit filter (which you submit to the competition for judging), head on over to our [Creating a Filter for MCEdit](https://github.com/mcgreentn/MCAI/wiki/Creating-a-Filter-for-MCEdit) section, which will teach you the basics of MCEdit filters.


# PLEASE NOTE: 
### We are slowly moving over to a new wiki site. Overtime, the information in this wiki may become obsolete. If you need assistance setting up the framework, please don't hesitate to ask in the [discord channel](https://discord.gg/48GMnQRt)

The following section was written by Michael C. Green ([mcgreentn](https://github.com/mcgreentn)) which will help everyone set up the framework on their personal machine.
## First steps
The first thing you need to do is clone this repo to get the latest version of the MCAI Framework. This is an adapted version of the MCEdit-Unified repository [found here](https://github.com/Podshot/MCEdit-Unified), with some extra functionality we added in.

To clone, use the recursive option of the clone command:
`git clone --recursive https://github.com/mcgreentn/GDMC`

After cloning to your computer, there are a few packages you will need to install. We recommend setting up an Anaconda environment specifically for mcedit to run within. To learn how to install Anaconda, look here: [How To Get Anaconda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html). 

_When creating a new environment for anaconda, make sure to use the `python=2.7` parameter. MCEdit and some of the required libraries only run in python 2.7._
Here is an example of creating a new anaconda environment:

`conda create -n py27 python=2.7 anaconda`

To run your anaconda environment, run:
'source activate [name of environment]'

To deactivate your environment, run:
'source deactivate'

We support some additional packages, which you can choose to use and install. This includes:
- keras (and tensorflow)
- scipy
- pytorch
- scikit-learn

To install these:

`conda install keras`

`conda install scipy`

`conda install pytorch torchvision -c pytorch`

`conda install scikit-learn`

## Installing More Packages
You will also need PyOpenGL, numpy, pygame, pyyaml, pillow, and ftputil to run mcedit. Install them inside your conda by running:

`pip install PyOpenGL`

`pip install numpy`

`pip install pygame`

`pip install pyyaml`

`pip install pillow`

`pip install ftputil==3.4`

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