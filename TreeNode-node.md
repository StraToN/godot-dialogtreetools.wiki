# TreeNode node

The purpose of the TreeNode custom node is to provide a set of functions allowing the execution of the tree that is defined in the TreeNodeResource attached to it.

## Initialization

Simply add the TreeNode as a child of the node you want to define a dialog tree.

A TreeNode alone is useless: it needs a specific Resource to get its data from. You must therefore create a new TreeNodeResource in the inspector for your TreeNode. TreeNodeResource is a custom resource provided by the plugin.

![My Unicorn](https://github.com/unicorn.png).

Note: as of Godot Engine 2.1, it is not possible to select a custom resource in this combobox, so you have to create a Resource, clic the > button next to it, and attach the addons/tree-tools/TreeNode/TreeNodeResource.gd script to it. It is then considered as a TreeNodeResource. You can also link an existing TreeNodeResource *.tres file instead.

When the TreeNode has a TreeNodeResource attached, you can start building your dialog tree by selecting it in the scene tree.

## Execution

You can connect your game dialog system to a TreeNode by connecting it to the execute() function of the TreeNode.

More documentation is to come on this part as it is not fully designed yet.