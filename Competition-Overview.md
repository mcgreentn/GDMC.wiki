# MCAI Competition
MCAI is a competition designed to explore new possibilities in the realm of 3-dimensional world generation and manipulation. Currently, the competition only has one track: [Settlement Generation](https://github.com/mcgreentn/MCAI/wiki/Settlement-Generation) although we do plan to have more. 

If you are interested in participating, check out the section titled [MCEdit Overview](https://github.com/mcgreentn/MCAI/wiki/MCEdit-Overview) which will explain the framework you must have in order to test and build your agent.

If you want to learn how to make an MCEdit filter (which you submit to the competition for judging), head on over to our [Creating a Filter for MCEdit](https://github.com/mcgreentn/MCAI/wiki/Creating-a-Filter-for-MCEdit) section, which will teach you the basics of MCEdit filters.

## First steps
The first thing you need to do is clone this repo to get the latest version of the MCAI Framework. This is an adapted version of the MCEdit-1 repository found here (link to repo), with some extra functionality we added in.

To clone, use the recursive option of the clone command:
`git clone --recursive https://github.com/mcgreentn/MCAI`

After cloning to your computer, there are a few packages you will need to install. We recommend setting up and activating a [virtualenv](https://pypi.python.org/pypi/virtualenv), which will allow you to simplify development by creating an isolated and barebones Python environment. Anything you install while in virtualenv is active will not affect your system-wide Python installation. Here's how to install and set up virtualenv:

`
cd MCAI
pip install virtualenv
virtualenv ENV
. ENV/bin/activate
`

(Note if you are on Windows, activate your new ENV by running `./ENV/Scripts/activate` instead!)