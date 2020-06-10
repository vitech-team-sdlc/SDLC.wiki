**Small tests** execute the code within a single function or module. The focus is on typical functional issues, data corruption, error conditions, and off-by-one mistakes. _Small tests are of short duration, usually running in seconds or less._

**Small Tests** are **Unit Tests** in testing terminology.

They are most likely written by an [SWE](https://github.com/vitech-team/SDLC/wiki/Glossary), less often by a [SWE](https://github.com/vitech-team/SDLC/wiki/Glossary), and hardly ever by [TEs](https://github.com/vitech-team/SDLC/wiki/Glossary). Small tests usually require mocks and faked environments to run. (Mocks and fakes are stubs—substitutes for actual functions—that act as placeholders for dependencies that might not exist, are too buggy to be reliable, or too difficult to emulate error conditions.) [TEs](https://github.com/vitech-team/SDLC/wiki/Glossary) rarely write small tests but might run them when they are trying to diagnose a particular failure. 

The question a small test attempts to answer is, **"Does this code do what it is supposed to do?"**.

_Small Tests are to be running during **test** build phase in **Continuous Integration** pipeline._

**Every test that doesn't require dependency on external resources (file system, database, network, wiremocks, another OS process) is a small one.**