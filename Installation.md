In order to use RSDL you have to install SDL2 library on your system.

## Linux users:

1. Make sure you have the following _apt-get_ repo:‍ `http://us.archive.ubuntu.com/ubuntu` and your _apt-get_ packages list is up to date.

1.1. Open your repos list with the following command:
     
       sudo nano /etc/apt/sources.list

1.2. Ensure that following line exists in the file, if it does not exist, add it to the file:
   
       deb http://us.archive.ubuntu.com/ubuntu trusty main universe

1.3. Update your _apt-get_ packages list:

      sudo apt-get update

2. Run command below to install SDL2, SDL2_image and SDL2_ttf respectively  

       sudo apt-get install libsdl2-dev libsdl2-mixer-dev