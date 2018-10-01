### Abyss
Start with sparsehash
~~~
git clone https://github.com/sparsehash/sparsehash.git
cd sparsehash
./configure --prefix=/lustre/haven/courses/EPP622-2018Fa/software/sparsehash
make
make install
~~~
It should have a lib and an include directory when it is done.

Now abyss
~~~
wget http://www.bcgsc.ca/platform/bioinfo/software/abyss/releases/2.1.1/abyss-2.1.1.tar.gz
tar xvzf abyss-2.1.1.tar.gz
cd abyss-2.1.1/
mkdir install
./configure --prefix=/lustre/haven/courses/EPP622-2018Fa/software/abyss-2.1.1/install --with-sparsehash=/lustre/haven/courses/EPP622-2018Fa/software/sparsehash
make
make install
~~~
Executables are in /lustre/haven/courses/EPP622-2018Fa/software/abyss-2.1.1/install/bin
