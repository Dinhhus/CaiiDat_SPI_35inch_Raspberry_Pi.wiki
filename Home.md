
<img width="356" height="279" alt="image" src="https://github.com/user-attachments/assets/90e4dc3e-88a1-4ae2-8330-28f6e449f02a" />

# Làm Như sau: 

## Bước 1: Cài drive

    sudo apt-get update

    sudo apt-get upgrade

    git clone https://github.com/goodtft/LCD-show.git

    cd LCD-show/

    sudo chmod +x LCD35-show

    sudo ./LCD35-show

    sudo reboot

=====================

## Bước 2: Cài Klipper Screen (Nếu không phải klipper thì không làm - Thay bằng cài Xserver - Chưa thử)

<img width="779" height="674" alt="image" src="https://github.com/user-attachments/assets/bcc13e43-751a-4d2f-80e8-c39afcde916f" />

    sudo nano /boot/firmware/config.txt

    dtoverlay=piscreen,drm

    sudo reboot

### AutoStart KlipperScreen
    sudo systemctl enable KlipperScreen.service
=====================

## Bước 3: Sửa touch bi lộn ngược
    sudo nano /usr/share/X11/xorg.conf.d/45-evdev.conf

Tìm phần dưới và thêm dòng bôi đen:
    Option "TransformationMatrix" "0 -1 1 1 0 0 0 0 1"

<img width="636" height="312" alt="image" src="https://github.com/user-attachments/assets/b0fc50b8-9a9b-4791-bb4d-5705f6f9eab2" />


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

