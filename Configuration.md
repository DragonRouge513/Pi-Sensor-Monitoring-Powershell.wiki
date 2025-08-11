# Configuration

## Editing `data.psd1`

- List your Raspberry Pi devices with their SSH credentials.
- Set sensor limits for warnings.
- Example:
    ```powershell
    @{
        Servers = @(
            @{
                Name = "Pi1"
                Host = "192.168.1.10"
                User = "pi"
                Password = "raspberry"
                Location = "Unknown"
            },
            @{
                Name = "Pi2"
                Host = "192.168.1.11"
                User = "pi"
                Password = "raspberry"
                Location = "Unknown"
            }
        )
        SensorLimits = @{
            Temperature = @{ Min = 0; Max = 50 }
            Humidity = @{ Min = 20; Max = 80 }
            Pres = @{ Min = 990; Max = 1030 }

        }
    }
    ```

## SSH Setup

- Enable SSH on your Raspberry Pi (`sudo raspi-config`).
- Ensure Python 3 and Sense HAT libraries are installed.