### Branch names
One development branch for each project:
* codeviewer-master 
* duggasys-master
* playereditor-master

And one development branch in common for all the project:
* develop

Feature and bugfix branches are branched from their respective master 
branches and them merged back when complete.

Bugfixes etc on branches should use the following naming convention:
* bugfix-<namn>-issue# 
* feature-<namn>-issue# 
* hotfix-<namn>-issue# (do we need this?) 

Branching this way can be done by selecting your master in the GitHub client and then typing a new name into the text field used for search. Making some commits and then pressing "publish" to publish the branch on GitHub for everyone to see.

### Procedures
On Friday each week the people responsible for merging in each project meets and performs the merge. Any conflicts (code-wise) are resolved and the results are merged back into master (when the code has been tested) and their development branch (to keep it from going out of date).

Feature or bugfix branches that have not been completed by the merge on Friday are postponed to the next week.