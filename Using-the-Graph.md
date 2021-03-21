# Graph Basics
// insert picture here //

The app consists of several parts. Several components may not be visible until you select the appropriate toolbar option. We call these the different modes you can be in.

We call the background the "canvas".

We call this a "node":
// insert picture here //

We call this an "edge" or "link":
// insert picture here //

## Move Mode
// insert picture here //

Move Node enables you to do two things: move the node, or move the graph (pan).

## Add Mode
// insert picture here //

Add Mode enables the ability to add nodes to your graph.

Once Add Mode is enabled, bring up the bottom drawer to select a machine to add.
// insert picture here //

Different machines will have different popup parameters based on the type of machine.

Click set, and you will now be able to add your node directly to the canvas.

## Select Mode
// insert picture here //

Select Mode has several functions.

Simply left clicking on either an edge or a node will select it. A side panel will appear, and you can adjust parameters for the selected item.

Drawing a rectangle on the canvas in Select Mode will select all **edges and nodes** within the rectangle. A side panel will appear, and you can adjust parameters in bulk.

Drawing a rectangle on the canvas in Select Mode will also allow you to move multiple nodes at once by switching back into Move Mode.

**Pro tip!** Holding `Shift` will temporarily switch you into Move Mode if currently in Select Mode. Letting go of `Shift` will return you to Select Mode.

## Link Mode
// insert picture here //

Entering Link Mode enables you to connect nodes together with edges. By entering Link Mode, the app will automatically highlight which nodes are eligible for connection. Edges represent belts or pipes depending on the connector.

A small panel will appear in the //corner// of the app. Change the type of connection (belt or pipe) and the "Mk" level of the connection.

// insert picture here //

Belts are represented by circles.
// insert picture here //

Pipes are represented by squares.
// insert picture here //

To delete edges, switch to Select Mode and click Delete in the side panel.


# Nav Bar
The nav bar at the top of the app consists of a few important buttons.
* Save menu
  * Covered in [saving the graph](https://github.com/SatisGraphtory/SatisGraphtory/wiki/Saving-the-Graph).
* Settings menu
  * Snap To Grid: snap nodes to an invisible grid for cleaner layouts.
  * Auto-Shuffle Edges: when moving nodes above or below other linked nodes, rearrange the link endpoints so they don't overlap.
* Help menu
  * Contains an abbreviated set of this help, as well as a link back here.