# welding-arm-controller
Arduino-based 4-axis welding arm controller, current characterization sketch, and browser console
# Welding Arm Controller

A public repository for a 4-axis welding arm controller project.

## Hardware

- Arduino Mega 2560
- 4 IBT-2 (BTS7960) motor drivers
- 4 position feedback potentiometers
- 4 IBT-2 current-sense channels
- RGB arc-light indicator

## Project files

- `WELDING ARM CODE.ino`: Main 4-axis motor control, position/compliant/follow/bump modes, calibration, motion queue, and weld arc control.
- `current_characterize.ino`: Current-characterization and range-testing sketch.
- `TOTOONG INTERFACE.html`: Browser-based control and 3D arm interface.

## Main sketch

The primary Arduino sketch communicates over serial at 115200 baud and supports axis, calibration, bump-stop, welding, and motion-queue commands.

## Notes

The attached source files were not available in the local workspace when this repository scaffold was created. Add or upload the two `.ino` sketches and HTML interface to populate the project files above.
