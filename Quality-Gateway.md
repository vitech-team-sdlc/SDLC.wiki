The **Quality Gateway** is an organizational\infrastructure point through which all product code must pass. The intention of having gateway into the SDLC is to trap incorrect code, bugs, as early as possible, thereby preventing incorrect code from passing from the local codebase to a shared codebase. To get through the quality gateway code must satisfy a number of [tests](https://github.com/vitech-team/SDLC/wiki/Test-(Test-case))\requirements. The tests are devised to make sure that the requirement is an accurate statement of the business needs.


Quality Gates:

1. Verification of component versions _(Local)_.
2. Code Compilation _(Local)_.
3. [Small test](https://github.com/vitech-team/SDLC/wiki/Small-test) _(Local)_.
4. Static analysis _(Local)_.
5. [Medium test](https://github.com/vitech-team/SDLC/wiki/Medium-test) _(Local)_. _*Optional if acceptable by 10 minutes rule_
6. Code Compilation _(Remote)_.
7. Static analysis _(Remote)_.
8. [Medium test](https://github.com/vitech-team/SDLC/wiki/Medium-test) _(Remote)_. _*Optional if acceptable by 10 minutes rule_
9. [Large test](https://github.com/vitech-team/SDLC/wiki/Large-test) _(Remote)_.

The main part of Quality gates is located at the local level, so as not to create artificial obstacles to the work of engineers.

Small and medium tests should be run locally by engineers.

Under certain conditions (the stage lasts more\less than 10 minutes), the test can change the classification from **medium** tests to **large** ones.

Position of Quality Gates you can check at the [SDLC](https://github.com/vitech-team/SDLC/wiki/SDLC) page


