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

## The problem with other data formats

The main reason we store our digital collections metadata as a
knolwedge graph is that doing so allows us to quickly load data from
multiple sources into one place and begin doing queries on it.  Other
database formats, by contrast, would require heavy top-down
engineering on the structure of the database before we could even take
a look at the result of merging data from multiple sources.  Here is a
simple example to illustrate.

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
database, and those data had a different shape, i.e. instead of each
item having a title and publication date it instead had a genre and an
author:

| title      | genre           |          author |
|:----------:|:---------------:|:---------------:|
| The Monk   | horror          |     M. G. Lewis |
| Rhinoceros | absurdist drama | Eugene Ionsesco |

This new arrangement of data would suggest a different schema:

| title                | genre               | author              |
|:--------------------:|:-------------------:|:-------------------:|
| 200-character string | 20-character string | 40-character string |

But now, the relational database won't let us merge our two sources of
data unless we first tell it what the new schema should be.  Should it
be this?

| unique ID | title                | publication date | genre               | author              |
|:---------:|:--------------------:|:----------------:|:-------------------:|:-------------------:|
| number    | 200-character string | calendar date    | 30-character string | 40-character string |

This?

| title                | publication date | genre               | author              |
|:--------------------:|:----------------:|:-------------------:|:-------------------:|
| 200-character string | calendar date    | 30-character string | 40-character string |

Something else?  Determining the appropriate new schema is complex
decision, and different answers make more sense than others in
different situations.

Suppose we go with the first option, i.e. the schema with as many
combined metadata fields as possible.  In that case, our merged data
will look like this:

| unique ID | title           | publication date | genre           | author         |
|:---------:|:---------------:|:----------------:|:---------------:|:--------------:|
| 1         | Erewhon         | 1872             | ??              | ??             |
| 2         | Tristram Shandy | 1767             | ??              | ??             |
| ??        | The Monk        | ??               | horror          | M. G. Lewis    |
| ??        | Rhinoceros      | ??               | absurdist drama | Eugene Ionesco |

But now how do we populate those question mark table cells?  We could
allow cells in our database to be blank, which would be the least
invasive approach from the perspective of retaining the original data,
but it is generally bad software engineering practice and increases
the risk of bugs in our applications.  If we knew enough about the
items we could try to populate those question mark table cells, for
example like this:

| unique ID | title           | publication date | genre           | author          |
|:---------:|:---------------:|:----------------:|:---------------:|:---------------:|
| 1         | Erewhon         | 1872             | satire          | Samuel Butler   |
| 2         | Tristram Shandy | 1767             | romance         | Laurence Sterne |
| 3         | The Monk        | 1796             | horror          | M. G. Lewis     |
| 4         | Rhinoceros      | 1959             | absurdist drama | Eugene Ionesco  |

However, doing so is only possible if:

1) there are library staff who have the necessary domain expertise to
   fill the data in

2) there are little enough data to be filled in by people

Condition (1) is typically unrealistic, especially when the
collections we are working with involve items about which little is
known.  Condition (2) is sometimes met, but this tends to be rare.  If
a collection only has thousands of items in it, it is sometimes
possible to hire domain experts to fill the missing data in, but once
our collections get into the tens or hundreds of thousands of items in
size, manually filling the missing data ceases to be viable.

To sum up, reconciling data from two sources that make different
assumptions about what metadata fields there are in a traditional
database setting is a large, complex, and labor-intensive process that
often involves hard trade-offs and compromises, and different choices
are right or wrong depending on the context.  Rarely is there a clear
way to simply automate it.

## How knowledge graphs help

Now contrast what would happen if the above data were in a knowledge
graph rather than a relational database.  The first thing we would do
is mint a unique identifier for everything in our original database:

| unique ID |                 |
|:---------:|:---------------:|
| 239467    | Erewhon         |
| 398479    | Tristram Shandy |

Assuming those unique identifiers, the original table is then
straightforwardly representable as the following knowledge graph:

```mermaid
flowchart TD
    A[239467] -- title --> B[Erewhon]
    A[239467] -- date --> C[1872]
    D[398479] -- title --> E[Tristram Shandy]
    D[398479] -- date --> F[1767]
```

Now suppose we once again need to merge the collection containing _The
Monk_ and _Rhinoceros_ in.  The first step is just to mint unique
identifiers for those items, which is a process that can be automated:

| unique ID |                 |
|:---------:|:---------------:|
| 439874    | The Monk        |
| 982392    | Rhinoceros      |

Having done that, adding the new data into our knowledge graph is as
simple as adding some boxes and arrows:

```mermaid
flowchart TD
    A[239467] -- title --> B[Erewhon]
    A[239467] -- date --> C[1872]
    D[398479] -- title --> E[Tristram Shandy]
    D[398479] -- date --> F[1767]
    G[439874] -- title --> H[The Monk]
    G[439874] -- genre --> I[horror]
    G[439874] -- author --> M[Lewis]
    J[982392] -- title --> K[Rhinoceros]
    J[982392] -- genre --> L[drama]
    J[982392] -- author --> N[Ionesco]
```

No challenging all-things-considered reasoning in collaboration with
domain experts needed; we just drop the new data in.  Since knowledge
graphs do not require you to define a schema before you insert new
data, adding new data is mostly just a matter of drawing new boxes and
arrows on top of the previous graph, requiring almost no changes to
the previous data.  Now the data from both sources are consolidated
into one place where we can examine them.

Note that this does not mean the above-mentioned conversation about
how to reconcile two different sources of data _never_ needs to
happen.  That labor-intensive work is unavoidable.  It just means that
that deliberation will be deferred to a later stage.  Using knowledge
graphs in the way we use them at the UChicago DLDC means that we do
not have to come up with a general schema that all of our data will
fit before we can start looking at what we have, or running some
exploratory queries.

# RDF

Knowledge graphs are a general-purpose data structure and impose no
constraints on what can inhabit a box or what labels go on arrows.
(In the first example involving the Illiad, we were just making those
rules up as we went along, deciding to give Homer the identifier
`2398471`, deciding to call the authoring relation `author-of`,
deciding to write the year 750 B.C. as the string `750BC`, etc.).
Given that we are working with large amounts of data and that we want
to allow for interoperability between our digital collections, we need
to impose some kind of standard on what labels can go on a subject,
object, and relation.  If we chose not to do so, different knowledge
graphs we created at different times could turn out to be incompatible
with each other, because they were built using inconsistent design
principles.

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
