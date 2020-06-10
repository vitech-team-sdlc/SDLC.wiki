**Medium tests** are regularly automated and involve a pair or more interacting features. _The focus is on testing the interaction between features_ that call each other or interact directly, usually, we call these nearest neighbor functions. [SETs](https://github.com/vitech-team/SDLC/wiki/Test-(Test-case)) support the development of these tests early in the product cycle as individual features are completed and [SWEs](https://github.com/vitech-team/SDLC/wiki/Test-(Test-case)) are heavily involved in writing, debugging, and maintaining the actual tests. If a medium test fails or breaks, the developer takes care of it autonomously.

In a majority of cases **Medium Tests** reflect **Integration Tests** in testing terminology.

Later in the development cycle, [TEs](https://github.com/vitech-team/SDLC/wiki/Test-(Test-case)) can execute medium tests either manually (in the event the test is difficult or prohibitively costly to automate) or with automation. 

The question a medium test answer is, **"Does a set of near neighbor functions interoperate with each other the way they are supposed to?"**.

For a specific function under test, neighbor function could be : **another component, module, network interface, file system, database, message broker, storage, etc**. In majority of cases medium tests rely on external process running on the same host/VM/container. Good example of external process is docker service running on the same host/VM with test-runner process, what can be utilized by [testcontainers](https://www.testcontainers.org/) framework.

_Medium Tests must be separated from Small Tests in a project structure. They are to be running during **integration-test** build phase in **Continuous Integration** pipeline. Test Coverage tools should have separate reports for Medium Tests._

**It's expected that medium tests shouldn't run longer than 5-10 minutes. Majority of time is usually spent on a dependent processes start, but once they are running - tests should complete fast.**