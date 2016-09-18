We are introducing support for the Point Clouds Library (PCL - http://pointclouds.org/) in ATTPCROOTv2. Several additional packages will be needed in order to compile and run this new version. The needed libraries are:

* VTK (http://www.vtk.org/Wiki/VTK/Configure_and_Build) with QT:

  cd ~  

  mkdir qt-4.8.6-build && cd qt-4.8.6-build

  wget http://download.qt-project.org/official_releases/qt/4.8/4.8.6/qt-everywhere-opensource-src-4.8.6.tar.gz

  tar xzf qt-everywhere-opensource-src-4.8.6.tar.gz
  
   cd qt-everywhere-opensource-src-4.8.6

   ./configure # go through the dialogue 

   make -j<# of cores>
    
   sudo make install
  
   cd ~

   git clone git://vtk.org/VTK.git

   cd VTK

   mkdir build

   cmake -DQT_QMAKE_EXECUTABLE:PATH=/path/to/qt-4.8.6-build/qt-everywhere-opensource-src-4.8.6/bin/qmake \
      -DVTK_Group_Qt:BOOL=ON \
      -DBUILD_SHARED_LIBRARIES:BOOL=ON \
      /path/to/VTK

    make -j<# of cores>

     sudo make install

* Flann library (Fast Library for Approximate Nearest Neighbors)

  Download the tar from http://www.cs.ubc.ca/research/flann/
  
  Unpack it and create build folder inside flann folder. Go to the build folder and cmake ../ and then make and make  

install.
