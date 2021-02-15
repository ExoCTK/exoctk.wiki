This wiki describes how to use `git` and `GitHub` for making changes to the ExoCTK repository.

The suggested method for contributing software to the ExoCTK project is a workflow that involves forking the `exoctk` repository, developing changes on "feature" branches, and opening pull requests through GitHub. 

Note that the ExoCTK team employs a release-driven `git` workflow, as shown in the following diagram:

 ![git-release-workflow](https://user-images.githubusercontent.com/2250769/52745976-76798080-2fae-11e9-98ed-142d3dac2611.png)

As such, all feature branches should be branched off of and merged back into the `develop` branch.

## Contributing new features or bug fixes

The first question you will have to figure out is whether you should open an issue for this update - if you think that this change will be solving a significant problem or add a significant enhancement to the project then it would be advantageous to open an issue ticket [here](https://github.com/ExoCTK/exoctk/issues). This will allow both individuals and the team as a whole to keep track of the project and our progress as we go. Any appropriate individuals should be assigned to the issue, and a label(s) should be tagged according to [the issue assignment and prioritization guidelines](https://github.com/ExoCTK/exoctk/wiki/Issue-Assignment-and-Prioritization).

Following that, any changes that you want to eventually make to the `develop` branch should be done through the workflow where you create a fork and work on your own branch before submitting those changes to be reviewed through a pull request. Instructions on how to do those things can be found at the [STScI Style Guide for the `git` forking workflow](https://github.com/spacetelescope/style-guides/blob/master/guides/git-workflow.md#forking-workflow).  Note that those instructions are for interacting with git through the command line, however, there are alternatives with graphical user interfaces such as [sourcetree](https://www.sourcetreeapp.com/).  