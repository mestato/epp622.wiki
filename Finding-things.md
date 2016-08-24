Unix: Finding Things
====================
---
> ## Learning Objectives 
>
> *   Use `grep` to select lines from text files that match simple patterns.
> *   Use `find` to find files whose names match simple patterns.
> *   Use the output of one command as the command-line parameters to another command.
> *   Explain what is meant by "text" and "binary" files, and why many common tools don't handle the latter well.

#### Setup
Begin by signing into Newton. 

~~~{.bash}
$ ssh mstaton1@newlogin.newton.utk.edu
~~~

What is the newton head node?
~~~{.bash}
hostname
~~~

Now lets get our own node to use (each person will get a their own little computational allocation)

~~~{.bash}
qrsh -q short*
~~~

What node did you get?
~~~{.bash}
hostname
~~~

We'll be using the same set of data from lesson 2. If you deleted it, thats ok, we can copy it again.

~~~{.bash}
$ mkdir lesson3
$ cd lesson3
$ cp /lustre/projects/staton/teaching/epp622/2/shell-novice-data.zip .
$ unzip shell-novice-data.zip
~~~

The files are in data/users/nelle/writing/haiku.txt

~~~{.bash}
$ cd data/users/nelle/writing
~~~

#### md5sum
What is the md5sum for haiku.txt?

~~~{.bash}
$ md5sum haiku.txt
~~~

Does the addition of a new line change the md5sum? Lets add a line and check.

#### grep
You can guess someone's age by how they talk about search:
young people use "Google" as a verb,
while crusty old Unix programmers use "grep".
The word is a contraction of "global/regular expression/print",
a common sequence of operations in early Unix text editors.
It is also the name of a very useful command-line program.

`grep` finds and prints lines in files that match a pattern.
For our examples,
we will use a file that contains three haikus taken from a
1998 competition in *Salon* magazine. For this set of examples
we're going to be working in the writing subdirectory:

~~~ {.bash}
$ cat haiku.txt
~~~


> ## Forever, or Five Years
>
> We haven't linked to the original haikus because they don't appear to be on *Salon*'s site any longer.
> As [Jeff Rothenberg said](http://www.clir.org/pubs/archives/ensuring.pdf),
> "Digital information lasts forever --- or five years, whichever comes first."

Let's find lines that contain the word "not":

~~~ {.bash}
$ grep not haiku.txt
~~~

Here, `not` is the pattern we're searching for.
It's pretty simple:
every alphanumeric character matches against itself.
After the pattern comes the name or names of the files we're searching in.
The output is the three lines in the file that contain the letters "not".

Let's try a different pattern: "day".

~~~ {.bash}
$ grep day haiku.txt
~~~

This time,
two lines that include the letters "day" are outputted.
However, these letters are contained within larger words.
To restrict matches to lines containing the word "day" on its own,
we can give `grep` with the `-w` flag.
This will limit matches to word boundaries.

~~~ {.bash}
$ grep -w day haiku.txt
~~~

In this case, there aren't any, so `grep`'s output is empty. Sometimes we don't
want to search for a single word, but a phrase. This is also easy to do with
`grep` by putting the phrase in quotes.

~~~ {.bash}
$ grep -w "is not" haiku.txt
~~~

We've now seen that you don't have to have quotes around single words, but it is useful to use quotes when searching for multiple words. It also helps to make it easier to distinguish between the search term or phrase and the file being searched. We will use quotes in the remaining examples.

Another useful option is `-n`, which numbers the lines that match:

~~~ {.bash}
$ grep -n "it" haiku.txt
~~~

Here, we can see that lines 5, 9, and 10 contain the letters "it".

We can combine options (i.e. flags) as we do with other Unix commands.
For example, let's find the lines that contain the word "the". We can combine
the option `-w` to find the lines that contain the word "the" and `-n` to number the lines that match:

~~~ {.bash}
$ grep -n -w "the" haiku.txt
~~~

Now we want to use the option `-i` to make our search case-insensitive:

~~~ {.bash}
$ grep -n -w -i "the" haiku.txt
~~~

Now, we want to use the option `-v` to invert our search, i.e., we want to output
the lines that do not contain the word "the".

~~~ {.bash}
$ grep -n -w -v "the" haiku.txt
~~~

#### man pages (again)
`grep` has lots of other options.
To find out what they are, we can type `man grep`.
`man` is the Unix "manual" command:
it prints a description of a command and its options,
and (if you're lucky) provides a few examples of how to use it.

To navigate through the `man` pages,
you may use the up and down arrow keys to move line-by-line,
or try the "b" and spacebar keys to skip up and down by full page.
Quit the `man` pages by typing "q".



> ## Wildcards {.callout}
>
> `grep`'s real power doesn't come from its options, though; it comes from
> the fact that patterns can include wildcards. (The technical name for
> these is **regular expressions**, which
> is what the "re" in "grep" stands for.) Regular expressions are both complex
> and powerful; if you want to do complex searches, please look at the lesson
> on [the software carpentry website](http://v4.software-carpentry.org/regexp/patterns.html). 
> As a taster, we can
> find lines that have an 'o' in the second position like this:
>
>     $ grep '^.o' haiku.txt
>     You bring fresh toner.
>     Today it is not working
>     Software is like that.
>
> We put the pattern in quotes to prevent the shell
> from trying to interpret it. (If the pattern contained a '\*', for
> example, the shell would try to expand it before running `grep`.) The
> '\^' in the pattern anchors the match to the start of the line. The '.'
> matches a single character (just like '?' in the shell), while the 'o'
> matches an actual 'o'.

#### find
While `grep` finds lines in files,
the `find` command finds files themselves.
Again,
it has a lot of options;
to show how the simplest ones work, we'll use the directory tree shown below.

![File Tree for Find Example](http://swcarpentry.github.io/shell-novice/fig/find-file-tree.svg)

Nelle's `writing` directory contains one file called `haiku.txt` and four subdirectories:
`thesis` (which is sadly empty),
`data` (which contains two files `one.txt` and `two.txt`),
a `tools` directory that contains the programs `format` and `stats`,
and an empty subdirectory called `old`.

For our first command,
let's run `find . -type d`.
As always,
the `.` on its own means the current working directory,
which is where we want our search to start;
`-type d` means "things that are directories".
Sure enough,
`find`'s output is the names of the five directories in our little tree
(including `.`):

~~~ {.bash}
$ find . -type d
~~~
~~~ {.output}
./
./data
./thesis
./tools
./tools/old
~~~

If we change `-type d` to `-type f`,
we get a listing of all the files instead:

~~~ {.bash}
$ find . -type f
~~~
~~~ {.output}
./haiku.txt
./tools/stats
./tools/old/oldtool
./tools/format
./thesis/empty-draft.md
./data/one.txt
./data/two.txt
~~~

`find` automatically goes into subdirectories,
their subdirectories,
and so on to find everything that matches the pattern we've given it.
If we don't want it to,
we can use `-maxdepth` to restrict the depth of search:

~~~ {.bash}
$ find . -maxdepth 1 -type f
~~~
~~~ {.output}
./haiku.txt
~~~

The opposite of `-maxdepth` is `-mindepth`,
which tells `find` to only report things that are at or below a certain depth.
`-mindepth 2` therefore finds all the files that are two or more levels below us:

~~~ {.bash}
$ find . -mindepth 2 -type f
~~~
~~~ {.output}
./data/one.txt
./data/two.txt
./tools/format
./tools/stats
~~~

Now let's try matching by name:

~~~ {.bash}
$ find . -name *.txt
~~~
~~~ {.output}
./haiku.txt
~~~

We expected it to find all the text files,
but it only prints out `./haiku.txt`.
The problem is that the shell expands wildcard characters like `*` *before* commands run.
Since `*.txt` in the current directory expands to `haiku.txt`,
the command we actually ran was:

~~~ {.bash}
$ find . -name haiku.txt
~~~

`find` did what we asked; we just asked for the wrong thing.

To get what we want,
let's do what we did with `grep`:
put `*.txt` in single quotes to prevent the shell from expanding the `*` wildcard.
This way,
`find` actually gets the pattern `*.txt`, not the expanded filename `haiku.txt`:

~~~ {.bash}
$ find . -name '*.txt'
~~~
~~~ {.output}
./data/one.txt
./data/two.txt
./haiku.txt
~~~

> ## Listing vs. Finding {.callout}
>
> `ls` and `find` can be made to do similar things given the right options,
> but under normal circumstances,
> `ls` lists everything it can,
> while `find` searches for things with certain properties and shows them.


> ## Binary Files {.callout}
>
> The commands we have learned find things in text files. Many types
> of data are in binary format, which is more readable for a computer, 
> but not readable for humans. Try to perform a "head" or "tail" command on
> a gzipped file to see an example of what binary looks like when it is
> printed. Other examples of binary files include images, databases and
> some executable software programs.

The Unix shell is older than most of the people who use it. It has
survived so long because it is one of the most productive programming
environments ever created --- maybe even *the* most productive. Its syntax
may be cryptic, but people who have mastered it can experiment with
different commands interactively, then use what they have learned to
automate their work. Graphical user interfaces may be better at the
first, but the shell is still unbeaten at the second. And as Alfred
North Whitehead wrote in 1911, "Civilization advances by extending the
number of important operations which we can perform without thinking
about them."


Attribution
-----------
This material is made available under the [Creative Commons Attribution license](https://creativecommons.org/licenses/by/4.0/legalcode). Much of the material is directly from (or has been adapted from) lessons by [Software Carpentry](http://software-carpentry.org/lessons.html).
