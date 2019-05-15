Visual noise is always edited via currently active noise component. The noise component is both a noise node and a graph containing other nodes. To be edited, it has to be added directly or indirectly to `VisualAccidentalNoise` that must have a main component.

Lets say we have a main component containing the following nodes:

![simplex_rose](https://user-images.githubusercontent.com/17108460/50842702-ec674800-136f-11e9-8f49-cee329a982a3.PNG)

Once you have this setup, save the component as `simplex_rose.tscn`:

![save_main_component](https://user-images.githubusercontent.com/17108460/50842706-effacf00-136f-11e9-8178-881969402b04.PNG)

Now in order to include saved component as node, we need to create a new main component, replacing the edited one that was safely saved to disk:

![create_main_component](https://user-images.githubusercontent.com/17108460/50842711-f1c49280-136f-11e9-92b2-c58bdb28a158.PNG)

An empty component with `Output` node will appear. Now we have to add our newly created `simplex_rose.tscn` component node into this one. Press `Add Component` button and browse to load it:

![load_component](https://user-images.githubusercontent.com/17108460/50842715-f2f5bf80-136f-11e9-880e-26de87942c24.PNG)

Once the component is loaded, a special component node will appear. Connect it to output node, and optionally enable preview for that node to see the changes made to it. You can also rename the node itself:

![simplex_rose_component_added](https://user-images.githubusercontent.com/17108460/50842718-f5581980-136f-11e9-96ff-7d866855b0d8.PNG)

Clicking on `Open in Editor` button will allow you to edit the loaded component as before, with ability to go back to a parent or main component:

![component_path](https://user-images.githubusercontent.com/17108460/50842728-fb4dfa80-136f-11e9-92a9-58e03251b552.PNG)

As you may already noticed, in order for the component to be more useful it can define input ports as arguments. For that you need to add special `Input` nodes to the component:

![add_input_node](https://user-images.githubusercontent.com/17108460/50842742-043ecc00-1370-11e9-9aa2-4df1507c411e.PNG)

Add, connect, and rename them like this:

![define_input_nodes](https://user-images.githubusercontent.com/17108460/50842752-09038000-1370-11e9-839d-b2ff65f8c6bb.PNG)

If you go back to the main component now, the edited component node should have named input ports. Other nodes can be connected to these ports, but default values can always be edited alone. Define port values as they were before refactoring:

![component_result](https://user-images.githubusercontent.com/17108460/50842758-0b65da00-1370-11e9-8a11-695423cf3f0d.PNG)

Oftentimes, when you're in a deep experimental noise creation, you don't really care about making your noise modular, but at some point the nodes pile up quickly. While it's possible to create a component node individually, there a way to quickly turn a connected chain of nodes (or selected group of nodes) into a node component. This allows for convenient refactoring of nodes:

![component-make-from-nodes](https://user-images.githubusercontent.com/17108460/57797637-880c2900-7753-11e9-98b8-198fa7f61982.gif)

Other workflows are possible, like creating a new component beforehand and editing it right there.