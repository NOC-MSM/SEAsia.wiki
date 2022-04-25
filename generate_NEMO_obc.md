<!-- WIKIDOC PDFONLY
<h1>###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

Generating open boundary condition files from NEMO parent data
==============================================================

The following describes how to generate open boundary condition files using
NEMO parent data, where you have access to the parent grid files. Specifically,
generating open boundaries on livljobs6 from ORCA0083-N06 hosted on JASMIN.

(Additionally, and optionally, generation of FES2014 tidal boundary data is also described).

* parent data source: ORCA0083-N06 - (T,S,U,V 5-day mean variables)
* Data web viewable at: http://gws-access.ceda.ac.uk/public/nemo/runs/ORCA0083-N06/means/1960/
* Data files readable at e.g.: /gws/nopw/j04/nemo_vol1/ORCA0083-N006/means/1960

* parent data source (harmonic Z,U,V): FES2014 tidal data (optional)
* generation tool: PyNEMO
* parent data on JASMIN. Though use sshfs to mount the disk and run from livljobs6,
since JASMIN machines had memory issues.
* Generate multiple years in yearly blocks.

For the purposes of progress I am going to do the open bcs extraction using
 `install_nrct <http://livyum2/gitlab/NEMO-RELOC/install_nrct.html>`_


Workflow:
=========

* set up sshfs link to parent data on JASMIN
* build parent grid files
* Prepare annual NCML files of forcing data
* Build PyNEMO
* Run PyNEMO (on livljobs)

Also this note describes how to

* Generating harmonic tidal boundary conditions


**UPDATE ME** Alternatively the files generated here can be downloaded from `JASMIN data storage <https://github.com/NOC-MSM/BoBEAS/wiki/JASMIN_data_storage>`_.



Set up sshfs link to parent data on JASMIN
==========================================

Follow James' notes to mount the fileserver over SSHFS https://github.com/jdha/PyNEMO/wiki/SSHFS
If this is successful then the JASMIN files should be listable using e.g. `ls`.

When setup, mount JASMIN as follows. Activate the ssh key agent::

  livljobs6 ~ $
  exec ssh-agent $SHELL
  ssh-add ~/.ssh/id_rsa_jasmin

Make connection in 2 steps::

  livljobs6 $
  ssh -f jelt@jasmin-login1.ceda.ac.uk -L 2221:jasmin-sci1.ceda.ac.uk:22 -N
  sshfs -p 2221 -o transform_symlinks localhost:/gws/nopw/j04/nemo_vol1/public/runs/ORCA0083-N06/ /work/jelt/mount_points/ORCA0083-N06/ -o default_permissions,uid=7051216,gid=26258,umask=022

If this worked, the following should *not* be empty::

  livljobs6 $
  ls /work/jelt/mount_points/ORCA0083-N06/




Build parent grid data
======================

To map parent grid to child grid, the ORCA0083-N06 the vertical and horizontal
grid files are required. These can be fetched and placed into an appropriate
directory::

  $ livljobs6:

  cd /projectsa/accord/
  git clone git@github.com:NOC-MSM/SEAsia.git

  cd SEAsia/START_FILES/OPEN_BOUNDARIES
  wget http://gws-access.ceda.ac.uk/public/nemo/runs/ORCA0083-N06/domain/mesh_hgr.nc
  wget http://gws-access.ceda.ac.uk/public/nemo/runs/ORCA0083-N06/domain/mesh_zgr.nc
  wget http://gws-access.ceda.ac.uk/public/nemo/runs/ORCA0083-N06/domain/mask.nc

  mv mesh_hgr.nc mesh_hgr_src_N06.nc
  mv mesh_zgr.nc mesh_zgr_src_N06.nc
  mv mask.nc mask_src_N06.nc

There was some funny PyNEMO behaviour where the namelist would not accept NCML relabelling
of gdept_0 in the SRC ZGR variables. So rename manually to avert the issue::

  module load anaconda/2.1.0  # Want python2
  ncrename -v gdept_0,gdept_0_old -v gdept_1d,gdept_0 mesh_zgr_src_N06.nc mesh_zgr_src_N06_renamed.nc

Edit the pynemo ``namelist*.bdy`` file to use these grid files::

  sn_src_hgr = './mesh_hgr_src_N06.nc'   !  parent /grid/
  sn_src_zgr = './mesh_zgr_src_N06_renamed.nc'   !  parent
  sn_src_msk = './mask_src_N06.nc'       ! parent



Prepare annual NCML files of forcing data
=========================================

Annual NCML files link together all the parent data, and include the last and
first files from the proceeding and following year to allow time interpolation
at the year ends. These files are prepared annually as PyNEMO is run annually to generate
monthly files.

First yearly folders of data are create, over sshfs to JASMIN, including neighbouring year end files.

Make a place for collecting sym links to parent data::

  mkdir /projectsa/accord/SEAsia/START_FILES/ORCA0083-N06
  cd /projectsa/accord/SEAsia/START_FILES/OPEN_BOUNDARIES

Generate the linked parent files::

  ./sym_link_setup.bsh 1959 2016

Where::

  vi sym_link_setup.bsh

  #!/bin/bash
  # Script to generate annual folders of symbolic linked ORCA data.
  # Source: /gws/nopw/j04/nemo_vol5/jdha/ORCA0083-N006/sym_link_setup
  # Usage: ./sym_link_setup.bsh 1959 2016

  PATH_TO_SYML=/projectsa/accord/SEAsia/START_FILES/ORCA0083-N06
  PATH_TO_NEMO=/work/jelt/mount_points/ORCA0083-N06/means

  for y in $(seq $1 $2)
    do
    cd $PATH_TO_NEMO/$y
    mkdir $PATH_TO_SYML/$y
    for g in T U V I W
      do
      for fn in *d05$g.nc
        do
        ln -s $PATH_TO_NEMO/$y/$fn $PATH_TO_SYML/$y/$fn
      done
    done
    echo $y
  done

  for y in $(seq $1 $2)
    do
    cd $PATH_TO_SYML/$y
    ym1=`expr $y - 1`
    yp1=`expr $y + 1`
    for g in T U V I W
      do
      if [ -e $PATH_TO_NEMO/$ym1/ORCA0083-N06_$ym1\1231d05$g.nc ]; then
        ln -s $PATH_TO_NEMO/$ym1/ORCA0083-N06_$ym1\1231d05$g.nc ORCA0083-N06_$ym1\1231d05$g.nc
      elif [ -e $PATH_TO_NEMO/$ym1/ORCA0083-N06_$ym1\1230d05$g.nc ]; then
        ln -s $PATH_TO_NEMO/$ym1/ORCA0083-N06_$ym1\1230d05$g.nc ORCA0083-N06_$ym1\1230d05$g.nc
      else
        ln -s $PATH_TO_NEMO/$ym1/ORCA0083-N06_$ym1\1229d05$g.nc ORCA0083-N06_$ym1\1229d05$g.nc
      fi
      ln -s $PATH_TO_NEMO/$yp1/ORCA0083-N06_$yp1\0105d05$g.nc ORCA0083-N06_$yp1\0105d05$g.nc
    done
    echo $y
  done

**SOMETHING A BIT MORE CLEVER NEEDS TO BE DONE FOR 2013-2015 SINCE THESE ARE SYMLINKED ON JASMIN**



Now generate the annual NCML files that control the netcdf listings into PyNEMO,
specifying the SSHFS path to the parent files e.g.::

  livljobs6:
  cd /projectsa/accord/SEAsia/START_FILES/OPEN_BOUNDARIES/
  ./ncml_setup.bsh 1959 2012 /projectsa/accord/SEAsia/START_FILES/ORCA0083-N06

This will populate the directory NCML with annual ncml files, that reference netcdf
files accessible over an SSHFS link.

NNote 1967 was a bit odd because of time stamps at year end having a 7 day break.
 Manually fix. Removed sym link from Dec 1966 into 1967 dir::

   livljobs6 NEMO_diag $
   rm /projectsa/accord/SEAsia/START_FILES/ORCA0083-N06/1967/ORCA0083-N06_19661229d05?.nc
   rm /projectsa/accord/SEAsia/START_FILES/ORCA0083-N06/1967/ORCA0083-N06_19680105d05*.nc
   rm /projectsa/accord/SEAsia/START_FILES/ORCA0083-N06/1968/ORCA0083-N06_19671229d05?.nc


Make special modification to 1967 NCML file to spoof 29th Dec 1966 timestamp to
 look like Dec 31st, and the 5th Jan 1968 timestamp to look like 3rd Jan 1968

::
  vi NCML/ORCA0083_N06_1967.ncml
  ...
  <netcdf xmlns="http://www.unidata.ucar.edu/namespaces/netcdf/ncml-2.2">
     <aggregation type="joinExisting" dimName="time_counter" >
       <netcdf xmlns="http://www.unidata.ucar.edu/namespaces/netcdf/ncml-2.2">
         <aggregation type="joinExisting" dimName="time_counter" >
             <!-- Spoof timestamp to look like Dec31th-->
             <netcdf location="/projectsa/accord/SEAsia/START_FILES/ORCA0083-N06/1966/ORCA0083-N06_19661229d05U.nc"  coordValue="536241600" />
         </aggregation>
       </netcdf>
       <netcdf xmlns="http://www.unidata.ucar.edu/namespaces/netcdf/ncml-2.2">
         <aggregation type="joinExisting" dimName="time_counter" >
             <scan location="/projectsa/accord/SEAsia/START_FILES/ORCA0083-N06/1967/"  regExp=".*d05U\.nc$" />
         </aggregation>
       </netcdf>
       <netcdf xmlns="http://www.unidata.ucar.edu/namespaces/netcdf/ncml-2.2">
         <aggregation type="joinExisting" dimName="time_counter" >
             <!-- Spoof timestamp to look like Jan 3rd-->
             <netcdf location="/projectsa/accord/SEAsia/START_FILES/ORCA0083-N06/1968/ORCA0083-N06_19680105d05U.nc"  coordValue="536500800" />
         </aggregation>
       </netcdf>
     </aggregation>
  </netcdf>

  ...






Build PyNEMO
==========

PyNEMO can be run on livljobs6. First build it following e.g. `install_nrct <http://livyum2/gitlab/NEMO-RELOC/install_nrct.html>`_
(the livljobs4 instructions are fine for livljobs6).

Note however that following the build statement you need to ``git checkout`` to
 the ORCA0083 branch. I.e.::

  git clone https://jpolton@bitbucket.org/jdha/nrct.git nrct  # Give jpolton@bitbucket passwd
  git checkout ORCA0083
  cd $WORK/$USER/nrct/Python


Generate PyNEMO namelist files
==============================

Genernate yearly namelist files over a specified range and with a specified destination
directory for the PyNEMO output.
::

  cd /projectsa/accord/SEAsia/START_FILES/OPEN_BOUNDARIES
  ./pynemo_namelist_setup.bsh 1970 1980 /projectsa/accord/SEAsia/INPUTS/OBC/1961-1969/



Running PyNEMO on livljobs
--------------------------

JASMIN didn't have enough memory to complete the dev cycle / debugging (using
global data sets) so I have
rsynced the ``SEAsia/INPUTS`` directory to Liverpool and proceeded from there. (For
my interest: ``$INPUTS = /projectsa/accord/SEAsia/INPUTS/``)::

  cd /projectsa/accord/SEAsia/START_FILES/OPEN_BOUNDARIES

  module load anaconda/2.1.0  # Want python2
  source activate nrct_env
  export LD_LIBRARY_PATH=/usr/lib/jvm/jre-1.7.0-openjdk.x86_64/lib/amd64/server:$LD_LIBRARY_PATH

  pynemo -s namelist_1967.bdy


This should produce a year of monthly files like (here for Jan 1967)::

  SEAsia_bt_bdyT_y1967m01.nc
  SEAsia_bdyT_y1967m01.nc
  SEAsia_bdyU_y1967m01.nc
  SEAsia_bdyV_y1967m01.nc


Copy the files to ARCHER::

  for file in SEAsia_bt_bdyT_y1967*nc; do rsync -uvt $file jelt@login.archer.ac.uk:/work/n01/n01/jelt/SEAsia/INPUTS/OBC/.; done
  for file in SEAsia_bdy[UVT]_y1967*nc; do rsync -uvt $file jelt@login.archer.ac.uk:/work/n01/n01/jelt/SEAsia/INPUTS/OBC/.; done




Or loop over years automatically (E.g.)::

  cd /projectsa/accord/SEAsia/START_FILES/OPEN_BOUNDARIES
  (nrct_env)livljobs6 OPEN_BOUNDARIES $ for y in $(seq 1970 1980)
  > do
  > echo $y
  > pynemo -s namelist_$y.bdy
  > for file in /projectsa/accord/SEAsia/INPUTS/OBC/1961-1969/SEAsia*_bdy?_y${y}m??.nc; do rsync -uvt $file jelt@login.archer.ac.uk:/work/n01/n01/jelt/SEAsia/INPUTS/OBC/.; done
  > done


Or copy all the files across::

  for file in /projectsa/accord/SEAsia/INPUTS/OBC/1961-1969/SEAsia*_bdy?_y19??m??.nc; do rsync -uvt $file jelt@login.archer.ac.uk:/work/n01/n01/jelt/SEAsia/INPUTS/OBC/.   ; done


Generating harmonic TIDAL boundary conditions
=============================================

PyNEMO has to be re-built to generate the tides. This is because I was not smart
enough to embed this changes required into the same branch. Of course this will all
be fixed but for now it is a bit of a hack.

Recall  PyNEMO for 3d fields was build on branch ORCA0083.
Here we build on branch ``Generalise-tide-input``.
Manually set FES as data source in ``Python/pynemo/tide/nemo_bdy_tide3.py``. This requires a hardwired
path to the FES2014 data. (The path for tidal forcing in namelist.bdy is not read. So make the appropriate downloads and path edits if you want to
generate you own tidal harmonic boundaries. Otherwise use the files shared on JASMIN).

Compile pynemo etc as in `install_nrct <http://livyum2/gitlab/NEMO-RELOC/install_nrct.html>`_

In a ``namelist.bdy`` set rimwidth=1 and turn off all the open bcs stuff::

  ln_dyn2d       = .false.               !  boundary conditions for barotropic fields
  ln_dyn3d       = .false.               !  boundary conditions for baroclinic velocities
  ln_tra         = .false.               !  boundary conditions for T and S

Just use::

   ln_tide = .true.

Run (e.g.)::

  pynemo -s namelist_FES14.bdy

Generates::

  coordinates.bdy.nc
  SEAsia_bdytide*rotT*nc

Beware that this ``coordinates.bdy.nc`` has a different rimwidth to the one you want to use.
Delete it straight away so you don't get it mixed up::

  rm coordinates.bdy.nc

Put the new files where they need to be (i.e. where the NEMO ``namelist_cfg`` points)
