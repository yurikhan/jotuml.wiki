Starting the project, I convinced myself that structuring it in a Model-View-Controller way is a Good Thing. The article [Haskell MVC] by Maciek Makowski explains a possible way to implement MVC in Haskell. MVC subdivides the application in three relatively independent parts: the Model, the View and the Controller.

[Haskell MVC]: http://web.archive.org/web/20110724162023/http://www.mmakowski.com/wiki/tech:haskell_mvc

* The Model is the data structure that represents what we work with, for what it _is_. Data files are snapshots of the Model only.
* The View defines what it _looks like_. It comprises the UI widgets that we use to edit the Model.
* The Controller defines how the application _works_, sets up the event handlers, and drives changes to the Model and the View.

So this post will discuss our Model.

***

In an object-oriented language the issue would not even arise. The UML specification describes in excruciating detail the so-called Metamodel, the model of UML in terms of UML itself. But we cannot directly represent objects and object references in Haskell. So we need to explore another approach.

On the surface, it seems that a UML diagram is a graph. A (directed) graph is a set of vertices <var>V</var> and a set of edges <var>E</var> ⊆ <var>V</var> × <var>V</var>, where the first vertex is the source and the second is the target. So we set us up a graph library and start prototyping.

_Aside: In some graph theory articles (and indeed in the FGL library I’m using), vertices are called nodes. I will actively avoid the term “node”, because it has specific meaning in UML._

Now, an abstract graph does not have any information about where vertices are placed and how edges are routed. To allow us to store this data, the library lets us attach labels to vertices and edges, as long as all vertex labels are of the same type, and all edge labels are of the same type (possibly different from that of vertex labels). For the prototype, each vertex will be labeled with a pair of coordinates, and each edge with a list of such pairs denoting the points of a polyline.

About 3 days and 600 lines later, we have a working [simple graph editor][]. We can left-click on empty areas to add vertices, left-drag from one vertex to another to add edges, middle-drag vertices around, and middle-drag edge ends to reconnect them. We can also right-click and delete vertices and edges. Additionally, left-dragging from a vertex to an empty space creates a bend in the new edge, so that we can see how parallel edges behave.

[simple graph editor]: https://github.com/yurivkhan/jotuml/tree/929548fad30cc985d05e31ae89946f523aa991c8/prototypes

But what we also have is an understanding of the underlying graph library limitation. Namely, vertices have identity (are identified with sequential integer numbers), while edges do not (are represented as pairs of integers denoting the source and target). For us this means even though we can have two edges going from one vertex to another, we cannot conveniently distinguish them. Right-click on one, select “Delete”, both get deleted because they are both named (<var>u</var>, <var>v</var>).

But for some UML diagrams we need precisely this — e.g. in the diagram for the [Composite design pattern][] the Composite both generalizes Component and aggregates a bunch of them, and we want to be able to manipulate the generalization separately from the aggregation.

[Composite design pattern]: http://en.wikipedia.org/wiki/Composite_pattern

We could solve this problem by sticking a unique number into each edge’s label and writing some functions to work with edges by these IDs. But this strikes me as somewhat inelegant. Let’s try another way.

We will apply a graph transformation technique sometimes used for road networks (unfortunately I don’t know the name, it’s kinda between a line graph and a total graph but not exactly either of these): give edges an identity of their own, by turning them into vertices, and adding new edges for each pair of a vertex-vertex and an edge-vertex that correspond to a vertex and edge that were incident in the original graph. (Instead of talking about vertex-vertices, edge-vertices and edges, I will continue calling them vertices, edges and incidences.) Let’s see what that buys us.

* As expected, we now can address each of the edges going between any two vertices by its identifier. This makes our structure a _multigraph with edge identity_, also known as _quiver_.
* We now have to label vertices and edges with a common label type. But that’s no problem as `Either` will help us and at the same time conveniently distinguish vertices from edges.
* Less obviously, since our underlying graph is vertex- and edge-labeled and its edges correspond to incidences in the multigraph, we now get to label incidences. This may prove useful for association ends.
* Additionally, we are no longer limited to exactly one source and one target per edge — we can have any number of incidences of each direction, including but not limited to 0, 1 and 2, so it’s really a _multihypergraph_ where _multi_ refers to parallel edges and _hyper_ to edges connecting more than two vertices. This seems to fit nicely with the notion of <var>n</var>-ary associations in UML, and we would not get this if we went with edge identifiers in labels. We would have to represent the <var>n</var>-ary association diamond as a pseudo-vertex anyway, and maintain an edge for each branch of the association.

But observe that this still does not solve all of our problems, because now we cannot distinguish _incidences_ between any given vertex and edge. And <var>n</var>-ary association could have two or more ends at the same class. For example, a cat exhibition database might have a table `Cat` and another table `Heritage` that linked `child`, `mother` and `father` — here `Heritage` models a ternary association between `Cat`, `Cat` and `Cat`. We have three incidences and two incidence directions — so, by Dirichlet pigeonhole principle, there will be at least two incidences of the same direction.

We shortly ponder an easy way out — can we represent these multiple incidences solely within incidence labels? The alternative is to repeat our trick and give identity to association ends. So what are we to do? If we add vertices for association ends, should we also add vertices for ends of other relationships?

The UML metamodel gives us answers to both questions. It defines a class `AssociationEnd` but no classes for other relationship ends.

Now you might hear a loud click in your head. It looks as if every small thing that has a corresponding class in the metamodel wants to be a vertex in our graph.

Let’s test this hypothesis by choosing something that we really didn’t want to include in the graph proper and hoped to deal with just in labels, but which has a class in the metamodel. Like maybe `Attribute`. I was very tempted to just represent each attribute as a string, lump them in a list, and stow that list into the label for class vertices. Now what do we gain if we make them first-class vertices?

* We get to refer to individual attributes from other graph vertices. For example, we can attach notes, not to the containing class, but directly to the attribute.
* We also can have references from attributes to other vertices. An attribute may refer to classes that are mentioned in its type, so that when/if they are renamed, the attribute text can be updated. (Although this will require us to do some kind of parsing (and probably even language-specific parsing) for attributes and especially operations.)

At this point, it is no longer useful to speak of vertices, edges and incidences (because we can hardly tell if an association end is a vertex or an edge, and because attributes want a direct link to their containing classes). Rather, we have a graph of _elements_ and _references_, where a reference allows one element to refer to another. Elements correspond to classes in the metamodel, while references correspond to relationships.

Finally, there is one more thing. The UML metamodel separates `ModelElement`s and `PresentationElement`s. This refers to the possibility that a single class is presented on several diagrams, or even multiple times on one diagram if it helps readability, and each such presentation can have different options (e.g. one shows all attributes and operations, another shows only the public features, and yet another is collapsed to just the class name). We will adopt this separation by adding presentation elements and referencing them to their respective model elements. (It might seem that presentation elements belongs in the View, but since it is persisted in the model files across sessions, we put them in the Model, too.)

To sum up:

* The Model is a labeled graph of Elements and References.
* Each concrete class descending from the `Element` abstract class in the UML metamodel maps to a kind of Element, represented by a distinct data constructor in the element label type. That data constructor has fields for simple (non-reference) attributes of the metamodel class.
* Associations in the metamodel map to kinds of references, with a distinct data constructor in the reference label type for each. For example, the association `ModelElement +ownedElement * ──◆ 0..1 +namespace Namespace` will be represented as a reference with an `ElementOwnership VisibilityKind Bool` label. Reference directions will be decided upon on a case-by-case basis.
* Presentation elements will be defined as need arises.