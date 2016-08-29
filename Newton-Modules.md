Newton Module System
========================================
Modules are a way to access software (and other things, but we'll focus on software). [Learn more here](http://modules.sourceforge.net/). Learn more about [modules on Newton here](https://newton.utk.edu/doc/Documentation/ManagingYourEnvironmentWithModules). Lets practice using them.

It is best to do this lesson while logged into the Newton head node or to a compute node (via qrsh). To log in:

~~~{.bash}
ssh username@newlogin.newton.utk.edu
qrsh 
hostname
~~~

The last command should return the name of a newton computer (a latin name like chi or psi followed by a number).

#### Module avail
First, we can list all available modules
~~~{.bash}
$ module avail
~~~

Lots of bioinformatic software! **If you ever need to ask for a piece of software to be installed on Newton, check this list first and make sure its not already installed.** If it isn't, file a help ticket through OIT and specifically mention newton.


Lets reduce to list to examine the python modules.

~~~{.bash}
$ module avail python
~~~

#### Module load

Once you have identified the specific module and (optionally) version that you want to use, load the module:

~~~{.bash}
$ module load python/3.2.1
~~~

If you do not specify the version, module load will automatically load the newest version.


We can check the python version with 
~~~{.bash}
$ python -V
~~~

#### Module list

To see the modules that are currently loaded into your environment, use list:

~~~{.bash}
$ module list
~~~

#### Module switch
To switch versions of a software:

~~~{.bash}
$ module switch python/2.7.3
$ python -V
~~~
