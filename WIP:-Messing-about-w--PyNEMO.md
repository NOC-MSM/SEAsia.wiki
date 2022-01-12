# Notes setting up PyNEMO on ARCHER2

Install miniconda, as described in ...


Install PyNEMO. (Trying a version of master)

    cd /work/n01/n01/$USER
    git clone https://github.com/NOC-MSM/PyNEMO.git

    cd PyNEMO
    git checkout master-jp
    conda env create -f pynemo_39.yml
    conda activate pynemo3

    # Build and install pynemo
    #export JAVA_HOME=/usr/lib64/jvm/java  # Already set, but in the past has not being set has caused trouble.

    python setup.py clean --all
    python setup.py build
    export PYTHONPATH=/work/n01/n01/$USER/miniconda3/envs/pynemo3/lib/python3.9/site-packages:$PYTHONPATH
    python setup.py install

On mac:

   conda env remove --name pynemo
   conda env create -f pynemo_39.yml
   conda activate pynemo
setenv PYTHONPATH /Users/jeff/opt/anaconda3/envs/pynemo/lib/python3.9/site-packages


On livljobs8:

   module load anaconda/5-2021
   conda env remove --name pynemo
   conda env create -f pynemo_39.yml

Something odd happened where a module seems to already exist. So I removed it and `python setup.py install` again

   rm /work/n01/n01/jelt/miniconda3/envs/pynemo3/share/proj/epsg


Verify it works:

    pynemo -h



----

Subsequent use of PyNEMO build might require explicitly updating the ``PYTHONPATH`` variable. E.g.

    conda activate pynemo3
    export PYTHONPATH=/work/n01/n01/$USER/miniconda3/envs/pynemo3/lib/python3.7/site-packages:$PYTHONPATH
