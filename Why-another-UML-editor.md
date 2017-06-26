> Why do you want to build yet another UML editor? Don’t we have enough of these already?

This depends on what we mean by “we”, and what we mean by “enough”.

* We the developers in big enterprisey corporations with rich budgets for tools, do, because our bosses have already settled on a specific tool and bought us a site-wide license.
* We the individual programmers of not-for-profit home projects, do, since we can choose any tool and many of them have community editions that can be used for free.
* But we the developers in not-so-big companies, don’t. We cannot justify to our bosses the need for purchase, and we cannot use the community editions by license terms. We can either use the few completely free ones (which limits our choice severely), or buy licenses out of our pockets (which we’d rather not).

**I want to build a UML tool that is both free as in beer and Free as in speech.**

Additionally, many existing UML editors possess one or more of the following deficiencies:

* _Written in Java._ Written once, run anywhere — or so the legend goes. In my experience, Java applications rarely have the native look and almost never the native feel. They often sport font antialiasing different from what is configured in the system, or none at all.

  **I want my UML editor to look and feel native in my desktop environment (XFCE on GNU/Linux)**, and if I can achieve same on Windows, that’s even better.

* _Written **for** Java._ As a programmer who uses C++ at work, I expect to be able to write function parameters and return values of type `Foo*` or `Foo&` and have that asterisk or ampersand preserved. I expect to be able to mention class template instantiations, `const`, `volatile`, and have all that preserved.

* _Written by programmers, for **non**-programmers._ This refers to the UI pattern employed in many editors: you place a class on the diagram, open its properties dialog, navigate to the Operations tab, add an operation, open its properties dialog, navigate to the Parameters tab, and add each parameter in a grid, selecting each parameter’s type from a dropdown combo box of a thousand types and woe unto you if you haven’t yet got around to adding that class you need for this parameter — sounds familiar? It’s called structural editing, and it supposedly protects you from making syntax errors.

  Guess what, UML is not a programming language that must be correctly and unambiguously parsed by computers. It is a human communication language, and we humans are equipped with pretty versatile parsers that accept non-perfect input. Also, structural editing introduces another syntax layer — one of dialogs and input gestures — which is more _discoverable_ and less _usable_ than plain text-based syntax. But such discoverability is only helpful to users who don’t already know UML, and drags down those who do.

  **I expect UML authoring in a computer program to be no harder than jotting down with a pen on a piece of paper** — click on a free spot in the diagram and immediately start typing the class name, then its attributes and operations, using the UML syntax.

* _Designed for people who get things right from the start._ Ever found yourself having a class with 15 methods and wishing you had created it as an interface? In many editors, your only solution is to recreate it from scratch (or hack the model file), although on paper the only change necessary would be to draw an interface stereotype icon in the top right of the class box.

  **I want small presentation changes to correspond to small editing actions, and I expect changes that affect a certain graphical element to start with a gesture directed at that element.** Edit any text captions (such as class names, attributes and operations) in-site. Right-click class, select “Turn to interface” (or package, or node, or any other entity). Right-click association, select “Turn to dependency” (or generalization, or any other relationship). Right-click association end, select “Aggregation” (composition, navigable, non-navigable). Right-click generalization, select “Reverse”. Everything that can be meaningfully preserved through such transfiguration, should. Everything that cannot, may raise a confirmation box or (better) a warning bar.

***

Below I quickly review the few UML editors that are available in stock Ubuntu repositories.

* **ArgoUML** 0.34: In Java with its characteristic Swing widget style and wrong font antialiasing. Does not allow many C++ types (even when C++ notation is turned on). No easy transfigurations. **Advantages:** writing class attributes and operations kinda works, in-site (but only for one attribute or operation at a time). Also, each class has handles that you can drag to create a relationship without involving the toolbar.

* **Bouml** 4.21: No longer offers a free version. Windows 2000ish look. Modal dialogs galore. On first start, presents a scary initial configuration dialog and asks for a donation. To start working, one has to explicitly create a project, and this attitude (“create project, create class view, then create class diagram”) pervades the whole workflow. Adding a class attribute asks for a name in one modal dialog, then immediately opens attribute properties in another modal dialog. **Advantages:** Proper fonts. Implements interfaces as a stereotype of class. Allows arbitrary strings as attribute and parameter types.

* **Gaphor** 0.15.0: No C++ type expressions. Attributes and operations are edited in a modeless dialog in UML syntax (good), but not in-site (bad). No transfigurations. **Advantages:** In Python with Gtk+ UI.

* **Umbrello** 2.8.5: Structural editing. Can add an attribute or operation via context menu, but cannot edit existing ones without going through the class properties dialog. Interfaces can be transfigured into classes, but not vice-versa. Graphical syntax violations (such as trying to add an association to a note) throws a modal error box. **Advantages:** Native-looking UI. Allows C++ types.

* **UMLet** 11.3: Java, Swing, fonts. No notion of model — just diagramming. **Advantages:** Almost in-site editing (side panel). Very little syntax validation. Transfiguration is possible by copy/pasting attribute/operation definitions from the side panel.

* **draw.io**, free under Apache 2.0 license since 2017-05. No notion of model — just diagramming. No transfigurations. No auto-sizing. **Advantages:** Web application. C++ types work.