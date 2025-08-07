# Làm Như sau

## Bước 1:

`sudo apt-get update`

`sudo apt-get upgrade`

`git clone https://github.com/goodtft/LCD-show.git`

`cd LCD-show/` 

`sudo chmod +x LCD35-show `

`sudo ./LCD35-show`

`sudo reboot`

=====================
## Bước 2: Sửa touch bi lộn ngược

<img width="854" height="894" alt="image" src="https://github.com/user-attachments/assets/16a24411-5ae0-4996-a424-29704abfd763" />


# Tham Khảo


[Welcome to the CaiiDat_SPI_35inch_Raspberry_Pi wiki!
](https://www.youtube.com/watch?v=LfoMkDJx4Ls)

[https://techeonics.com/setting-up-lcd-display-with-raspberry-pi/](https://techeonics.com/setting-up-lcd-display-with-raspberry-pi/)
Setting Up the Display

Step 1: Connecting the Display

Power Off the Raspberry Pi: Ensure your Raspberry Pi is powered off and unplugged.

Align the Pins: Carefully align the display with the GPIO pins on the Raspberry Pi. The display should fit snugly on top of the GPIO header.

Secure the Display: Once aligned, gently press down to secure the display in place.

Step 2: Installing the Drivers

To make the display work, you’ll need to install the appropriate drivers.

Power On and Update: Power on your Raspberry Pi and open the terminal. Ensure your system is up to date with the following commands:

sudo apt-get update 

sudo apt-get upgrade

Install the Drivers: Download and install the necessary drivers using the command below:

git clone https://github.com/goodtft/LCD-show.git

cd LCD-show/ 

sudo chmod +x LCD35-show 

sudo ./LCD35-show

Reboot: After the installation, your Raspberry Pi will reboot, and the display should be active.

