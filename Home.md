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

Calibrating the Touchscreen

Once the display is working, you might need to calibrate the touch functionality.

Install Calibration Tool: Use the following commands to install the calibration tool:

 sudo apt-get install -y xinput-calibrator

Run the Calibration Tool: After installation, run the tool to calibrate your touch display: 

sudo xinput_calibrator

Follow On-Screen Instructions: Follow the instructions on the screen to complete the calibration process.

Switching Back to HDMI

After setting up the LCD display, the HDMI port might not function properly. Here’s how to switch back to HDMI:

Open Terminal: Open the terminal on your Raspberry Pi.

Execute Command: Run the following command to switch the display output back to HDMI: 
sudo ./LCD-hdmi

Reboot: Reboot your Raspberry Pi to apply the changes.