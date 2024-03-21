The modules communicate using a CAN bus, similar to how the computers in most automobiles communicate. Each controller sends many messages, some hundreds of times per second. The messages can be roughly separated into two categories: status and command.

The CAN bus on the Bird 3 operates at 500kbps and at 2.5v.

## Messages to Receive ##
These messages provide important information about the scooter's components. You only need to receive one of them to operate the scooter.

| Message ID        | Interval | Data Length | Source | Description                            |
|-------------------|----------|-------------|--------|----------------------------------------|
| `0x60C`           | 1000 ms  | 4 bytes     | BMS    | BMS ID of some sort used for keepalive |
| `0x152`           | 20 ms    | 7 bytes     | ESC    | Motor Speed                            |
| `0x701` - `0x70A` | 1000 ms  | 3 bytes     | BMS    | Cell Voltage in millivolts             |

## Operational Messages ##
Unlocking the BMS, operating the motor, and enabling the rear light takes only four messages.

| Message ID | Interval | Data Length | Description                  |
|------------|----------|-------------|------------------------------|
| `0x140`    |  200 ms  | 8 bytes     | BMS Output Enable            |
| `0x153`    |    2 ms  | 4 bytes     | Motor Control                |
| `0x500`    |   50 ms  | 3 bytes     | Rear Light Enable            |
| `0x742`    | 5000 ms  | 8 bytes     | Keepalive                    |

