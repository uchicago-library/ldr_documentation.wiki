# Intro

Notionally, a knowledge graph is a [directed
multigraph](https://en.wikipedia.org/wiki/Multigraph#Directed_multigraph_(edges_without_own_identity))
in the [graph theory](https://en.wikipedia.org/wiki/Graph_theory)
sense of the term, i.e. a set of boxes connected by arrows.  The boxes
(called _nodes_) have labels, and the arrows between them also have
labels.  When an arrow connects two nodes, the origin node is thought
of as a _subject_, the arrow is thought of as a relation, and the
destination node is thought of as an _object_.  For example, in this
graph, _whales_ is the subject, _are_ is the relation, and _mammals_
is the object.  (Depending on which reference you are consulting, you
may see these relations referred to as _predicates_.  Same thing.)

```mermaid
graph TD;
    Whales--->|are| Mammals
```

More realistically for a record in a library, you'd have e.g. a book
as the item, and the book would have properties representing its
metadata.  The customary first move in this case would be to mint a
unique identifier for the book.  You might think you could refer to a
book by its title, but that ends up being problematic in practice,
because many books have multiple alternate titles, or the same book
could have a different title depending on which country it was
released in (think [Harry Potter and the Sorcerer's
Stone](https://www.amazon.com/Harry-Potter-Sorcerers-Stone-Rowling/dp/059035342X)
vs. [Harry Potter and the Philosopher's
Stone](https://www.amazon.com/Harry-Potter-Philosophers-Stone-Rowling/dp/1408855658)).
Many items have alternate titles in different lanugages.  Etc.  By
minting a unique identifier for each item, that unique identifier can
stand in for the entity itself in our database.

To take one example, suppose we're looking at a particular English
translation of the _Illiad_.  We might mint the numeric identifier
`3209490` to refer to that work, and then encode some basic
information about it in the form of this graph:

```mermaid
graph TD;
	3209490--->|author| Homer
	3209490--->|title| Illiad
	3209490--->|translator| Wilson
```

This isn't a fully realistic example, given that the unique
identifiers we actually use in our digital collections are more
complicated than simple numbers, but it is meant to give a simple
illustration of how a knowledge graph can store metadata for an item
in a library collection, with the identifier serving as a proxy for
the worldly entity itself, and arrows to other entities representing
relations it stands in.  The next step to fleshing this example out
could be to add more arrows describing more relations, i.e. more
metadata, but it could also be to mint new a unique identifier for
Homer and give him some metadata:

```mermaid
graph TD;
	3209490--->|written-by| 2398471
	3209490--->|title| Illiad
	3209490--->|translator| Wilson
	2398471--->|author-of| 3209490
	2398471--->|named| Homer
	2398471--->|born| 750BC
```

Perhaps that example starts to convey how quickly the complexity of a
knowledge graph can mushroom as more and more pieces of information
are added.  This example only has two entities in it, each with three
metadata fields, and already there are multiple arrows
