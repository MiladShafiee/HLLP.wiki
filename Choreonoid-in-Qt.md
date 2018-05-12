In the name of God  
First off, download the latest choreonoid version from http://choreonoid.org/en/download.html and unzip the file
in a desired folder,  
unzip choreonoid-1.6.0  
Then go to the choreonoid-1.6.0 folder then based on your ubuntu version execute the following command,  
misc/script/install-requisites-ubuntu-16.04.sh  
this command will install the required packages. Now, execute the following command,  
cmake .  
after that for configuring the choreonoid for using in Qt, following configuration parameters where used,  
 QT_QMAKE_EXECUTABLE: /usr/bin/qmake-qt4  
 Qt5Core_DIR: /home/elec/Qt5.5.0/5.5/gcc_64/lib/cmake/Qt5Core  
After adding the Qt5Core_DIR, when you enter 'c', it will ask you the following configurations,  
Qt5Gui_DIR:     /home/elec/Qt5.5.0/5.5/gcc_64/lib/cmake/Qt5Gui    
Qt5Network_DIR: /home/elec/Qt5.5.0/5.5/gcc_64/lib/cmake/Qt5Network   
Qt5OpenGL_DIR:  /home/elec/Qt5.5.0/5.5/gcc_64/lib/cmake/Qt5OpenGL  
Qt5Widgets_DIR: /home/elec/Qt5.5.0/5.5/gcc_64/lib/cmake/Qt5Widgets   
Qt5X11Extras_DIR: /home/elec/Qt5.5.0/5.5/gcc_64/lib/cmake/Qt5X11Extras   

![Test](https://github.com/MiladShafiee/HLLP/blob/master/Pics/1.png)
![Test](https://github.com/MiladShafiee/HLLP/blob/master/Pics/2.png)
![Test](https://github.com/MiladShafiee/HLLP/blob/master/Pics/3.png)
![Test](https://github.com/MiladShafiee/HLLP/blob/master/Pics/4.png)
after that press 'c' and then press 'g' twice. Now, it is ready to be used in Qt. To do so,
in Qt IDE, File-> Open File or Project and select "CMakeLists.txt" and then build the project.