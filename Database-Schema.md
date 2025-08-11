# Database Schema

Sensor data is stored in a local SQLite database (`Sensor.db`).

## Tables
- **Pi**
    - `Id` (INTEGER PRIMARY KEY)
    - `Timestamp` (DATETIME)
    - `PiName` (TEXT)
    - `SensorType` (TEXT)
    - `Value` (REAL)

- **SenseHat**
    - `PiId` (INTEGER PRIMARY KEY)
    - `Hostname` (TEXT)
    - `Lacation` (TEXT)
    - `CreatedAt` (DATETIME)

- **sqlite_squence**
    - `SenseHatId` (INTEGER PRIMARY KEY)
    - `PiId` (DATETIME)
    - `Termperature` (TEXT)
    - `Humidity` (TEXT)
    - `Presure` (REAL)
    - `OrientationPitch` (REAL)
    - `OrientationRoll` (REAL)
    - `OrientationYaw` (REAL)
    - `AccelX` (REAL)
    - `AccelY` (REAL)
    - `AccelZ` (REAL)
    - `MagX` (REAL)
    - `MagY` (REAL)
    - `MagZ` (REAL)

- **SenseHat**
    - `seq` (INTEGER)
    - `name` (TEXT)

## Usage

- Data is inserted automatically by the PowerShell scripts.
- You can query the database using any SQLite client.

## TO DO
- make a script that does the acceleration via the sense hat
- make a script that does the orientation via the sense hat
- make a script + add extra table that does the gpio via the Rassbery Pi