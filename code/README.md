# AutoBerryPicker - Code

The code is split between an Arduino program and a Python program. The Arduino controls the servos and linear actuator, while the Python program handles the camera input, strawberry detection, and PD tracking.

The original plan was to run the Python program on a Raspberry Pi 3, but during the final build it was run from a laptop instead (refer to the main README and Week 15).

## Files
- `autoberrypicker-controller.ino` - Arduino code that controls the MG996R servos, the SG90 grip servo, and the linear actuator through the L298N motor driver. It receives position commands from the Python program over serial at 9600 baud. It does not read the FSR or colour sensors, which were left out of the final build.
- `autopicker_control.py` - Python program that handles webcam input, strawberry detection using HSV colour masking, PD control for x/y tracking, and the pick routine. The HSV ranges, gains, serial port and camera index are constants at the top of the file.

## Running it

### Arduino
1. Open `autoberrypicker-controller.ino` in the Arduino IDE.
2. Select Arduino Uno R3 as the board.
3. Upload the code and connect the Arduino to the computer running the Python program through USB serial.

### Python
1. Install Python 3 and the required libraries:
```

pip install -r requirements.txt

```
2. Set `SERIAL_PORT` (default `COM5`) and `CAMERA_INDEX` (default `2`) at the top of the file, then run `autopicker_control.py` with a USB webcam connected (a Microsoft LifeCam 3000 was used during testing). Press `q` in the camera window to quit.
3. If detection is unreliable, adjust the HSV constants at the top of the file for the current lighting conditions.

## Note
This code was created for a VCE Systems Engineering folio project (Top Designs 2026 selection). It is not intended as a maintained software package.