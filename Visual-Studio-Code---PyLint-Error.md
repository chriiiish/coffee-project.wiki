If you get the following error:
> pylint(import-error) 
you can fix it by doing:
# from the repository root, open a terminal
# start the virtual environment by running ```dev_start.ps1```
# make sure pylint is installed by running ```pip install pylint```
# run ```pylint --generate-rcfile > .pylintrc ```
# edit .pylintrc: find and uncomment the line ```init-hook='import sys; sys.path.append("<path to folder you module is in>")'```
# save