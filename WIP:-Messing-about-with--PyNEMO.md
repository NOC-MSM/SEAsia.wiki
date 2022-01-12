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

    setenv JAVA_HOME /Library/Java/JavaVirtualMachines/jdk-17.0.1.jdk/Contents/Home

    python setup.py clean --all
    python setup.py build
    setenv PYTHONPATH /Users/$USER/opt/anaconda3/envs/pynemo/lib/python3.9/site-packages
    python setup.py install

Verify it works:

    pynemo -h

(NB it takes a few minutes for the path to update and the command to be findable)

On ARCHER2:

    cd /work/n01/n01/$USER
    git clone https://github.com/NOC-MSM/PyNEMO.git

    cd PyNEMO
    git checkout master
    #conda env remove --name pynemo
    conda env create -f pynemo_39.yml
    conda activate pynemo

    #export JAVA_HOME=/usr/lib64/jvm/java  # Already set, but in the past has not being set has caused trouble.

    python setup.py clean --all
    python setup.py build
    export PYTHONPATH=/work/n01/n01/$USER/miniconda3/envs/pynemo/lib/python3.9/site-packages:$PYTHONPATH
    python setup.py install

Verify it works:

    pynemo -h


On livljobs8:

    module load anaconda/5-2021
    conda env remove --name pynemo
    conda env create -f pynemo_39.yml

Failed:
```
...
Verifying transaction: done
Executing transaction: done
Installing pip dependencies: \ Ran pip subprocess with arguments:
['/work/jelt/conda-env/pynemo/bin/python', '-m', 'pip', 'install', '-U', '-r', '/vkamino/work/jelt/GitHub/PyNEMO/condaenv.ly662hc9.requirements.txt']
Pip subprocess output:

Pip subprocess error:
/work/jelt/conda-env/pynemo/.tmpofjtgram: line 3: /work/jelt/conda-env/pynemo/bin/python: Permission denied

failed

CondaEnvException: Pip failed
```

Probably need to use miniconda instead of available modules.








----

Subsequent use of PyNEMO build might require explicitly updating the ``PYTHONPATH`` variable. E.g.

    conda activate pynemo3
    export PYTHONPATH=/work/n01/n01/$USER/miniconda3/envs/pynemo3/lib/python3.7/site-packages:$PYTHONPATH
