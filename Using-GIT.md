We're going to use git-bash like all the pros do. 

# Installing GIT
- If you're on windows: https://git-scm.com/install/windows
- If you're on mac: https://git-scm.com/install/mac
- If you're on linux: https://git-scm.com/install/linux
- If you want to compile it yourself (if you're at this level, I don't think this guide will be very helpful to you): https://git-scm.com/install/source

# Getting started
Open Git Bash. Navigate to where you want your repository to live. Use: `cd PATHNAME` to go into a file and `cd ..` to go up a level. Use `pwd` to figure out where you are.

Say your file system is like this; you want to navigate into `itchy-projects` and your `pwd` is `documents/`. 
```
documents/
    itchy-projects/
        tutorials/
        foo/
        bar/
    baz/
```
To go into `itchy-projects`, you would either:
```
cd itchy-projects/tutorials/
```
or:
```
cd itchy-projects
cd tutorials
```