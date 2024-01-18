# Introduction

A [knowledge graph](https://en.wikipedia.org/wiki/Knowledge_graph) is
a data structure that is useful for capturing a complex network of
relations between entities.  The canonical source of truth for all of
the digital collections metadata at the DLDC is a knowledge graph,
which we host live using a [database management
system](https://www.ibm.com/docs/en/zos-basic-skills?topic=zos-what-is-database-management-system)
called [Mark Logic](https://www.progress.com/marklogic/data-platform).
Mark Logic is a multi-model DBMS with native support for a number of
different NoSQL database types, including knowledge graphs.

# Knowledge graphs, at a high level

Notionally, a knowledge graph is a [labeled, directed
multigraph](https://en.wikipedia.org/wiki/Multigraph#Directed_multigraph_(edges_without_own_identity)),
in the [graph theory](https://en.wikipedia.org/wiki/Graph_theory)
sense of the term—i.e. a set of boxes connected by arrows.  The
boxes (called _nodes_) have labels, and the arrows between them also
have labels.  When an arrow connects two nodes, the origin node is
thought of as a _subject_, the arrow is thought of as a relation, and
the destination node is thought of as an _object_.  For example, in
this graph, _whales_ is the subject, _are_ is the relation, and
_mammals_ is the object.  (Depending on which reference you are
consulting, you may see these relations referred to as _predicates_.
Same thing.)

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
complicated than simple numbers, but it is meant to illustrate how a
knowledge graph can store metadata for an item in a library
collection, with the identifier serving as a proxy for the worldly
entity itself, and arrows to other entities representing relations it
stands in.  The next step in fleshing this example out could be to add
more arrows describing more relations, i.e. more metadata, but it
could also be to mint new a unique identifier for Homer and give him
some metadata:

```mermaid
graph TD;
	3209490--->|written-by| 2398471
	3209490--->|title| Illiad
	3209490--->|translator| Wilson
	2398471--->|author-of| 3209490
	2398471--->|named| Homer
	2398471--->|born| 750BC
```

Perhaps that example conveys how quickly the complexity of a knowledge
graph can mushroom as more and more pieces of information are added.
This example only has two entities in it, each with three metadata
fields, and already we have a visually significant number of arrows
flowing in different directions between different boxes.  A more
realistic example could have tens of thousands of items in it, each
with 30-50 metadata fields, and any number of potential relations
between the entities.

# Why use knowledge graphs

The main reason we store our digital collections metadata as a
knolwedge graph is that doing so allows us to quickly load data from
multiple sources into one place and begin doing queries on it.  Other
database formats, by contrast, would require heavy top-down
engineering on the structure of the database before we could even take
a look at what we had.  Here is a simple example to illustrate.

If we were using a more traditional [relational
database](https://en.wikipedia.org/wiki/Relational_database), we might
start off with a table that looks like this:

| unique ID | title           | publication date |
|:---------:|:---------------:|:----------------:|
| 1         | Erewhon         | 1872             |
| 2         | Tristram Shandy | 1767             |

In a relational database, you can't define a table without defining a
schema, which states the datatype of the data in each column of a
table and says which columns there are going to be:

| unique ID | title                | publication date |
|:---------:|:--------------------:|:----------------:|
| number    | 200-character string | calendar date    |

But now suppose we were asked to incorporate some new data into
database, and that data had a different shape:

| title      | genre           |          author |
|:----------:|:---------------:|:---------------:|
| The Monk   | horror          |     M. G. Lewis |
| Rhinoceros | absurdist drama | Eugene Ionsesco |

Before we can begin incorporating it, we now have to think carefully
about how best to merge these new data into what we had previously.
For example, in our original database, every item was assigned a
unique numeric identifier to serve as a surrogate primrary key.  In
the new collection, nothing has been assigned an identifier.  So when
we bring these new items in, should we create new identifiers for
them?  If so, what should the rule for creating new identifiers be?
If that rule is automated, as it usually is, how can we state it so as
to guarantee that our code won't generate a new identifier that
already existed previously?  Conversely, should we reconcile the new
data with the old data by just eliminating the "unique ID" column
altogether?  Perhaps we don't really need surrogate keys in our
database.

A similar problem arises regarding how to populate genre and author
columns in the original database.  We don't have genre or author data
for _Erewhon_ and _Tristram Shandy_, but if we add these columns into
our new schema, what are we going to populate the /genre/ and /author/
columns with for those two items?

Another way to think of the decision is: when we merge our new data
into our old data, what is the new schema going to be?  This?


| unique ID | title                | publication date | genre | author |
|:---------:|:--------------------:|:----------------:|:-----:|:------:|
| number    | 200-character string | calendar date    |       |        |

Each of these decisions is fairly complex and context-dependent,
varying according to what exactly we are trying to build.  The
sticking point is that a realistic table could large numbers of rows
in it—upwards of hundreds of thousands—that would make it impractical
to perform these adjustments manually.

# RDF

Knowledge graphs are a general-purpose data structure and impose no
constraints about what can inhabit a box or what labels go on arrows.
(In the above examples, we were just making those rules up as we went
along, deciding to give Homer the identifier `2398471`, deciding to
call the authoring relation `author-of`, deciding to write the year
750 B.C. as the string `750BC`, etc.).  Given that we are working with
large amounts of data and that we want to allow for interoperability
between our digital collections, we need to impose some kind of
standard on what labels can go on a subject, object, and relation.  If
we chose not to do so, different knowledge graphs we created at
different times could turn out to be incompatible with each other,
because they were built using inconsistent design principles.

The [Resource Description Framework](https://www.w3.org/RDF/) (RDF) is
a framework that serves exactly such a purpose: it provides rules for
coming up with the labels that go on arrows and in boxes.  RDF allows
a box to have four different types of label, although we only use the
following three:

- literals
- URIs
- blank nodes

A literal is a simple piece of data, like a number or a string, a URI
is a unique identifier, and a blank node is an empty label.  In the
above toy example, `Homer` or `Wilson` would be literals of the
_string_ datatype in English.  Whereas our previous example used
simple numbers as unique identifiers, RDF uses URIs, which look
exactly like URLs you might type into your browser.  But despite their
appearance, these URIs play the same role that the numbers `2398471`
and `3209490` were playing in our toy example.  They are there only to
be unique names that only appear once in the database, so that each
one can represent a particular worldly entity.

The following point is worth stressing: URIs may or may not be
browseable.  A URI that appears in an RDF graph might be a website you
could visit in your browser, but it very well might not.  The RDF
specification does not require that its URIs point at anything or
function as URLs; it only requires that they function as unique names.

## Metadata Vocabularies

### RDF Schema

### Europeana

### Dublin Core

### Premis

## Serialization Formats

### N-Triples

### Turtle

### RDF-XML

## Retrieving Information on Digital Collections

### SparQL

## Validation

### SHACL
