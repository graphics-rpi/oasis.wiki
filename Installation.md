# From Clean Machine to Lean Machine

Starting with a fresh install of Ubuntu 16.04 LTS the following steps were taken to compile and run advanced computer graphics homeworks, the remesher, and lsvo.

## Installing Nvidia 
1.  `sudo apt-get purge nvidia*`
1.  `sudo add-apt-repository ppa:graphics-drivers/`
1.  `sudo apt-get`
1.  `sudo apt-get install nvidia-375`
1. Restart machine
*nvidia-390, nvidia-396, nvidia-384

## Installing CUDA 8.0.61
Download run files from Nvidia website or download from google drive oasis directory
Do alt-ctrl-f1
Login using credentials
Do sudo service lightdm stop
Use chmod +x *.run on both run files, but install the longer name one first
To run files do ./*.run
Do not install the driver, just cuda and cuda toolkit
Install in default locations
Do sudo service lightdm start
Do alt-ctrl-f7 to go back to GUI, if step previous step didn’t already

     * if a login loop occurs
     ctrl-alt-f1 and login
     sudo ubuntu-drivers list
     sudo apt-get update
     sudo ubuntu-drivers autoinstall 
     Sudo service lightdm restart

## Installing Optix 5.1
Download run file from Nvidia website or download from google drive oasis directory
Move run file to user root directory
Use chmod +x *.sh to change file permission
To run file do sh *.sh
Install in default location
Rename folder to OptiX

Download oasis_dependencies from graphics_rpi repository
git clone “https://github.com/graphics-rpi/oasis_dependencies”

## Remesher
Go into oasis_dependencies
Clone and build GLUI  from https://github.com/libglui/glui
Create folder ‘build’ inside cloned repo and navigate to it
Run ‘cmake-gui ../’
Configure and Generate (fix any errors with configuration)
Run ‘make’
Copy glui/include/GL/glui.h to /usr/include/
Change file permission to 655 using chmod
Copy glui/build/libglui_static.a to /usr/lib
Change file permission to 755
Rename to libglui.a
Build Remesher 
Go to oasis_dependencies/remesher
Create folder ‘build’ inside remesher and navigate to it
Run ‘cmake-gui ../src’
Configure and Generate (fix errors with configuration)
There should not be any issues other than warnings
Run ‘make’

## LSVO
Download and install the following packages:
sudo apt-get install libpng12-dev libjpeg8-dev
sudo apt-get install qt4-dev-tools
sudo apt-get install glew-utils libglew-dev libglm-dev    
sudo apt-get install libboost-all-dev
sudo apt-get install imagemagick
Build Remesher
Go to oasis_dependencies/lsvo
Create folder ‘build’ inside lsvo
Run ‘cmake-gui ../src’
Configure and Generate (fix errors with configuration)
Edit lsvo/src/CMakeLists.txt
Change the string “/usr/local/cuda-5.0/lib64/liscudart.so” to
“/usr/local/cuda-8.0/lib64/liscudart.so” (if currently using cuda 8.0)
Under CUDA, checkmark the CUDA_64_BIT_DEVICE_CODE
REMESH_PATH is ‘oasis_dependencies/remesher/build/libremesh_lib.a’
optix_LIBRARY path should be ‘~/Optix/lib64/liboptix.so’
Same goes for optixu
OptiX_INCLUDE path should be ‘~/Optix/include’
Build Website
Download php, apache, postgres
sudo apt-get install php
sudo apt-get install apache2
sudo apt-get install php-pgsql
sudo apt-get install postgresql
Setup Apache
Create new file called oasis.conf inside ‘/etc/sites-available/’
Navigate to /var/www and clone oasis to directory
git clone “https://github.com/graphics-rpi/oasis.git”
Put the following inside:
	<VirtualHost *:80>
  ServerName oasis
  DocumentRoot "/var/www/oasis/"
  ErrorLog ${APACHE_LOG_DIR}/error.ErrorLog
</VirtualHost>
Run following command to enable oasis
sudo a2ensite oasis.cong
service apache2 reload
Run following command to disable default apache page
sudo a2dis 000-default.conf
service apache2 reload
Test by going to localhost
