
## Alpenhorn Changes
To make it standalone alpenhorn needs a few cleanups:
- Add separate functionality for connecting to a database (use peewee db urls)
- Move table definitions out of ch_util into alpenhorn
- Add extendable types for acquisitions and files.
- Add proper config file system. Needed so the user can specify database connections, logging, as well as extensions to use and how to configure them.
- Tests (unit tests and functional tests)
- Generate list of already imported files solely from the database rather than using file.
- Remove instrument (i.e. `ArchiveInst`) as a core concept. Make CHIME only.
- Add in a version of Finder for use with alpenhorn generic types.''

## Notes

### Extensions

In order to move the CHIME functionality out of alpenhorn, we need a way to add it back in. The idea is to be able to extend alpenhorn through external packages.

To register an external package we need to list a fully qualified python name in a config file. That name must have a `register` method (e.g. `alpenhorn_chime.register`) that will return a dictionary containing various extension types, transport methods and ways of connecting to the database.

Extension types are for adding new types of acquisition and files. There are done providing a class implementing `AcqInfoBase` or `FileInfoBase` which contains methods for determining if a file is of this type, and setting any required metadata. A concrete implementation can be found in `alpenhorn.generic`.

How new transport methods will be specified is not yet determined, but we envisage having a routing table in the database of `(node_from, node_to, transport_method)` triplets, that alpenhorn will use to determine how to move files around. These might be augmented with a params column to allow specifying a set of params to configure individual routes (e.g. ports). This would probably just be a string field (though maybe to be parsed as JSON). Both HPSS support and BBCP support will probably get moved into extensions (though may be distributed with alpenhorn core).

How database connectivity will be provided is also not determined. Note that, this must be one of the first things setup by alpenhorn as it loads to allow access to the database for other steps of initialisation. The essential use case here is that for CHIME we want to be able to use `ch_util.connectdb` to manage the database connection as it takes care of all the tunnelling.


## Removing ArchiveInst

In discussions with Davor it seems that the idea of an instrument doesn't work well with how CHIME-FRB is planning on archiving their data, and so we can probably surmise that it's one of the less generic concepts in alpenhorn. To that end we are proposing to remove it as a core concept for `alpenhorn`. In practice that means removing the table `ArchiveInst` and foreign key `inst` from `ArchiveAcq`. I think this makes sense in the context of allowing extensible acquisition that handle their own metadata. What we would do for CHIME is add `ArchiveInst` into the extension package, and have a foreign key from the relevant metadata tables (e.g. `CorrAcqInfo`, `HKAcqInfo`).

### Finder

We’ve been thinking about moving a basic version of Finder into alpenhorn, which seems useful and appropriate. One thing that could make that useful would be adding a base class for time stream file types that holds (at a minimum) start and end times for each file. That would allow Finder to do a useful set of searching.

### Import List

Currently the list of files already imported by alpenhorn is kept in a file on disk. This file has been somewhat annoying because its path must be site-specific. However, we think all the information in it just duplicates information from the database. This query:

```python
from ch_util import data_index as di

node = di.StorageNode.get(name='scinet_hpss')

q = (di.ArchiveFileCopy.select(di.ArchiveFile.name, di.ArchiveAcq.name)
     .where(di.ArchiveFileCopy.node == node, di.ArchiveFileCopy.has_file == 'Y')
     .join(di.ArchiveFile).join(di.ArchiveAcq))

imported_list = list(q.tuples())
```
fetches everything in a fraction of a second, and could be used to generate the same list.

Any reasons to not do this?

### Testing

We've been trying to have a more thorough test suite for alpenhorn. We've settled on `pytest` as it seems like a very powerful framework for writing tests. The aim is to have both a series of reasonable thorough unit tests, as well as some more holistic functional testing. The former is being written as we slowly add functionality back into alpenhorn, the latter is being written to target the existing CHIME version of alpenhorn, and will be ported to the current version.