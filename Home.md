<html>
<body>
<!--StartFragment--><h1 data-start="113" data-end="153">Wiki: Battery-Powered Relay Controller</h1>
<h2 data-start="155" data-end="173">1. Introduction</h2>
<p data-start="174" data-end="382">Welcome to the documentation of the <strong data-start="210" data-end="246">Battery-Powered Relay Controller</strong>! This project provides a power-efficient relay controller system that includes battery monitoring and configurable switching intervals.</p>
<h2 data-start="384" data-end="407">2. Table of Contents</h2>
<ol data-start="408" data-end="734">
<li data-start="408" data-end="440"><a data-start="411" data-end="440" rel="noopener" href="#introduction">Introduction</a></li>
<li data-start="441" data-end="465"><a data-start="444" data-end="465" rel="noopener" href="#features">Features</a></li>
<li data-start="466" data-end="502"><a data-start="469" data-end="502" rel="noopener" href="#hardware-setup">Hardware Setup</a></li>
<li data-start="503" data-end="545"><a data-start="506" data-end="545" rel="noopener" href="#firmware-overview">Firmware Overview</a></li>
<li data-start="546" data-end="578"><a data-start="549" data-end="578" rel="noopener" href="#installation">Installation</a></li>
<li data-start="579" data-end="621"><a data-start="582" data-end="621" rel="noopener" href="#operational-modes">Operational Modes</a></li>
<li data-start="622" data-end="664"><a data-start="625" data-end="664" rel="noopener" href="#advanced-features">Advanced Features</a></li>
<li data-start="665" data-end="711"><a data-start="668" data-end="711" rel="noopener" href="#performance-metrics">Performance Metrics</a></li>
<li data-start="712" data-end="734"><a data-start="715" data-end="734" rel="noopener" href="#license">License</a></li>
</ol>
<h2 data-start="736" data-end="750">3. Features</h2>
<h3 data-start="751" data-end="763">Hardware</h3>
<ul data-start="764" data-end="1110">
<li data-start="764" data-end="817"><strong data-start="766" data-end="777">Battery</strong>: Single 18650 Li-ion battery operation.</li>
<li data-start="818" data-end="869"><strong data-start="820" data-end="832">Charging</strong>: USB-C charging using TP4056 module.</li>
<li data-start="870" data-end="936"><strong data-start="872" data-end="888">Relay Output</strong>: 5V/10A relay for controlling external devices.</li>
<li data-start="937" data-end="1026"><strong data-start="939" data-end="961">Battery Monitoring</strong>: Monitors the battery voltage and triggers low-battery warnings.</li>
<li data-start="1027" data-end="1110"><strong data-start="1029" data-end="1049">Power Efficiency</strong>: Ultra-low power sleep mode with current draw less than 1μA.</li>
</ul>
<h3 data-start="1112" data-end="1124">Firmware</h3>
<ul data-start="1125" data-end="1455">
<li data-start="1125" data-end="1223"><strong data-start="1127" data-end="1152">Push Button Interface</strong>: Easily toggle the device on/off or cycle through switching intervals.</li>
<li data-start="1224" data-end="1296"><strong data-start="1226" data-end="1254">Automatic Relay Toggling</strong>: Relay toggles at configurable intervals.</li>
<li data-start="1297" data-end="1362"><strong data-start="1299" data-end="1322">Low-Battery Warning</strong>: LED blinks at 5Hz when battery is low.</li>
<li data-start="1363" data-end="1455"><strong data-start="1365" data-end="1383">Watchdog Timer</strong>: Ensures system stability by resetting the system in case of a failure.</li>
</ul>
<h2 data-start="1457" data-end="1477">4. Hardware Setup</h2>
<h3 data-start="1478" data-end="1492">Components</h3>
<ul data-start="1493" data-end="1751">
<li data-start="1493" data-end="1529"><strong data-start="1495" data-end="1510">Arduino Uno</strong> (ATmega328P 16MHz)</li>
<li data-start="1530" data-end="1568"><strong data-start="1532" data-end="1549">TP4056 Module</strong> for USB-C charging</li>
<li data-start="1569" data-end="1620"><strong data-start="1571" data-end="1597">MT3608 Boost Converter</strong> for voltage regulation</li>
<li data-start="1621" data-end="1673"><strong data-start="1623" data-end="1642">5V Relay Module</strong> for switching external devices</li>
<li data-start="1674" data-end="1710"><strong data-start="1676" data-end="1700">18650 Li-ion Battery</strong> (2600mAh)</li>
<li data-start="1711" data-end="1751"><strong data-start="1713" data-end="1736">Tactile Push Button</strong> for user input</li>
</ul>
<h3 data-start="1753" data-end="1771">Wiring Diagram</h3>
<p data-start="1772" data-end="1866">Refer to the <a data-start="1785" data-end="1824" rel="noopener" href="docs/schematic.png">schematic diagram</a> for the wiring and component connections.</p>
<h2 data-start="1868" data-end="1891">5. Firmware Overview</h2>
<p data-start="1892" data-end="2026">The firmware for the relay controller is written in C for the Arduino platform. It is designed to operate with the following features:</p>
<ol data-start="2028" data-end="2202">
<li data-start="2028" data-end="2094">Push button interface to toggle the relay and adjust intervals.</li>
<li data-start="2095" data-end="2162">Automatic monitoring of battery levels with low-battery warning.</li>
<li data-start="2163" data-end="2202">Watchdog timer for system stability.</li>
</ol>
<h2 data-start="2204" data-end="2222">6. Installation</h2>
<h3 data-start="2224" data-end="2241">Prerequisites</h3>
<p data-start="2242" data-end="2293">Before you begin, make sure you have the following:</p>
<ul data-start="2294" data-end="2370">
<li data-start="2294" data-end="2327"><strong data-start="2296" data-end="2316">Arduino IDE 2.0+</strong> installed.</li>
<li data-start="2328" data-end="2370"><strong data-start="2330" data-end="2342">avr-libc</strong> (required for Arduino Uno).</li>
</ul>
<h3 data-start="2372" data-end="2382">Steps:</h3>
<ol data-start="2383" data-end="2674">
<li data-start="2383" data-end="2534">Clone the repository:
<pre class="!overflow-visible" data-start="2411" data-end="2534"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-[5px] h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">bash</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre language-bash"><span>git <span class="hljs-built_in">clone</span> https://github.com/yourusername/battery-relay-controller.git
<span class="hljs-built_in">cd</span> battery-relay-controller/src
</span></code></div></div></pre>
</li>
<li data-start="2535" data-end="2622">Open the Arduino IDE, select the <strong data-start="2571" data-end="2586">Arduino Uno</strong> board, and choose the correct port.</li>
<li data-start="2623" data-end="2674">Compile and upload the firmware to your Arduino.</li>
</ol>
<h3 data-start="2676" data-end="2692">Calibration:</h3>
<ul data-start="2693" data-end="2858">
<li data-start="2693" data-end="2774">Adjust the <code data-start="2706" data-end="2729">VOLTAGE_DIVIDER_RATIO</code> to match your voltage divider configuration.</li>
<li data-start="2775" data-end="2858">Set the <code data-start="2785" data-end="2808">LOW_BATTERY_THRESHOLD</code> according to the characteristics of your battery.</li>
</ul>
<h2 data-start="2860" data-end="2883">7. Operational Modes</h2>

Mode | LED State | Relay State | Current Draw
-- | -- | -- | --
Active | Solid ON | Cycling | 15-20mA
Sleep | OFF | OFF | <1μA
Low Battery | Blinking | Normal | 5mA


<h2 data-start="4066" data-end="4080">10. License</h2>
<p data-start="4081" data-end="4182">This project is licensed under the <strong data-start="4116" data-end="4131">MIT License</strong>. See the <a data-start="4141" data-end="4159" rel="noopener" href="LICENSE">LICENSE</a> file for more details.</p><!--EndFragment-->
</body>
</html>Wiki: Battery-Powered Relay Controller
1. Introduction
Welcome to the documentation of the Battery-Powered Relay Controller! This project provides a power-efficient relay controller system that includes battery monitoring and configurable switching intervals.

2. Table of Contents
[Introduction](https://github.com/Rikonelli/battery-powered-relay-controller/wiki/_new#introduction)
[Features](https://github.com/Rikonelli/battery-powered-relay-controller/wiki/_new#features)
[Hardware Setup](https://github.com/Rikonelli/battery-powered-relay-controller/wiki/_new#hardware-setup)
[Firmware Overview](https://github.com/Rikonelli/battery-powered-relay-controller/wiki/_new#firmware-overview)
[Installation](https://github.com/Rikonelli/battery-powered-relay-controller/wiki/_new#installation)
[Operational Modes](https://github.com/Rikonelli/battery-powered-relay-controller/wiki/_new#operational-modes)
[Advanced Features](https://github.com/Rikonelli/battery-powered-relay-controller/wiki/_new#advanced-features)
[Performance Metrics](https://github.com/Rikonelli/battery-powered-relay-controller/wiki/_new#performance-metrics)
[License](https://github.com/Rikonelli/battery-powered-relay-controller/wiki/_new#license)
3. Features
Hardware
Battery: Single 18650 Li-ion battery operation.
Charging: USB-C charging using TP4056 module.
Relay Output: 5V/10A relay for controlling external devices.
Battery Monitoring: Monitors the battery voltage and triggers low-battery warnings.
Power Efficiency: Ultra-low power sleep mode with current draw less than 1μA.
Firmware
Push Button Interface: Easily toggle the device on/off or cycle through switching intervals.
Automatic Relay Toggling: Relay toggles at configurable intervals.
Low-Battery Warning: LED blinks at 5Hz when battery is low.
Watchdog Timer: Ensures system stability by resetting the system in case of a failure.
4. Hardware Setup
Components
Arduino Uno (ATmega328P 16MHz)
TP4056 Module for USB-C charging
MT3608 Boost Converter for voltage regulation
5V Relay Module for switching external devices
18650 Li-ion Battery (2600mAh)
Tactile Push Button for user input
Wiring Diagram
Refer to the [schematic diagram](https://github.com/Rikonelli/battery-powered-relay-controller/wiki/docs/schematic.png) for the wiring and component connections.

5. Firmware Overview
The firmware for the relay controller is written in C for the Arduino platform. It is designed to operate with the following features:

Push button interface to toggle the relay and adjust intervals.
Automatic monitoring of battery levels with low-battery warning.
Watchdog timer for system stability.
6. Installation
Prerequisites
Before you begin, make sure you have the following:

Arduino IDE 2.0+ installed.
avr-libc (required for Arduino Uno).
Steps:
Clone the repository:
bash
Copy
Edit
git clone https://github.com/yourusername/battery-relay-controller.git
cd battery-relay-controller/src
Open the Arduino IDE, select the Arduino Uno board, and choose the correct port.
Compile and upload the firmware to your Arduino.
Calibration:
Adjust the VOLTAGE_DIVIDER_RATIO to match your voltage divider configuration.
Set the LOW_BATTERY_THRESHOLD according to the characteristics of your battery.
7. Operational Modes
Mode	LED State	Relay State	Current Draw
Active	Solid ON	Cycling	15-20mA
Sleep	OFF	OFF	<1μA
Low Battery	Blinking	Normal	5mA
8. Advanced Features
Smart Debouncing
The push button input is hardware-filtered with a 50ms debounce, ensuring reliable button presses.

Battery Profiling
This feature uses an averaging method for battery voltage readings:

c
Copy
Edit
void checkBattery() {
  // 3-sample averaging for stable readings
  power_adc_enable();
  delay(5);  // ADC stabilization
  // ... voltage calculation ...
}
Power Optimization
The system can enter low-power sleep mode to conserve battery life:

c
Copy
Edit
void enterSleepMode() {
  power_all_disable();
  set_sleep_mode(SLEEP_MODE_PWR_DOWN);
  sleep_enable();
  sleep_cpu();
}
9. Performance Metrics
Parameter	Value
Sleep Current	0.8μA
Active Current	18mA
Wakeup Time	<50ms
Battery Life	~60 days (2600mAh)
10. License
This project is licensed under the MIT License. See the [LICENSE](https://github.com/Rikonelli/battery-powered-relay-controller/wiki/LICENSE) file for more details.