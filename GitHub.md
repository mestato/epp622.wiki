Follow the GUI tutorial

##Command line tutorial
Log onto newton and load git. (Stay on the head node, we'll need internet)
~~~
module load git
~~~

Go to github and and click on the green button "Clone or download" for your new repo. Copy the text. Back on newton
~~~
git clone https://github.com/mestato/hello-world.git
~~~

You now have a hello-world folder
~~~
ls
cd hello-world
ls
cat README.md
~~~

What branch are we on?
~~~
git branch
~~~

Lets create a new branch
~~~
git branch testing
git branch
~~~
Note the star indicates the branch we are on. To get on a new branch we use checkout

~~~
git checkout testing
git branch
~~~

Lets edit the README.md again.

~~~
nano README.md
~~~

We now have a file that is in the modified state. You can see the status of your repo with the status command.
~~~
git status
~~~

We'd like to commit this. You could do this in two steps (git add and then git commit), but lets do it in one for simplicity.
~~~
git commit -a -m "Updated readme to describe project"
git status
~~~

This is great - we've committed our changes locally. However, we want to push those changes upstream to the remote github repo as well. We can do this with

~~~
git push 
~~~
