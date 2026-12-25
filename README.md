# Tesla – Android Magnetic Field Detector

**A Smartphone-Based Magnetic Field Measurement Application**

Tesla is an Android application that uses the smartphone's built-in magnetometer sensor to measure the surrounding magnetic field in real time.

The application reads magnetic field components along the three axes (X, Y, and Z), calculates the total magnetic field strength, and displays the measurements on the screen.

## Application Preview

![Tesla App](app.png)

*Figure 1: Tesla – Magnetic Field Detector application interface.*

## Features

- Real-time magnetic field measurement.
- Reads magnetic field components along X, Y, and Z axes.
- Calculates the total magnetic field magnitude.
- Displays measurement values with two decimal places.
- Uses the smartphone's built-in magnetic field sensor.
- Simple and lightweight Android interface.

## Measurement Principle

The application uses the Android device's magnetic field sensor (Magnetometer).

The sensor provides three magnetic field components:

- **X:** Magnetic field component along the X-axis.
- **Y:** Magnetic field component along the Y-axis.
- **Z:** Magnetic field component along the Z-axis.

The total magnetic field magnitude is calculated using:

\[
B = \sqrt{B_x^2 + B_y^2 + B_z^2}
\]

The measurement unit provided by the Android magnetometer is typically **microtesla (µT)**.

## Hardware Requirements

- Android smartphone or tablet.
- Built-in magnetic field sensor (Magnetometer).

**Note:** Devices without a magnetic field sensor cannot run the measurement functionality.

## Software & Development

- Platform: Android
- Development Environment: Basic4Android (B4A)
- Sensor API: PhoneSensors
- Programming Language: B4A / Basic4Android

## How It Works

1. The application initializes the phone's magnetic field sensor.
2. The sensor continuously provides X, Y, and Z measurements.
3. The application calculates the total magnetic field magnitude.
4. All four values are displayed on the application screen.
5. Sensor listening is stopped when the activity is paused.

## Project Structure

```text
Android-Magnetic-Field-Detector/
│
├── README.md
├── LICENSE
├── app.png
│
└── Tesla/
    └── Source Files
```

## Limitations

- Measurement accuracy depends on the smartphone's sensor quality.
- Nearby magnets, electronic devices, and metal objects can affect readings.
- The application does not perform sensor calibration.
- This application is intended for educational and experimental purposes, not as a certified scientific measuring instrument.

## Author

**Alireza Modaberi**

Electronics | Robotics | Embedded Systems | Android Development

[GitHub Profile](https://github.com/alirezamodaberi)

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
