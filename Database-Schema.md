# Database Schema

Sensor data is stored in a local SQLite database (`Sensor.db`).

## Tables

- **SensorReadings**
    - `Id` (INTEGER PRIMARY KEY)
    - `Timestamp` (DATETIME)
    - `PiName` (TEXT)
    - `SensorType` (TEXT)
    - `Value` (REAL)

## Usage

- Data is inserted automatically by the PowerShell scripts.
- You can query the database using any SQLite client.