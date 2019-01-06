## Creating a visual noise resource

Create a `VisualAccidentalNoise` resource:

![New VisualAccidentalNoise](https://user-images.githubusercontent.com/17108460/50739735-ea28b080-11ec-11e9-94ed-2eb17ad36c78.PNG)

Select from the list:

![New VisualAccidentalNoise List](https://user-images.githubusercontent.com/17108460/50739742-088eac00-11ed-11e9-807e-97113b907584.PNG)

The created resource should be visible in the inspector. An empty panel will popup with an empty component. In order to start editing the noise, one should create a main noise component (or load previously created from disk):

![New Component](https://user-images.githubusercontent.com/17108460/50739763-4ee40b00-11ed-11e9-9df6-62b04b0ac070.PNG)

A graph is going to be shown after assigning a component:

![Visual Workbench](https://user-images.githubusercontent.com/17108460/50739778-70dd8d80-11ed-11e9-99d9-f189f19554ac.PNG)

Now add visual nodes by pressing `Add Node` and selecting a node from the popup:

![Simplex Noise](https://user-images.githubusercontent.com/17108460/50739789-88b51180-11ed-11e9-892d-d15e5b4210c9.PNG)

Simply drag output port to `Output` node in order to evaluate the noise. Preview can be toggled on each node.