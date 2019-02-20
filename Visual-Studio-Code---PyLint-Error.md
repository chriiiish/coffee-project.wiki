If you get the following error:
> pylint(import-error) 
you can fix it by doing:
1. from the repository root, open a terminal
2. start the virtual environment by running ```dev_start.ps1```
3. make sure pylint is installed by running ```pip install pylint```
4. run ```pylint --generate-rcfile > .pylintrc ```
5. edit .pylintrc: find and uncomment the line ```init-hook='import sys; sys.path.append("<path to folder you module is in>")'```
6. save