By Chris Sullivan:

The compiled binaries for MCSrc are in fair_install_ROOT6/ATTPCROOTv2_CS/compiled/StandAloneMC/MCSrc/build. Performing a normal 

cmake .. 
make 

in this directory should compile everything once the config.sh script is run. 

To run the MCSrc executable with MPI, openmpi needs to be installed and in your path. I have installed it locally in /home/mkuchera/apps/opempi-1.10.2 and added a few lines to the .bashrc that set up the appropriate environment variables.  So after running the config.sh simply 'source /home/mkuchera/.bashrc' which sets these variables:

 
export PATH=/home/mkuchera/apps/openmpi-1.10.2/build/bin:$PATH
export LD_LIBRARY_PATH=/home/mkuchera/apps/openmpi-1.10.2/build/lib:$LD_LIBRARY_PATH

Probably you should install openmpi globally with sudo if you want to use mpi on you machine with many different user accounts.

Finally, to run MCSrc with MPI, navigate to the build directory and type

mpiexec -n 4 ./MCSrc
or
mpirun -n 4 ./MCSrc

It should just work. But let me know if it doesn't.