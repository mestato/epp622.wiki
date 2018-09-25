These are the instructions from [a page online](https://scotch.io/tutorials/how-to-create-an-ssh-shortcut) or just google "ssh shortcut".

In brief, for my Apple laptop, i do this:

Open a terminal (on my own laptop, no logging into the acf or anything)
Type
`cd ~/.ssh`

Create a file called config
`nano config`

Put this in the file:
~~~
Host acf
    HostName duo.acf.tennessee.edu
    User mstaton1
~~~
(Obviously put your own username there)

Change the permissions of the config file

`chmod 600 ~/.ssh/config`