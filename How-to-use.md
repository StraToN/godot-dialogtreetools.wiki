## Installation

This project is a plugin for Godot Engine. To install it, you need to open the project which will make use of this plugin and paste the ``assets`` folder into your project's root folder (the one that contains the ``engine.xml`` file).

Then, in Godot open your Project properties and enable the plugin in the list. Refer to the [official documentation](http://docs.godotengine.org/en/latest/tutorials/making_plugins.html#checking-the-results) for other questions.

## Build a Dialog Tree

A Tree must begin with a start node. You can set a name in the start node to differentiate multiple trees. Then, use the various nodes available to build you dialog tree. Read the documentation page of each node:
- [[Start node]]
- [[Group node]]
- [[Jump node]]
- [[Set variable node]]
- [[Condition node]]
- [[Action/Line node]]
- [[Random line node]]
- [[Option node]]
- [[Loop node]]

No need to end a tree with a specific node. The tree parsing function will automatically detect the reach of the end.

### General notes

The (H) button present on some nodes allow the hiding of their sub-parts, in order to save some screen space.
