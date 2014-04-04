## Branch names
One development branch for each project:
codeviewer-master, 
duggasys-master, 
playereditor-master

And one development branch in common for all the project:
develop

Feature and bugfix branches are branched from their respective master 
branches and them merged back. 

Bugfixes etc on branches should use the following naming convention:
bugfix-<namn>-issue#, 
feature-<namn>-issue#, 
hotfix-<namn>-issue# (do we need this?), 

## Procedures
On Friday each week the people responsible for merging in each project meets and performs the merge. Any conflicts (code-wise) are resolved and the results are merged back into master (when the code has been tested) and their development branch (to keep it from going out of date).