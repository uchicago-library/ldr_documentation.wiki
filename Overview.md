# Digital Collections at UChicago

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
files&emdash;such as a webcomic&emdash;or it could consist of a
physical collection plus digital scans of the physical
items&emdash;like a print comic that the library wanted to make
available both in its original form and digitally through the web.

## Digital Collections Websites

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
when we keep our Wagtail application up to date&emdash;a maintenance
task that we periodically need to do anyway&emdash;we thereby also
automatically keep most parts of it (mostly) up to date, avoiding the
need to go in and perform the costly work of maintaining hundreds of
completely different web applications.  Having one centralized library
website also allows us to easily reuse features between different
collections.

# The rest of this document is in progress...
