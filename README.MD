# Smart Parking Management System

An Arduino Uno project that controls a parking gate and shows the number of free slots on a 16x2 LCD. It uses two IR sensors to detect cars entering and leaving.

## Features

- Tracks free slots (4 by default)
- Opens and closes the gate automatically with a servo motor
- Green LED when the gate is open, red LED when it is closed
- Shows "No Space Left" when the parking area is full

## Components

| Component | Quantity |
|---|---|
| Arduino Uno | 1 |
| IR obstacle sensor (FC-51) | 2 |
| Servo motor | 1 |
| 16x2 LCD with I2C module | 1 |
| Red LED and green LED | 1 each |
| 220 Ω resistor | 2 |
| Breadboard and jumper wires | As needed |

## Wiring

| Component pin | Arduino pin |
|---|---|
| Entry IR sensor OUT | D2 |
| Exit IR sensor OUT | D3 |
| Servo signal | D9 |
| Red LED anode (through 220 Ω) | D6 |
| Green LED anode (through 220 Ω) | D7 |
| Both LED cathodes | GND |
| LCD SDA | A4 |
| LCD SCL | A5 |
| Sensors, servo and LCD power | 5V and GND |

![Connection diagram](Smart%20Parking%20Connection%20Diagram.jpg)

> **Note:** The diagram does not show the LED resistors or the LED ground wire. Follow the table above.

## Setup

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Copy `Library/Arduino-LiquidCrystal-I2C-library-master` into your `Documents/Arduino/libraries` folder, then restart the IDE.
3. Open `Smart_Parking_Code/Smart_Parking_Code.ino`.
4. Select **Arduino Uno** and the correct port, then click **Upload**.

The `Servo` and `Wire` libraries are standard Arduino libraries.

## How It Works

1. A car reaches the entry sensor. If a slot is free, the gate opens.
2. After the car passes the exit sensor, the gate closes and the free slot count goes down by one.
3. A leaving car triggers the exit sensor first. The gate opens, and after the car passes the entry sensor, the free slot count goes up by one.

## Configuration

- Change the number of slots with `totalSlots` in the code.
- The LCD address is `0x27`. If the screen stays blank, adjust the contrast knob or try `0x3F`.
- The gate is closed at 90° and open at 0°.

## Limitations

- The slot count resets when the Arduino restarts.
- The system handles one car at a time and waits until that car has passed both sensors.

## Contributing

Contributions are welcome! If you'd like to improve the code, wiring documentation, or add features (such as saving slot counts to EEPROM or supporting more slots):

1. Fork the repository.
2. Create a new branch (`git checkout -b feature/your-feature`).
3. Make your changes and test them on your Arduino setup if possible.
4. Commit your changes (`git commit -m "Add your feature"`).
5. Push to your branch (`git push origin feature/your-feature`) and open a Pull Request.

For bug reports or suggestions, please open an issue on GitHub.

## Credits

The LCD driver in `Library/` is a third-party LiquidCrystal I2C library, based on work by [DFRobot](https://www.dfrobot.com).
