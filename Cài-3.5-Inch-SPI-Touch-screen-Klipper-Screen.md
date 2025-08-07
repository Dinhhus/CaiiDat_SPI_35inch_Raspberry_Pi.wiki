[https://klipperscreen.github.io/KlipperScreen/Hardware/GPIO_35/](https://klipperscreen.github.io/KlipperScreen/Hardware/GPIO_35/)
<img width="356" height="279" alt="image" src="https://github.com/user-attachments/assets/09072d22-d49b-4da1-be31-4009cd584830" />
Initial install

This screens connect to the [GPIO](https://en.wikipedia.org/wiki/General-purpose_input/output) they were usually installed via repositories named LCD-show ([1](https://github.com/waveshare/LCD-show), [2](https://github.com/goodtft/LCD-show)), however in the bookworm release there is a simpler solution


sudo nano /boot/firmware/config.txt

at the bottom add:

dtoverlay=piscreen,drm

Close the nano editor using ctrl+x (exit), then y for yes (save).


sudo reboot

Nếu touch không được thì quay 

[https://klipperscreen.github.io/KlipperScreen/Troubleshooting/Touch_issues/?h=touchscreen](https://klipperscreen.github.io/KlipperScreen/Troubleshooting/Touch_issues/?h=touchscreen)

Nếu khởi động lại mất cài đặt thì làm như sau

<img width="872" height="904" alt="image" src="https://github.com/user-attachments/assets/51a36702-6c46-4adf-840d-0a9b5edd35c8" />

