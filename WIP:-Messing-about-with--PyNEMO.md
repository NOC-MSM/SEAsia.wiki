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

    module load anaconda/3-2018_12
    conda env create -f pynemo_39.yml

permissions issue. Manaully fix `chmod -R u+x /work/jelt/conda-env/pynemo/bin`. 

    source activate pynemo

Then manually pip install the remaining packages: ``pip install pyjnius seawater thredds-crawler``

    export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.312.b07-1.el7_9.x86_64/

    python setup.py build
    export PYTHONPATH=/work/jelt/conda-env/pynemo/lib/python3.9/site-packages:$PYTHONPATH
    python setup.py install

Verify it works:

    pynemo -h


Link in benchmarking resources, and make outputs dir
```

ln -s /work/jdha/PyNEMO/inputs/benchmark /login/jelt/work/GitHub/PyNEMO/inputs/.
mkdir /work/jdha/PyNEMO/outputs

```

Try it out:

```
pynemo -s inputs/namelist_local.bdy
...
/vkamino/work/jelt/GitHub/PyNEMO/pynemo/nemo_bdy_extr_tm3.py:651: RuntimeWarning: invalid value encountered in true_divide
  dst_bdy = (np.nansum(sc_bdy[vn,:,:,:] * dist_wei, 2) /
/vkamino/work/jelt/GitHub/PyNEMO/pynemo/nemo_bdy_extr_tm3.py:676: RuntimeWarning: invalid value encountered in true_divide
  dst_bdy = (np.nansum(dst_bdy.flatten('F')[self.id_121] *
Execution Time: 20.159401178359985
```







----

Subsequent use of PyNEMO build might require explicitly updating the ``PYTHONPATH`` variable. E.g.

    conda activate pynemo3
    export PYTHONPATH=/work/n01/n01/$USER/miniconda3/envs/pynemo3/lib/python3.7/site-packages:$PYTHONPATH


----

# WIP: Tides on the master branch

(livmaz)
1. Build PyNEMO, as above
2. Try running benchmarking:

```
(pynemo) [LIVMAZ:~/GitHub/PyNEMO] jeff% pynemo -s inputs/namelist_local.bdy
Didn't find a proxy environment variable
Traceback (most recent call last):
  File "/Users/jeff/opt/anaconda3/envs/pynemo/bin/pynemo", line 33, in <module>
    sys.exit(load_entry_point('pynemo==0.1.0', 'console_scripts', 'pynemo')())
  File "/Users/jeff/opt/anaconda3/envs/pynemo/lib/python3.9/site-packages/pynemo-0.1.0-py3.9.egg/pynemo/pynemo_exe.py", line 45, in main
    cProfile.runctx("f(x, y)",{'f': profile.process_bdy, 'x': setup_file, 'y': mask_gui}, {}, 'pynemo_stats')
  File "/Users/jeff/opt/anaconda3/envs/pynemo/lib/python3.9/cProfile.py", line 19, in runctx
    return _pyprofile._Utils(Profile).runctx(statement, globals, locals,
  File "/Users/jeff/opt/anaconda3/envs/pynemo/lib/python3.9/profile.py", line 62, in runctx
    prof.runctx(statement, globals, locals)
  File "/Users/jeff/opt/anaconda3/envs/pynemo/lib/python3.9/cProfile.py", line 100, in runctx
    exec(cmd, globals, locals)
  File "<string>", line 1, in <module>
  File "/Users/jeff/opt/anaconda3/envs/pynemo/lib/python3.9/site-packages/pynemo-0.1.0-py3.9.egg/pynemo/profile.py", line 109, in process_bdy
    bdy_ind[grd] = gen_grid.Boundary(bdy_msk, settings, grd)
  File "/Users/jeff/opt/anaconda3/envs/pynemo/lib/python3.9/site-packages/pynemo-0.1.0-py3.9.egg/pynemo/nemo_bdy_gen_c.py", line 77, in __init__
    msk = np.pad(bdy_msk,((1,1),(1,1)), 'constant', constant_values=(-1))
  File "<__array_function__ internals>", line 180, in pad
  File "/Users/jeff/opt/anaconda3/envs/pynemo/lib/python3.9/site-packages/numpy/lib/arraypad.py", line 743, in pad
    pad_width = _as_pairs(pad_width, array.ndim, as_index=True)
  File "/Users/jeff/opt/anaconda3/envs/pynemo/lib/python3.9/site-packages/numpy/lib/arraypad.py", line 518, in _as_pairs
    return np.broadcast_to(x, (ndim, 2)).tolist()
  File "<__array_function__ internals>", line 180, in broadcast_to
  File "/Users/jeff/opt/anaconda3/envs/pynemo/lib/python3.9/site-packages/numpy/lib/stride_tricks.py", line 412, in broadcast_to
    return _broadcast_to(array, shape, subok=subok, readonly=True)
  File "/Users/jeff/opt/anaconda3/envs/pynemo/lib/python3.9/site-packages/numpy/lib/stride_tricks.py", line 348, in _broadcast_to
    it = np.nditer(
ValueError: operands could not be broadcast together with remapped shapes [original->remapped]: (2,2)  and requested shape (0,2)


```