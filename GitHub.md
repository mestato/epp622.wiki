Follow the GUI tutorial

##Command line tutorial
Log onto newton and load git. (Stay on the head node, we'll need internet)
~~~
module load git
~~~

Go to github and and click on the green button "Clone or download", then select "Use HTTPS". Copy the text. Back on newton
~~~
git clone <copied text>
~~~

You should go ahead and configure your git to know who you are. Fill in your github information (not John Doe ;):
~~~
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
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

This is great - we've committed our changes locally. However, we want to push those changes upstream to the remote github repo as well. We can explore our remote repo set up with the remote command

~~~
git remote -v
~~~

By default, our original repo that we cloned from is called "origin". We can push our new branch to the origin with

~~~
git push origin testing
~~~

You can now view your new branch online.

Lets say we are done making changes to our new branch and want to merge it back into master. We can do this with merge. First we need to get back on the master branch with checkout.
~~~
git checkout master
git branch
~~~

Now we merge
~~~
git merge testing
~~~

Check that the README has changed and that the status is ok.
~~~
cat README.md
git status
~~~

Push the changes up to the master branch
~~~
git push origin master
~~~

Delete testing branch locally and remotely - we don't need it anymore
~~~
git branch -d testing
git push origin --delete testing
~~~

## Notes
To change your default editor
~~~
git config --global core.editor nano
~~~

To not have to type in password everytime, you need to clone with SSH and [set up an SSH key](https://help.github.com/articles/generating-an-ssh-key/)