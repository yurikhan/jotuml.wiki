While expanding the prototype to incorporate edges and edge ends with identity, I realized that our [[data model]] has a fundamental flaw: It loses the type safety.

See, we have three (in the prototype) conceptually different Elements — Vertices, Edges and Edge Ends, connected by a relationship vaguely named References. They have different label structure and different invariants — Vertices and Edges are supposed to only be referenced by Edge Ends; an Edge may never have less than two Ends; and an End always has one Vertex and one Edge. (At this point in prototyping, I only have two-ended Edges, so the invariant is a bit stricter yet.) Deleting a Vertex must delete its corresponding Ends, and then all adjacent Edges, and the opposite Ends of these Edges (but not the Vertices at those Ends). A careless model transformation can easily break these invariants. It can request adding an Edge between two Elements, without having a hard proof that those will be Vertices at run time, and if not, it will cause a runtime error.

Now, one of the reasons I chose Haskell is that it offers strong typing. I definitely don’t want to lose it, because in that case I might as well write in Python.

So, in this post we will aim to get back the type safety.

# Encapsulating the Graph

The underlying data structure, the Graph, is pretty much fixed; we cannot go changing the graph library to add multiple vertex types, edge types, and all kinds of invariants. If we did, we would probably end up reimplementing a relational database engine :)

But we can encapsulate it in our Model, by providing small, provably safe functions for manipulating it and hiding the gory details from the rest of the application. The unit of encapsulation in Haskell is the module; all functions within the module see and can use each other, while cross-module visibility is controlled by export lists.

So, the first step we do is extract the Model to a separate module, and export only the high-level functions taking a Model and Elements as parameters and give a Model as a result.

[8b3def8](https://github.com/yurivkhan/jotuml/commit/8b3def81f40974ec0f5a2944dc5190ec8bd42fc4)

# Monadifying the Model

Implementing the previous step, I had to rewrite the function that produced the initial model — a drawing of a five-vertex star (isomorphic to the five-vertex cycle graph, but drawn that way for aesthetic reasons). One of the inelegant things I had to do was to rely on specific values of element IDs assigned to the vertices and edges — natural numbers starting with 1 and increasing in the order of element addition. This is not normal; a programmer shouldn’t have to guess numbers. A vertex addition function should give the newly assigned ID as its result.

But, in order for these functions to be usable in the Model-View-Controller framework we have set up, all model modifiers must have the type `… -> Model -> Model`. There lies the contradiction.

We solve this by bringing model actions into the State monad. The Model is the state; vertex and edge addition functions return the newly assigned IDs as the result, while other functions return `()`.

This still allows us to chain model actions in the MVC implementation, while solving the issue of building models programmatically.

[d85040c](https://github.com/yurivkhan/jotuml/commit/d85040c2110fc9a8511193a8e1286c78fadf0b5a#L0L96), the `star` function got longer but the logic is clearer.

# Strong-typing the Elements

As you may remember, our `Element` type is a synonym for `G.LNode ElementLabel` (where `G` is the alias by which we import the ), which is a synonym for `(G.Node, ElementLabel)` where `G.Node` is a synonym for `Int`. So, our elements have the type `(Int, ElementLabel)` where `ElementLabel` encodes the concrete element type. This is a value-level distinction, and we want a type-level distinction.

So we add a few `newtype`s that wrap the `Element`, and make all Model functions wrap the Elements they return wherever the concrete type is known (and this is, for now, everywhere), e.g.:

    modelEdges :: Model -> [Edge]
    modelEdges = map Edge . filter isEdge . modelElements

Public functions that took an `Element` as a parameter now take the wrappers as appropriate for each, an unwrap them internally with pattern matching.

We also make a polymorphic function `toElement` in a typeclass named `ElementClass` that removes any wrapper. (Later, when we start adding Namespaces and Generalizables and all kinds of UML metainterfaces, we can add more typeclasses.)

Additionally, we have to change the `HitTest` type from a `Maybe Element` to a tagged union of all wrappers, so that the application code can ask what element is under a specific point, get a type-safe answer and act on it. (The alternative would be to export `ElementClass` extended with a downcast method `fromElement` that would return `Maybe elt` for each instance `elt`; but that would make the application code more complicated.)

The Model is free to wrap and unwrap Elements at will. The rest of the application should not have this freedom, otherwise it can unwrap an `Edge` and rewrap it as `Vertex`. So we don’t export the wrapper data constructors.

[9915d71](https://github.com/yurivkhan/jotuml/commit/9915d715ac52f1ccad1280a97305bebebbb09a6c)

Coding style note: The line-wise diff is quite large and not very well synchronized; this desynchronization is caused by `diff` not seeing any identical lines except blank ones in a long run of changes. A short haddock comment before every function would serve nicely as a diff anchor.