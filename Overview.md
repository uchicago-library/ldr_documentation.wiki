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

Once the back-end interface to a collection has been designed, or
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
somewhat in advance by

# The rest of this document is in progress...
