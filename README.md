# ESP32-CAM Video Stream

This project provides a simple way to stream video from an ESP32-CAM module over Wi-Fi.

## Features

-   Live video streaming over Wi-Fi.
-   Capture single JPEG images.
-   Easy to configure and use.

## Hardware Requirements

-   ESP32-CAM module (AI-Thinker)
-   USB to TTL serial converter for programming

## Software Requirements

-   Arduino IDE
-   ESP32 board support for Arduino IDE

## Setup

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/your-username/esp_camera_to_ip.git
    ```

2.  **Open the project in Arduino IDE:**

    Open the `esp_camera_to_ip.ino` file in your Arduino IDE.

3.  **Install ESP32 board support:**

    If you haven't already, add ESP32 board support to your Arduino IDE. You can find instructions [here](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html).

4.  **Configure Wi-Fi credentials:**

    In the `esp_camera_to_ip.ino` file, update the following lines with your Wi-Fi network's SSID and password:

    ```cpp
    // ====== CHANGE THESE ======
    const char* ssid = "YOUR_WIFI_SSID";
    const char* password = "YOUR_WIFI_PASSWORD";
    // ==========================
    ```

5.  **Select the correct board and port:**

    -   In the Arduino IDE, go to **Tools > Board** and select "AI Thinker ESP32-CAM".
    -   Connect your ESP32-CAM to your computer using the USB to TTL converter and select the correct COM port in **Tools > Port**.

6.  **Upload the code:**

    Click the "Upload" button in the Arduino IDE to flash the code to your ESP32-CAM.

## Usage

1.  **Open the Serial Monitor:**

    After uploading the code, open the Serial Monitor in the Arduino IDE (Tools > Serial Monitor) with a baud rate of 115200.

2.  **Find the ESP32-CAM's IP address:**

    The ESP32-CAM will connect to your Wi-Fi network and print its IP address in the Serial Monitor.

3.  **Access the video stream:**

    Open a web browser and enter the following URL to view the live video stream:

    ```
    http://<ESP32_CAM_IP_ADDRESS>/stream
    ```

4.  **Capture a single image:**

    To capture a single JPEG image, use the following URL:

    ```
    http://<ESP32_CAM_IP_ADDRESS>/capture
    ```

## Troubleshooting

-   **Camera init failed:** If you see a "Camera init failed" error in the Serial Monitor, double-check your camera model and pin definitions in the code.
-   **Wi-Fi connection issues:** Ensure your Wi-Fi credentials are correct and that the ESP32-CAM is within range of your router.
