# Cybersecurity : CSN150
Final Project: Defensive 2.4 GHz 802.11 wireless monitoring in an isolated personal lab environment

## Purpose
Build an ESP32 Wireless Recon & Rogue Access Point Monitor

## Equipment
* [ESP32Cam](https://www.amazon.com/Aideepen-ESP32-CAM-Bluetooth-ESP32-CAM-MB-Arduino/dp/B08P2578LV/ref=sr_1_3?crid=4FY0ECFW0ZX7&keywords=ESP32+Cam&qid=1678902050&sprefix=esp32+cam%2Caps%2C240&sr=8-3)

* [USB Micro Data Cable](https://www.amazon.com/AmazonBasics-Male-Micro-Cable-Black/dp/B0711PVX6Z/ref=sr_1_1_sspa?keywords=micro+usb+data+cable&qid=1678902214&sprefix=Micro+USB+data+%2Caps%2C89&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFaU0NaUVZHU1RFUlAmZW5jcnlwdGVkSWQ9QTA3NTA4MDVFVERCS01HVlgxM1YmZW5jcnlwdGVkQWRJZD1BMDE4NTE1NTIwWUdONkdWSzU1M1Amd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl)

## Links to documentation and tools

##### Video 1: 

##### Other Links: 

##### AI GPTs used

## Steps I followed
1. open esp32-wifi-monitor.ino in the Arduino IDE
2. Install ESP32 Board Support: Open tools>Board>Boards Manager, search for esp32, and install the official Espressif package
3. Edit LAB-SSID and Authorized BSSID in esp32-wifi-monitor.ino to match my isolated test access point.
4. Plugged the ESP32 into your computer via data-capable USB cable, selected the right board and serial port and clicked Uploaded
5. Opened the Serial Monitor at "115200" baud to observe live beacons, probe requests, hidden SSIDs and alerts.

## Problems and Solutions

*Serial Port Missing / Upload Timeout: Verify the USB cable carries data ( not power-only) and hold the "BOOT" button while tapping "RST" if automatic reset fails.
*2.4 GHz Channel Noise : hopping across channels 1-11 in dense areas generates heavy background traffic. Filtering strictly to management frames and matching against "LAB_SSID" and "Authorized_BSSID" keeps alerts focused

## Final Report
Unsecured or unauthorized 2.4 GHz wireless networks including rogue access points and excessive deauthentication traffic can expose local clients to credential interception and man-in-the-middle attacks. This project uses an ESP32 microcontroller in promiscuous mode to capture and parse 802.11 management frames ( beacons and deauthentication frames) in real time.
## Screenshot
<img width="958" height="486" alt="Screenshot 2026-12-17 162046" src="https://github.com/user-attachments/assets/f9690392-06b0-4938-96a3-302da9295a77" />
## DIAGRAM
<img width="2706" height="266" alt="gemini-mermaid" src="https://github.com/user-attachments/assets/cf995e64-c172-4762-ae6a-405752a32dd1" />



