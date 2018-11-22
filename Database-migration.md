These are some working notes for the database changes to be made in alpenhorn1 to make it forwards compatible with alpenhorn2

_In:_
* Disperse the `inst` column of ArchiveAcq into the various `%acqinfo` tables
    * This is required
    * The migration is summarised here: [chime-experiment/Infrastructure#21](https://github.com/chime-experiment/Infrastructure/issues/21#issuecomment-407599744)
    * Need to update `ch_util.data_index.Finder.filter_acqs` to join the right `%acqinfo` table (possibly needing shenanigans)
* Missing constraint on ArchiveFileCopy ([#59](https://github.com/radiocosmology/alpenhorn/issues/59))
    * alp1 already assumes this constraint, so this really is an alp1 bug fix
* Add a file size field to ArchiveFileCopy ([#58](https://github.com/radiocosmology/alpenhorn/issues/58))
    * adding the column and having alp1 ignore it is trivial.
* Adding a registered time to the ArchiveFile table ([#56](https://github.com/radiocosmology/alpenhorn/issues/56))
    * adding the column and having alp1 ignore it is trivial.
* Rename mount to something else ([#43](https://github.com/radiocosmology/alpenhorn/issues/43))
    * we can rename the column without having to rename commands/wording
* Add database versioning ([#62](https://github.com/radiocosmology/alpenhorn/issues/62))
    * The proposal was originally here: [chime-experiment/Infrastructure#21](https://github.com/chime-experiment/Infrastructure/issues/21#issuecomment-408268954)
* Drop `n_requests` from ArchiveFileCopyRequest ([#63](https://github.com/radiocosmology/alpenhorn/issues/63))
    * Should be fine to remove. Updated but not otherwise used by `alpenhornd`.  Not used anywhere in `ch_util`.

_Maybe:_
* Change ArchiveFileCopyRequest to not be used to track multiple instances of the same request ([#57](https://github.com/radiocosmology/alpenhorn/issues/57))
    * adding the timestamp columns can be done without problems, assuming alp1 is going to ignore them
    * _**Needs investigation:**_ Not sure if the keying can be changed without modifying how alp1 deals with the table
    * alp1 currently assumes searching for `(file,group_to)` will match only one copy request.
        * maybe we could add `cancelled=0 && completed=0` to get this working?

_Out:_

Nothing, so far.