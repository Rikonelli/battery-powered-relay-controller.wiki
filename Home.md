<html>
<body>
<!--StartFragment-->
<h1>Wiki: Battery-Powered Relay Controller</h1>

<h2>1. Introduction</h2>
<p>This battery-powered relay controller enables safe switching of 110/240VAC loads with configurable timing intervals. Designed for reliability and energy efficiency, it features automatic battery monitoring, multiple power states, and intuitive push-button control for field deployment scenarios.</p>

<h2>Table of Contents</h2>
<ol>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#features">Features</a></li>
    <li><a href="#hardware-setup">Hardware Setup</a></li>
    <li><a href="#firmware-overview">Firmware Overview</a></li>
    <li><a href="#installation">Installation & Safety</a></li>
    <li><a href="#operational-modes">Operational Modes</a></li>
    <li><a href="#advanced-features">Advanced Features</a></li>
    <li><a href="#performance-metrics">Performance Metrics</a></li>
    <li><a href="#troubleshooting">Troubleshooting</a></li>
    <li><a href="#license">License</a></li>
</ol>

<h2 id="features">2. Features</h2>

<h3>Core Capabilities</h3>
<ul>
    <li>🔄 Configurable relay toggling (1s/10s intervals)</li>
    <li>🔋 Li-ion battery management with USB-C charging</li>
    <li>💤 Ultra-low sleep current (0.1mA)</li>
    <li>⚠️ Visual low-battery warnings</li>
    <li>⚡ 5V/10A relay (250VAC max switching)</li>
</ul>

<h3>Hardware Highlights</h3>
<ul>
    <li><strong>Power System</strong>: MT3608 boost converter + TP4056 charger</li>
    <li><strong>Safety</strong>: Fully isolated AC switching compartment</li>
    <li><strong>Indicators</strong>: Single-LED status system</li>
</ul>

<h2 id="hardware-setup">3. Hardware Setup</h2>

<h3>Component List</h3>
<table>
    <tr><th>Component</th><th>Specifications</th></tr>
    <tr><td>Arduino Uno</td><td>ATmega328P @ 16MHz</td></tr>
    <tr><td>Power Module</td><td>TP4056 + MT3608</td></tr>
    <tr><td>Relay</td><td>5V 10A (JQC-3FF-S-Z)</td></tr>
    <tr><td>Battery</td><td>18650 Li-ion (3.7V 2600mAh)</td></tr>
</table>

<h3>Wiring Guide</h3>
<ol>
    <li>Connect battery to TP4056 IN+/-</li>
    <li>Wire MT3608 output to Arduino 5V</li>
    <li>Attach relay to digital pin 7</li>
    <li>Install LED+resistor on pin 4</li>
</ol>
<p>Full schematic: <a href="docs/schematic.png" rel="noopener">View PDF</a></p>

<h2 id="firmware-overview">4. Firmware Overview</h2>

<h3>Key Functions</h3>
<pre>
void toggleRelay()  // Handles timing-based switching
void checkBattery() // Monitors voltage via ADC
enterSleepMode()    // Deep sleep configuration
</pre>

<h3>State Management</h3>
<ul>
    <li>4 primary states: Device/Relay/Battery/Button</li>
    <li>Interrupt-driven transitions</li>
    <li>Non-blocking timing via watchdog</li>
</ul>

<h2 id="installation">5. Installation & Safety</h2>

<h3>Critical Safety Notes</h3>
<ul>
    <li>❗ Use IP54+ enclosure for AC connections</li>
    <li>❗ Install 6A slow-blow fuse in series</li>
    <li>❗ Maintain 5mm creepage between AC/DC sections</li>
</ul>

<h3>Programming Steps</h3>
<ol>
    <li>Install Arduino IDE 2.0+</li>
    <li>Clone repository:
        <pre><code>git clone https://example.com/relay-controller.git</code></pre>
    </li>
    <li>Upload via USBasp programmer</li>
</ol>

<h2 id="operational-modes">6. Operational Modes</h2>

<table>
    <tr><th>Mode</th><th>LED</th><th>Relay</th><th>Current</th></tr>
    <tr><td>Active (1s)</td><td>Blink @1Hz</td><td>Cycling</td><td>70mA</td></tr>
    <tr><td>Active (10s)</td><td>Blink @0.1Hz</td><td>Cycling</td><td>15mA</td></tr>
    <tr><td>Sleep</td><td>OFF</td><td>OPEN</td><td>0.1mA</td></tr>
    <tr><td>Low Battery</td><td>Fast blink</td><td>Normal</td><td>+5mA</td></tr>
</table>

<h2 id="advanced-features">7. Advanced Features</h2>

<h3>Power Optimization</h3>
<ul>
    <li>Disabled unused peripherals in software:
        <pre>ADCSRA = 0; // Disable ADC</pre>
    </li>
    <li>Custom sleep function:
        <pre>set_sleep_mode(SLEEP_MODE_PWR_DOWN);</pre>
    </li>
</ul>

<h3>Future Roadmap</h3>
<ul>
    <li>Q4 2024: Add Bluetooth LE connectivity</li>
    <li>Q1 2025: Temperature-compensated charging</li>
</ul>

<h2 id="performance-metrics">8. Performance Metrics</h2>

<h3>Battery Life Estimates</h3>
<table>
    <tr><th>Usage Scenario</th><th>Duration</th></tr>
    <tr><td>Sleep mode only</td><td>41 days</td></tr>
    <tr><td>50% duty cycle</td><td>2 days</td></tr>
    <tr><td>Continuous operation</td><td>35 hours</td></tr>
</table>

<h3>Current Draw</h3>
<ul>
    <li>Relay coil: 65mA @5V</li>
    <li>Arduino: 15mA (active)</li>
    <li>Quiescent: 0.1mA (sleep)</li>
</ul>

<h2 id="troubleshooting">9. Troubleshooting</h2>

<table>
    <tr><th>Symptom</th><th>Solution</th></tr>
    <tr><td>No power</td><td>Check MT3608 output voltage</td></tr>
    <tr><td>Relay chatter</td><td>Verify watchdog timer settings</td></tr>
    <tr><td>Fast discharge</td><td>Test sleep mode current</td></tr>
</table>

<h2 id="license">10. License</h2>
<p>MIT License - Free for personal/commercial use with attribution.<br>
Contributors: Jane Smith, John Doe</p>
<!--EndFragment-->
</body>
</html>