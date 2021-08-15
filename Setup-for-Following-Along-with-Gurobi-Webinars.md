Test gurobi: 

* `gurobi.sh` in Terminal - [Link](https://www.gurobi.com/documentation/9.1/quickstart_mac/testing_your_license.html)
* After installing gurobi, `no module named Gurobi` when using Jupyter Notebooks - [Link](https://support.gurobi.com/hc/en-us/community/posts/360043806072-no-module-name-gurobipy-)
   * On Mac OS, you will need to open a terminal window, change your current directory to the Gurobi <installdir> (the directory that contains the file setup.py), and issue the following command:
`python setup.py install`
   * python installed in Macintosh HD` -- to navigate to Macintosh HD in terminal use `cd /`