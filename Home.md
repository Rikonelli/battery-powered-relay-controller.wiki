<html>
<body>
<!--StartFragment-->
<h1>Wiki: Battery-Powered Relay Controller</h1>

<h2>1. Introduction</h2>
<p>Welcome to the documentation of the <strong>Battery-Powered Relay Controller</strong>! This project provides a power-efficient relay controller system that includes battery monitoring and configurable switching intervals.</p>

<h2>2. Table of Contents</h2>
<ol>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#features">Features</a></li>
    <li><a href="#hardware-setup">Hardware Setup</a></li>
    <li><a href="#firmware-overview">Firmware Overview</a></li>
    <li><a href="#installation">Installation</a></li>
    <li><a href="#operational-modes">Operational Modes</a></li>
    <li><a href="#advanced-features">Advanced Features</a></li>
    <li><a href="#performance-metrics">Performance Metrics</a></li>
    <li><a href="#license">License</a></li>
</ol>

<h2>3. Features</h2>

<h3>Hardware</h3>
<ul>
    <li><strong>Battery</strong>: Single 18650 Li-ion battery operation.</li>
    <li><strong>Charging</strong>: USB-C charging using TP4056 module.</li>
    <li><strong>Relay Output</strong>: 5V/10A relay for controlling external devices.</li>
    <li><strong>Battery Monitoring</strong>: Monitors the battery voltage and triggers low-battery warnings.</li>
    <li><strong>Power Efficiency</strong>: Ultra-low power sleep mode with current draw less than 1μA.</li>
</ul>

<h3>Firmware</h3>
<ul>
    <li><strong>Push Button Interface</strong>: Easily toggle the device on/off or cycle through switching intervals.</li>
    <li><strong>Automatic Relay Toggling</strong>: Relay toggles at configurable intervals.</li>
    <li><strong>Low-Battery Warning</strong>: LED blinks at 5Hz when the battery is low.</li>
    <li><strong>Watchdog Timer</strong>: Ensures system stability by resetting the system in case of a failure.</li>
</ul>

<h2>4. Hardware Setup</h2>

<h3>Components</h3>
<ul>
    <li><strong>Arduino Uno</strong> (ATmega328P 16MHz)</li>
    <li><strong>TP4056 Module</strong> for USB-C charging</li>
    <li><strong>MT3608 Boost Converter</strong> for voltage regulation</li>
    <li><strong>5V Relay Module</strong> for switching external devices</li>
    <li><strong>18650 Li-ion Battery</strong> (2600mAh)</li>
    <li><strong>Tactile Push Button</strong> for user input</li>
</ul>

<h3>Wiring Diagram</h3>
<p>Refer to the <a href="docs/schematic.png" rel="noopener">schematic diagram</a> for the wiring and component connections.</p>

<h2>5. Firmware Overview</h2>
<p>The firmware for the relay controller is written in C for the Arduino platform. It is designed to operate with the following features:</p>
<ol>
    <li>Push button interface to toggle the relay and adjust intervals.</li>
    <li>Automatic monitoring of battery levels with low-battery warning.</li>
    <li>Watchdog timer for system stability.</li>
</ol>

<h2>6. Installation</h2>

<h3>Prerequisites</h3>
<p>Before you begin, make sure you have the following:</p>
<ul>
    <li><strong>Arduino IDE 2.0+</strong> installed.</li>
    <li><strong>avr-libc</strong> (required for Arduino Uno).</li>
</ul>

<h3>Steps:</h3>
<ol>
    <li>Clone the repository:
        <pre><code>git clone https://github.com/yourusername/battery-relay-controller.git
cd battery-relay-controller/src</code></pre>
    </li>
    <li>Open the Arduino IDE, select the <strong>Arduino Uno</strong> board, and choose the correct port.</li>
    <li>Compile and upload the firmware to your Arduino.</li>
</ol>

<h3>Calibration:</h3>
<ul>
    <li>Adjust the <code>VOLTAGE_DIVIDER_RATIO</code> to match your voltage divider configuration.</li>
    <li>Set the <code>LOW_BATTERY_THRESHOLD</code> according to the characteristics of your battery.</li>
</ul>

<h2>7. Operational Modes</h2>

<table>
    <thead>
        <tr>
            <th>Mode</th>
            <th>LED State</th>
            <th>Relay State</th>
            <th>Current Draw</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Active</td>
            <td>Solid ON</td>
            <td>Cycling</td>
            <td>15-20mA</td>
        </tr>
        <tr>
            <td>Sleep</td>
            <td>OFF</td>
            <td>OFF</td>
            <td>&lt;1μA</td>
        </tr>
        <tr>
            <td>Low Battery</td>
            <td>Blinking</td>
            <td>Normal</td>
            <td>5mA</td>
        </tr>
    </tbody>
</table>

<h2>10. License</h2>
<p>This project is licensed under the <strong>MIT License</strong>. See the <a href="LICENSE" rel="noopener">LICENSE</a> file for more details.</p>
<!--EndFragment-->
</body>
</html>
