At this [point][1], we have an editor that handles vertices, ordinary binary edges, and hyperedges; hyperedges are depicted as diamonds with a path (called “branch” internally) going to each adjacent vertex. For the purposes of this post, however, we will fall back to ordinary graph terminology: we will call vertices and diamonds “vertices”, and binary edges and branches “edges”. This is because this post will primarily discuss the presentation, not the semantics.

[1]: https://github.com/yurivkhan/jotuml/commit/3d263554ac5110eb7aa9bbf0c69cddcebf808b35

Up to now, we’ve been representing geometries of edges as lists of polyline vertex points, from end to end. This is a bit redundant: Each end must lie on the border of the vertex it is connected to. We have to maintain this invariant every time we move a vertex by moving the end point of each adjacent edge.

* On the one hand, this gives us theoretical flexibility to attach edges at any point going at any direction.
* On the other hand, the functions `snapHead` and `snapGeometry` only implement center-directed attachment, by taking the snap point to be 10 pixels from the vertex center in the direction of the nearest bend.
* On the third hand (there always seems to be a third hand ☺) next thing we will be implementing substantially non-circular vertices, namely class boxes that size themselves to their contents. For these we would like orthogonal attachment rather than center-directed.

So the idea is to drop the end points and only store bends (straight edges will be represented as empty lists). Let’s see what this buys us and what we have to pay.

* Updates will be simpler — moving a vertex no longer has to update all adjacent edges.
* We will have to recalculate the end points every time we need them:
 * when redrawing;
 * on hit testing.
* When drawing dangling elastic edges (those with a free endpoint), we will have to pass the mouse position since the intermediate model will not store it.
* We won’t have to update the intermediate model when dragging dangling edges.
* We get to implement any attachment strategy we like.
 * The attachment strategy function will take as one argument the vertex, and as another the nearest bend, and return the attachment point on the vertex boundary.
 * We will need to solve the (fairly common) special case of straight edge attachment. In the case of two class boxes standing side by side, there is no unique best solution — any horizontal (or vertical, as appropriate) line within their common range of coordinates is the shortest path.
 * Manually adding a bend to an automatically arbitrarily chosen solution will provide the necessary disambiguation.