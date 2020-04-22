**Medium tests** are regularly automated and involve a pair or more interacting features. _The focus is on testing the interaction between features_ that call each other or interact directly, usually, we call these nearest neighbor functions. [SETs](https://github.com/vitech-team/SDLC/wiki/Test-(Test-case)) support the development of these tests early in the product cycle as individual features are completed and [SWEs](https://github.com/vitech-team/SDLC/wiki/Test-(Test-case)) are heavily involved in writing, debugging, and maintaining the actual tests. If a medium test fails or breaks, the developer takes care of it autonomously.

Later in the development cycle, [TEs](https://github.com/vitech-team/SDLC/wiki/Test-(Test-case)) can execute medium tests either manually (in the event the test is difficult or prohibitively costly to automate) or with automation. 

The question a medium test answer is, **"Does a set of near neighbor functions interoperate with each other the way they are supposed to?"**.

**Everything that runs less than 10 minutes is a Medium or Small test.**