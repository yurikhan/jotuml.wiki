The UML spec defines a root class `Element` and two subclasses, `ModelElement` and `PresentationElement`. The idea is that `ModelElement` descendants specify the semantics, while `PresentationElement` descendants describe presentation. The spec focuses solely on `ModelElement`s and says nothing of `PresentationElement`s except that they have a many-to-many relationship to `ModelElement`s and are otherwise implementation-defined.

Let’s try to define model and presentation element types for a simple undirected multihypergraph editor.

On the semantic side, we have `Vertex`es (bearing text labels), `Edge`s (not further labeled) and `EdgeEnd`s (also not labeled). We treat binary and n-ary edges identically here. The relationships are: `Vertex` 1—* `EdgeEnd` 2…* {ordered}—1 `Edge`.

On the presentation side, each `Vertex` may have zero or more `VertexView`, each positioned at a 2D point (x, y). (We allow vertices without a view and vertices with multiple views; same goes for edges.)

When it comes to `Edge`s, we have two possibilities:
* When an `Edge` has exactly two ends, it can be presented by a `BinaryEdgeView` (storing a list of bend points) and two `EdgeViewEnd`s (with no further info). The `BinaryEdgeView` references the `Edge` and the two `EdgeViewEnd`s. Each `EdgeViewEnd` references the `BinaryEdgeView` and the two particular `VertexView`s the `Edge` connects to. (The invariant is that these `VertexView`s are views of `Vertex`es referenced by the `Edge`’s `EdgeEnd`s.)
* Otherwise, the `Edge` can be presented by an `EdgeDiamondView` (centered at a 2D point) and its `EdgeEnd`s by `EdgeBranchView`s (each storing a list of bends). The `EdgeDiamondView` references the `Edge` and its `EdgeBranchView`s; each `EdgeBranchView` references the `EdgeDiamondView`, its corresponding `EdgeEnd` and a `VertexView` belonging to that `EdgeEnd`’s `Vertex`.

The resulting diagram looks like this:

     ┌────────────────┐
     │ BinaryEdgeView │        ┌─────────────┐
     ├────────────────┤────────│ EdgeEndView │──────────────────────────────┐
     │+bends: [Point] │1      2└─────────────┘*                             │
     ╘════════════════╛               │*                                    │
      _ _ _│*                         │                                     │1
     ¦     │1                         │1        ┌──────────────┐     ┌──────────────┐
     ¦   ┌────┐1               2…*┌───────┐*   1│    Vertex    │1   *│  VertexView  │
    xor  │Edge│───────────────────│EdgeEnd│─────├──────────────┤─────├──────────────┤
     ¦   └────┘                   └───────┘     │+label: String│     |+center: Point│
     ¦_ _ _│1                         │1        ╘══════════════╛     ╘══════════════╛
           │*                         │*                                    │1
    ┌───────────────┐         ┌────────────────┐                            │
    │EdgeDiamondView│1     3…*│ EdgeBranchView │*                           │
    ├───────────────┤─────────├────────────────┤────────────────────────────┘
    |+center: Point │         │+bends: [Point] │
    ╘═══════════════╛         ╘════════════════╛

Next, let’s go over each element’s responsibilities.

## Naming

* A `Vertex` stores a text label that serves as a name.
* The name consists of a stem and a (possibly empty) suffix that makes the name unique.

## Rendering

* A `VertexView` renders its corresponding `Vertex`’s label stem in a box centered at its (x, y).
* A `BinaryEdgeView` renders a polyline, with ends determined by projecting the first and last bends onto the `VertexView`s boundaries, and going through each bend. If no bends are defined, chooses a suitable straight line between the `VertexView`s.
* An `EdgeEndView` is invisible.
* An `EdgeDiamondView` renders a diamond centered at its (x, y).
* An `EdgeBranchView` renders a polyline with ends determined by projecting the first and last bends onto the `EdgeDiamondView` and `VertexView`, and going through each bend. If no bends are defined, chooses a suitable straight line between the `EdgeDiamondView` and `VertexView`.

## Click handling

* Left-clicking a blank space creates a new orphan `VertexView` centered at that point and opens an editor, initially empty.
 * Entering (= typing and pressing Enter) a unique label creates a new `Vertex` and ties it to the `VertexView`.
 * Entering the full label of an existing `Vertex` ties the new `VertexView` to that `Vertex`.
 * Typing three or more letters activates the suggest popup list, containing full labels of existing `Vertex`es starting with the entered prefix. Selecting a label from the list is treated the same way as if it was entered manually.
 * Any clicking outside the editor is equivalent to pressing Enter.
 * Pressing Esc deletes the orphan `VertexView`.
* Left-clicking a `VertexView` places it in edit mode. The initial content of the editor is the current full label of the corresponding `Vertex`.
 * Entering a new label renames the `Vertex`, adding a suffix if necessary to make the name unique.
 * Pressing Esc closes the editor without any changes.
* Deleting the last `VertexView` of a `Vertex` does not delete the `Vertex`.
* Deleting the last `BinaryEdgeView` or `EdgeDiamondView` of an `Edge` does not delete the `Edge`.
* Drags work the same as in the [previous prototype][1], with the new twist that they now have to preserve new model/presentation invariants.

[1]: https://github.com/yurivkhan/jotuml/tree/f342b0bc2c663da41cff4e69551a4dd86cc100cc/prototypes

## Model sidebar

* The sidebar will list all `Vertex`es and `Edge`s, with those without any views grouped separately.
* Dragging a `Vertex` onto a free space will put a corresponding `VertexView` there and, if this is the first `VertexView` for this `Vertex`, add views for all `Edge`s involving that `Vertex` and `Vertex`es whose views are already on the diagram.
* Dragging an `Edge` onto the diagram will add corresponding views. If there is ambiguity as to which `VertexView`s to use, they will be resolved by comparing the sum of distances. There will be feedback before the button is released.
* Deleting an `Edge` will delete all its views, ends and their views.
* Deleting a `Vertex` will delete all its views, ends and their views, collapse `EdgeDiamondView`s with only two branches remaining, and delete `Edge`s with only one end remaining, with all their views, ends and their views.
* Renaming a `Vertex` will update all its views.