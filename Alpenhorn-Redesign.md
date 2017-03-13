
## Core cleanups
To make it standalone alpenhorn needs a few cleanups:
- Add separate functionality for connecting to a database (use peewee db urls)
- Move table definitions out of ch_util into alpenhorn
- Add extendable types for acquisitions and files.
- Add proper config file system. Needed so the user can specify database connections, logging, as well as extensions to use and how to configure them.
- Tests (unit tests and functional tests)
- Generate list of already imported files solely from the database rather than using file.
- Remove instrument (i.e. `ArchiveInst`) as a core concept. Make CHIME only.
- Add in a version of Finder for use with alpenhorn generic types.''


## Extensions

In order to move the CHIME functionality out of alpenhorn, we need a way to add it back in. The idea is to be able to extend alpenhorn through external packages.

To register an external package we need to list a fully qualified python name in a config file. That name must have a `register` method (e.g. `alpenhorn_chime.register`) that will return a dictionary containing various extension types, transport methods and ways of connecting to the database.

Extension types are for adding new types of acquisition and files. There are done providing a class implementing `AcqInfoBase` or `FileInfoBase` which contains methods for determining if a file is of this type, and setting any required metadata.

How new transport methods will be specified is not yet determined, but we envisage having a routing table in the database of `node_from, node_to, transport_method` triplets, that alpenhorn will use to determine how to move files around. Both HPSS support and BBCP support will probably get moved into extensions (though may be distributed with alpenhorn core).

How database connectivity will be provided is also not determined. This must be one of the first things setup by alpenhorn to allow access to the database for other steps of initialisation.

## Finder
We’ve been thinking about moving a basic version of Finder into alpenhorn, which seems useful and appropriate. One thing that could make that useful would be adding a base class for time stream file types that holds (at a minimum) start and end times for each file. That would allow Finder to do a useful set of searching.