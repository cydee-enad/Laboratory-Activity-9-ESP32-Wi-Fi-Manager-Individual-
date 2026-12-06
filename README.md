# ESP32 Wi-Fi Manager

## Student Information

- **Name:** Cydee S. Enad
- **Assigned Number:** [2024-0759]
- **Network Name:** `BCA188-ESP32-2024-0759`

## Overview

This activity demonstrates how to use the WiFiManager library to connect an ESP32 to different Wi-Fi networks without changing or uploading the code again.

The ESP32 creates a temporary Wi-Fi network that allows a user to enter their Wi-Fi credentials through a configuration page. Once the credentials are saved, the ESP32 connects to the selected network automatically.

## What I Learned

- How to set up WiFiManager on an ESP32.
- How to configure Wi-Fi credentials through a web portal.
- How to connect an ESP32 to different Wi-Fi networks without reprogramming.
- How to reset saved Wi-Fi settings.
- How to check the ESP32 connection status and IP address using the Serial Monitor.

## Requirements

### Hardware
- ESP32 development board
- USB cable
- Computer with Arduino IDE
- Phone
- Two 2.4 GHz Wi-Fi networks, such as a home router and a phone hotspot

### Software
- Arduino IDE
- ESP32 board support package
- WiFiManager library by tzapu

## Setup and Configuration

### 1. Install the Required Software

The ESP32 board support package was installed through the Arduino IDE Boards Manager. The WiFiManager library by tzapu was installed through the Library Manager.

### 2. Connect the ESP32

The ESP32 was connected to the computer using a USB cable. The correct ESP32 board and COM port were selected in the Arduino IDE.

### 3. Configure WiFiManager

The sketch provided in class was used as the starting point. The network name was changed to include the assigned number.

Example:

```cpp
const char* apName = "BCA188-ESP32-07";
```

The configuration portal timeout was set to 180 seconds before calling `wm.autoConnect()`.

```cpp
wm.setConfigPortalTimeout(180);
```

This allows the board to restart if the configuration is not completed within three minutes.

### 4. Upload and Connect

After uploading the sketch, the ESP32 created a Wi-Fi network named `BCA188-ESP32-XX`.

The phone was connected to this network, and the configuration page was opened through `192.168.4.1`. The Wi-Fi credentials were entered, allowing the ESP32 to connect to the selected network.

The assigned IP address was then checked using the Serial Monitor.

## Practice Tasks and Results

Complete the observations based on the actual behavior of your ESP32.

| Task | What to Do | What I Observed |
|---|---|---|
| 1. Wrong password | Enter an incorrect Wi-Fi password on the setup page. | [Record your observation] |
| 2. Reset settings | Hold the BOOT button for 3 seconds while the board is running. | [Record your observation] |
| 3. Change the name | Change the network name, upload the sketch, and check your phone's Wi-Fi list. | [Record your observation] |
| 4. Different network | Reset the board and connect it to your phone hotspot. | [Record your observation] |

## Screenshots

### 1. Wi-Fi Configuration Page

Insert a screenshot showing the WiFiManager setup page on your phone.

![WiFiManager Setup Page](https://github.com/cydee-enad/Laboratory-Activity-9-ESP32-Wi-Fi-Manager-Individual-/blob/main/07dbeb2a-f3b2-425f-91a8-93465a865dff.jpeg)

### 2. Serial Monitor

Insert a screenshot showing the ESP32 successfully connected to the Wi-Fi network and displaying its assigned IP address.

![ESP32 Connected to Wi-Fi](5ab3211f-ffad-408b-b873-f78d198a5bd2.jpeg 07dbeb2a-f3b2-425f-91a8-93465a865dff.jpeg)

## Explanation

The ESP32 was able to connect to a different Wi-Fi network without changing the code because WiFiManager allows the user to enter new network credentials through its configuration portal. The ESP32 saves these credentials and uses them to connect to the selected network.

## Conclusion

This activity demonstrated how WiFiManager simplifies Wi-Fi configuration on an ESP32. It allows the board to connect to different networks without requiring the program to be modified and uploaded again. The activity also showed how saved Wi-Fi settings can be reset and how the connection status can be verified using the Serial Monitor.
