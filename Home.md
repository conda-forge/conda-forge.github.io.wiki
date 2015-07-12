conda-smithy automates turning a recipe into a feedstock
	https://github.com/conda-forge

conda-build-missing does discovery and build order right
	https://github.com/pelson/conda-build-missing

obvious-CI looks at binstar (anaconda.org!) and builds what needs to be built
	https://github.com/pelson/Obvious-CI

Organization Plan:
One repo per package
One branch per version, named with the full version string (e.g., v0.0.4.post5)
master == latest
If repos want a bleeding-edge master build, call it the dev branch.

Benefits:
Watch the repos you care about -- no chatter from packages that you can’t help build or don’t care about.


Sample repositories to check out
https://github.com/ioos/conda-recipes
https://github.com/SciTools/conda-recipes-scitools


Recipes that should be pulled in to conda-forge

https://github.com/NSLS-II/conda-prescriptions
https://github.com/conda/conda-recipes
 
It would be cool to have a command like download-recipe channel/repo

Interesting recipes to add:
Platform-specific
Numpy-specific

