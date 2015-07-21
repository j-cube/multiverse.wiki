multiverse API is totally backwards compatible with Alembic, only adding some simple extensions for history management, such as specifying commit messages and selecting revisions.

# loading a multiverse archive

Just load it as every other Alembic archive.
The archive type returned will be `Alembic::AbcCoreFactory::IFactory::kGit`.

```c++
#include <Alembic/Abc/All.h>
#include <Alembic/AbcCoreFactory/All.h>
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
```

# saving a multiverse archive

```c++
#include <Alembic/Abc/All.h>
#include <Alembic/AbcCoreFactory/All.h>
#include <Alembic/AbcCoreGit/All.h>
...
void saveMyArchive(const std::string& archivePathname, const std::string& commitMessage)
{
    Alembic::Abc::OArchive outArchive;
    Alembic::AbcCoreGit::WriteOptions wOptions;

    if (! commitMessage.empty())
        wOptions.setCommitMessage(commitMessage);

    outArchive = Alembic::Abc::OArchive(
        Alembic::AbcCoreGit::WriteArchive(wOptions),
        archivePathname
    );

    ...
}
```

or, using `CreateArchiveWithInfo()`:

```c++
#include <Alembic/Abc/All.h>
#include <Alembic/AbcCoreFactory/All.h>
#include <Alembic/AbcCoreGit/All.h>
...
void saveMyArchive(const std::string& archivePathname, const std::string& commitMessage)
{
    Alembic::AbcCoreGit::WriteOptions wOptions;

    if (! commitMessage.empty())
        wOptions.setCommitMessage(commitMessage);

    Alembic::Abc::OArchive outArchive = Alembic::Abc::CreateArchiveWithInfo(
        Alembic::AbcCoreGit::WriteArchive(wOptions),
        archivePathname,
        "Application Name",
        "extra user description");

    ...
}
```
