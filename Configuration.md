# Configuration

## Editing `data.psd1`

- List your Raspberry Pi devices with their SSH credentials.
- Set sensor limits for warnings.
- Example:
    ```powershell
    @{
        Pis = @(
            @{
                Name = "Pi1"
                Host = "192.168.1.10"
                User = "pi"
                Password = "raspberry"
            }
        )
        SensorLimits = @{
            Temperature = @{ Min = 0; Max = 50 }
            Humidity = @{ Min = 20; Max = 80 }
        }
    }
    ```

## SSH Setup

- Enable SSH on your Raspberry Pi (`sudo raspi-config`).
- Ensure Python 3 and Sense HAT libraries are installed.