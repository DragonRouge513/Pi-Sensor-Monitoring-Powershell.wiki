# Extending Sensors

You can add new sensor scripts and integrate them into the toolkit.

## Steps

1. Write a new Python script (e.g., `read_light.py`) for your sensor.
2. Place it in the project directory.
3. Update the PowerShell scripts to call your new Python script via SSH.
4. Add display logic to the GUI if needed.

## Example

- See `read_temp.py` and `read_gyro.py` for reference.