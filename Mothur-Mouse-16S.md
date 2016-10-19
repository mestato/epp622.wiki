##16S amplicon data processing

We'll be using [MOTHUR](http://www.mothur.org/) and following [their standard protocol for MiSeq data](http://www.mothur.org/wiki/MiSeq_SOP).

### Set up
Log into head node and start a project directory with our standard structure.
~~~
mkdir mouse16s
cd mouse16s
mkdir raw_data
mkdir analysis
cd raw_data
~~~

Get the tutorial data. This includes the MiSeq runs, a SILVA database of 16S sequences and a mothur-formatted version of the RDP training set. 

Samples are fecal samples from 1 mouse - 5 very early time points and 5 later time points.
~~~
wget http://www.mothur.org/w/images/d/d6/MiSeqSOPData.zip
wget http://www.mothur.org/w/images/9/98/Silva.bacteria.zip
wget http://www.mothur.org/w/images/5/59/Trainset9_032012.pds.zip
~~~

Now we can get an interactive session on newton with qrsh.
