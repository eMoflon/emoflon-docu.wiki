## Always work with branches AND never just pull!

While git is really cool to work with, we experienced several times in the past that working exclusively on the master (i.e., pull-edit-push) may cause a lot of damage. 
Therefore, as eMoflon developers, we should implement the following procedure for working safely with the code base:
I will use may abbreviated name (rkluge) and a fictious issue with number 934 (which can be refered to as #934 in commits, etc.).

1. Switch to the master (```git checkout master```, in Eclipse: Team->Switch to->master)
1. Fetch the most recent state of all branches (```git fetch origin```, in Eclipse: Team->Fetch from Upstream)
1. (If necessary), merge the changes into your local *master* (```git merge origin/master```, in Eclipse: Team->Merge...->origin/master)
1. Create a new *topic branch* to work on issue #934. Please always insert your name into the branch name (```git checkout -b rkluge-issue934```; in Eclipse: Team->Switch to...->New branch)
1. Perform your changes
 * You may save 

## Handling long paths in Windows

If you cannot checkout a workspace due to excessive path lengths, try:

    git config core.longpaths true