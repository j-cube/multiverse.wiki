multiverse API is totally backwards compatible with Alembic, only adding some simple extensions.

# loading a multiverse archive

Just load it as every other Alembic archive.
The archive type returned will be `Alembic::AbcCoreFactory::IFactory::kGit`.

```
#include <Alembic/AbcCoreGit/All.h>
...
void loadMyArchive(const std::string& archivePathname)
{
    Alembic::AbcCoreFactory::IOptions options;
    Alembic::AbcCoreFactory::IFactory factory;
    Alembic::AbcCoreFactory::IFactory::CoreType oType;
    Alembic::Abc::IArchive archive = factory.getArchive(archivePathname, oType, options);
    if (!archive.valid())
    {
        ...
    }
    if (oType != Alembic::AbcCoreFactory::IFactory::kGit)
    {
        // not a multiverse archive (probably an HDF5 or Ogawa one)
    }

    // use the archive data
    ...
}
