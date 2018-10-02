Overview

1. You create a file that describes all the resources that your calculation needs and details on how to execute your programs (a shell script). This file (resource request plus shell script) is called a "job file".

2. You submit the job file to the Grid Engine.

3. The Grid engine will find the requested resources on the compute cluster and will reserve them for you job. If enough resources are not currently free, the Grid Engine will hold your job and periodically check if sufficient resources have become available.

4. Once the required resources have been reserved, the Grid Engine will automatically execute your calculation for you using the shell script that you provide as part of your job file.

5. As the calculation runs, the Grid Engine will save log files for your job.

6. When the calculation is finished, the job will be deleted from the Grid Engine and the resources that it was using will be freed. You can now look at the calculation output for your result.

