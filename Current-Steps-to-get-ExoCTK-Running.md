[Note: It is often a good practice to set up a new conda environment when attempting to work on various projects that may have version dependencies or idiosyncrasies. A quick way to do that for this project would be: `conda create --name exoctk python=3.5 stsci notebook`.]

Here is the ExoCTK conda channel: https://anaconda.org/ExoCTK/dashboard

To begin, be sure to clone [ExoCTK](https://github.com/ExoCTK/ExoCTK) (and if you are a team member who will be working with the website then [ExoCTKWeb](https://github.com/ExoCTK/ExoCTKWeb) as well). Following the cloning of ExoCTK (and ExoCTKWeb) be sure to run `setup.py install` on both while in your specialized conda environment. 

Following that, we have a few odder steps, for now: 
1) If you are a member of the project at STScI, you may need to add some paths to your .bashrc profile. Feel free to reach out to the team about that if you are having path issues when installing and running things.  
2) You may need to uninstall and re-install scipy. 
3) You will need to run `conda install numba, astroquery`.
4) Finally, run `pip install lmfit` if you do not have it. 

This is up-to-date as of July 2018. It's very likely we will need to update this as we go and dependencies change. 