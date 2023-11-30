# Digital collections at UChicago

Intuitively, a collection is a set of objects of interest that have
been curated for use by library patrons, for potential use in
exhibitions, or for potential use in courses offered at the library.
For example, we maintain a
[collection](https://campub.lib.uchicago.edu/) of magazines,
bulletins, newsletters, circulars, etc. that have come out of UChicago
dating from the 1890s to the 1960s.

A digital collection is a collection a significant portion of whose
objects are in the form of computer-readable data, rather than
physical objects.  The collection could consist entirely of digital
files&mdash;such as a webcomic&mdash;or it could consist of a
physical collection plus digital scans of the physical
items&mdash;like a print comic that the library wanted to make
available both in its original form and digitally through the web.

## Digital collections websites

Historically, our digital collections websites have been done as
one-offs at different times over a span of 30+ years.  Some of them
are static websites, some of them are dynamic [PHP applications run
under Apache](https://en.wikipedia.org/wiki/LAMP_(software_bundle)),
some of them are [Flask](https://flask.palletsprojects.com/en/3.0.x/)
applications, and some of them use older/more exotic technologies.

Eventually, every one of our long-running websites reaches the point
where software it crucially relies on is end-of-lifed and the website
needs to be redone, if we want to continue to host it.  This is why
current digital collections work at the DLDC currently involves both
redoing old websites and building new ones.

Our long-term goal is for all of our digital collections websites to
be part of our [main library website](https://www.lib.uchicago.edu),
which is a web application that uses [the Wagtail
CMS](https://wagtail.org/).  The advantage of folding all of our
digital collections pages into our centralized library website is that
when we keep our Wagtail application up to date&mdash;a maintenance
task that we periodically need to do anyway&mdash;we thereby also
automatically keep most parts of it (mostly) up to date, avoiding the
need to go in and perform the costly work of maintaining hundreds of
completely different web applications.  Having one centralized library
website also allows us to easily reuse features between different
collections.

# Division of labor between the back-end and the front-end

Our digital collections websites follow the model of server-side web
application frameworks like [Ruby on Rails](https://rubyonrails.org/),
[Django](https://www.djangoproject.com/), and
[Flask](https://flask.palletsprojects.com/en/3.0.x/), where the
website is in fact an application running on the server and creating
all the HTML to be viewed in the browser on the fly, as opposed to
serving up static HTML files.

A large web application of that kind will typically have two
components: a back-end and a front-end.

## The back-end

The back-end of a digital collections website is the part of the
application that is responsible for retrieving all the data that will
appear in the browser when a user is clicking and scrolling through
the site.  Here are some examples of features that might go into a
back-end interface:

- the app will provide a listing of all the items in a collection by a
  particular author, along with links to the full item record for each
  of these
- the app will provide a listing of all the authors whose works are
  present in the collection, each one containing a link to a listing
  of all the items in a collection by that author
- the app will search for an item record containing a particular
  search string
- etc.
  
Etc.  Those are just two features that might go on such a list, but
designing the full set of backend features means coming up with an
exhaustive list of all the informational queries a user will be able
to perform while using a site, whether they're the result of clicking
on a browse link or typing a search term into a search box.  If the
information needs to come back in some kind of structured way, that
will also be part of the design process.  For instance, is the user
going to be looking at one flat list of links, or are they going to be
looking at something with hierarchical structure, like a list of
lists?

In the context of the digital collections work being done at the DLDC,
we use the term __action__ to refer to the informational queries a
particular back-end performs.

Once the back-end interface for a collection has been designed, or
mostly designed, it falls to our digital collections back-end
developers to implement it.  The details of what that task entails are
somewhat complicated and will be spelled out in [our knowledge graphs
documentation](https://github.com/uchicago-library/ldr_documentation/wiki/Knowledge-Graphs).
But the end result is that the front end of the application is
supplied with code it can run for every type of informational query it
needs to do.

## The front-end

The front end of one of our digital collections websites is the part
of the application that is in charge of creating a user interface in
the browser for the user to click through.  The back-end needs to be
complete and working in order for development on the front-end to
begin, though it is possible for front-end developers to prepare
somewhat in advance by working with dummy content.

The front end code implements the point and click user interface that
patrons see in the browser.  It is responsible for building the
graphical elements in the browser, retrieving the data it is going to
display by running the back-end code, and arranging the data it gets
back for display to the user.  The front-end part of the software is
responsible for answering questions like this:

- when the user goes to a particular URL in the browser, what will
  appear on the page?
- when the user clicks on a given link, what will happen?
- when the user clicks on a given buton, what will happen?
- etc.

# Knowledge Graphs

When we are tasked with either bringing a new or an old collection
into our framework, we need to migrate the metadata for that
collection from its format of origin into our data format.  All of the
metadata for all of our digital collections are stored in a [knowledge
graph](https://en.wikipedia.org/wiki/Knowledge_graph).  We will
provide a more thorough introduction to knowledge graphs in a
[different
document](https://github.com/uchicago-library/ldr_documentation/wiki/Knowledge-Graphs),
but here is a quick sketch.

Notionally, a knowledge graph is a [directed
graph](https://simple.wikipedia.org/wiki/Directed_graph) in the [graph
theory](https://en.wikipedia.org/wiki/Graph_theory) sense of the term,
i.e. a set of boxes connected by arrows.  The boxes (called _nodes_)
have labels, and the arrows between them also have labels.  When an
arrow connects two nodes, the origin node is thought of as a
_subject_, the arrow is thought of as a relation, and the destination
node is thought of as an _object_.  For example, in this graph,
_whales_ is the subject, _are_ is the relation, and _mammals_ is the
object.  (Depending on which reference you are consulting, you may see
these relations referred to as _predicates_.  Same thing.)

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
```



# The rest of this document is in progress...
