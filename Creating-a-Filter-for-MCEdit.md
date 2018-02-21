**Filters** are python files for MCEdit that, when used, run commands on the given Minecraft world. We failed to find a good text tutorial for filter creation so we have decided to write one here with explicit documentation. If there is one out there, that we failed to find, please contact us and we will add a link to this page!

# The Filter file
A filter file is just a python file placed within the stock-filters folder contained within the root directory of this repo. It has two main requirements, which are described in the following two sections.

## User Input
Filters can take user input (which can be any kind of object) if they contain an **input dictionary**. It should look somewhat like this example:

- `inputs = (
		("Name_Of_Filter", "label"),
		("Material1", alphaMaterials.StoneBricks),
		("Density", (10, 1, 100)),
		("Chance", 10),
)`

In this example, the first entry in the inputs dictionary is just a label, which will be displayed in MCEdit at the top of the filter UI. The 'Material1' entry will allow the user to specify a type of material, with the default being alphaMaterials.StoneBricks. The third entry allows the user to specify an integer value with a default of 10, a minimum of 1, and a maximum of 100. The fourth and final entry is simply an integer input with no restrictions.

## The Perform Function
All filters must have a **perform function**, which is called anytime the filter is called in MCEdit. You can pretty much do anything you want in this function including but not limited to: calling other functions, File I/O, training, testing, building/destroying, evolving, overthrowing governments, etc. The perform function takes three parameters and looks like this:

- `def perform(level, box, options)`

The _level_ parameter is the entirety of the loaded Minecraft world. This object will allow you to query any loaded block in the world. Within MCEdit, filters are run on defined user-selected boxes in the world (in otherwords, a subspace of the entire level). The _box_ parameter holds this object, which allows you to query any block within this space. The _options_ parameter is a dictionary of user input variables, identical to the _inputs_ variable described above.

## And that's it!
Believe it or not, that is all that an MCEdit filter needs to run in MCEdit. After creation, remember to put the file in your MCEdit "stock-filters" folder, and then try it out in game. To refresh your filters in MCEdit, click on any other command on the bottom command bar, then click back on filters. To use a filter, simply reload the filters section by clicking away from it, then clicking back on "filters". Next, select your filter from the list. After filling in selected parameters, and selecting a sizable part of the world, you can run your filter on that part of the world!
