This is a working draft of a project development plan for `ExoCTK`. Moving forward, we should try to stick to this process (where applicable) to ensure the code is more robust and the development is better documented.

### Development
Every two weeks, we'll look at our Issues and assign SMALL and REALISTIC tasks for the biweekly sprint, adding them to the relevant project board.

The following meeting, we'll go around and answer the questions:
    1. What did you work on since we last met?
    2. What will you work on until next time?
    3. Is there anything blocking your work today that you need help with?

If there is any new functionality to present, we can do a code review or demo.

### Adding a new subpackage
To add a new subpackage, please take the following steps:

1. Scope the subpackage by creating a new Wiki page here on Github. Describe the source of the code, the stakeholders, and make a detailed list of the **prioritized** deliverables. The team can then discuss and iterate until the functionality is agreed upon. This will document the development and prevent scope creep.

2. The subpackage will be assigned a development lead (and other developers if necessary).

3. The developer(s) should create a new branch on their fork (described here) and issue a WIP pull request (just to get it on the books) with the appropriate subdirectory and modules (described in the scope). 

4. Code, committing early and often! Once the development is done, remove the WIP from the PR.

If a pull request contains any new modules, the PR must include:
    1. a PEP8/257 compliant format with a module-level docstring
    2. a module for `unittest` testing at `ExoCTK/ExoCTK/tests/test_<module_name>`
    3. a Jupyter notebook demonstrating the core functionality at `ExoCTK/ExoCTK/notebooks/`

If a module contains any new classes or functions, the PR must include:
    1. a newly written unit test inside the file `ExoCTK/ExoCTK/tests/test_<module_name>`,
    2. a [numpydoc style](https://numpydoc.readthedocs.io/en/latest/format.html) docstring

5. Assign a reviewer and iterate over changes. Once the review is complete and all tests are passing with Travis, the PR can be merged into `ExoCTK:master`.