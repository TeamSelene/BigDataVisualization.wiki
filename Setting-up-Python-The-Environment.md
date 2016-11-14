**Downloads and setup**

1. Download & Install Anaconda python 3.5 (https://www.continuum.io/downloads) 
2. Download & Install PyCharm Community Edition (optional, it is the recommended IDE) (https://www.jetbrains.com/pycharm/download/)
3. Install pip
  1. For **Debian** machines:
     * `sudo apt-get install python-tools python-dev build-essentials`
     * `sudo easy-install pip`
  2. For **MacOs**:
     * `brew install pip`
  3. For **Fedora**:   
     * `yum install pip`

**Create an anaconda environment:**

The repository has an `environment.yml` file that contains all the dependencies for our application. 

While in the root of the repo directory, **run**:
 
* `conda env create -f environment.yml`
* `source activate selene`





