Edit firmware and upload

# Edit Firmware

1. Download iotbutton example code from GitHub. <br>
(https://github.com/tmdojo/iotbutton/archive/master.zip)
1. Open iotbutton.ino in Arduino IDE
1. Edit some variables:
  1. IFTTT_KEY<br>
Go to IFTTT web site, "Channels", "Maker" (https://ifttt.com/maker).
You would find your key.
  1. WLAN_SSID_HOME<br>
Your home WiFi SSID
  1. WLAN_PASS_HOME<br>
Your home WiFi password
  1. WLAN_SSID<br>
Workshop location WiFi SSID
  1. WLAN_PASS<br>
Workshop location WiFi password

# Upload Firmware

## Arduino IDE Tools settings

* Board: "Generic ESP8266 Module"
* Flash Mode: "QIO"
* Flash Frequency: "40MHz"
* CPU Frequency: "80MHz"
* Flash Size: "4M (3M SPIFFS)"
* Debug port: "Disabled"
* Debug Level: "None"
* Reset Method: "ck"
* Upload Speed: "115200"
* Port: COMxx (Windows) or /dev/tty.wchusbserial1420 (Mac)

## Enter ESP8266 programming mode

1. Press GPIO0 button (keep pressing)
1. Press and release Reset button
1. Release GPIO0 button

## Upload

In Arduino IDE, choose "Sketch" -> "Upload"

