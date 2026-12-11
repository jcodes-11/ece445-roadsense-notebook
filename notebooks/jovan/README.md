# Lab Notebook - Jovan Kular (hkula2)

ECE 445, Fall 2026. Team 36, RoadSense.
Team: D'Angelo Manzo, Adam Moine, me. TA: Shengkun Cui.

Typed up on Dec 10, 2026 from my project folders, serial logs and saved event dumps.
The date on each entry is the day the work happened (from the file and log
timestamps). Days with no files or logs don't have an entry. Nothing of mine is dated between
Oct 14 and Nov 4, or between Nov 4 and Nov 29, so those weeks are empty.

Figures are Fig 1 to Fig 10. Equations are (1) to (10).

---

## What the project is (from our proposal)

- Problem: potholes and rough road are bad for bikes/scooters and cost car owners
  money. Cities find them by eye, with survey trucks, or from complaints. Side streets
  and bike lanes basically never get measured.
- Our idea: small box on a vehicle. Measures acceleration + GPS. Decides by itself when
  it hit something and saves where, when, how fast, how hard. Warns on later trips.
  Saved hits go on a map.
- High-level requirements (design doc 1.3), short version:
  1. >= 100 samples/s motion data, >= 1000 samples/s analog accel, classify each event
     within 1 s, run 30 min without losing data
  2. on a surveyed route (60+ potholes, 30+ speed bumps): detect 90% of potholes,
     classify 80% right, <= 1 false event per km. All on the microcontroller.
  3. each event within 10 m of the real spot, trips combined into one campus map,
     warning before a known hazard
- My job (team contract): "Computing" = everything off the microcontroller. Host
  software, the map, routing. I also ended up writing a firmware project + tests for
  the board in November.

---

## Sept 18, 2026

Goal: finish the proposal. Figures, parts list under budget, risks, open decisions.

- Made the 3 proposal figures: visual aid (Fig 1), block diagram (Fig 2),
  enclosure/mounting drawing (Fig 3).
- Architecture at this point: BMI270, analog accelerometer (ADXL356) + op-amp front
  end, MAX-M10S GPS, STM32F411, microSD, buzzer, Raspberry Pi for the hard
  classification cases.
- Budget is $150 for the team. Parts list written against that.
- Listed the decisions we can't make until we measure something. Ones that matter:
  - trigger level for an event. Can't come from theory, needs real recordings.
  - is the F411 big enough (memory)
  - which campus streets have bad GPS
- Cut: cameras (~$150 by themselves), training on the device, wireless.
  Routing = bonus, build last.
- Risks written down: no spare of the expensive chip, first board has a mistake,
  campus GPS, classifier under 80%, trying to do too much.
- Plan: start with whatever needs no hardware.

Tilt error if we used a 1-axis analog accelerometer mounted at angle θ:

    error = 1 - cos θ                                   (1)

15° -> 1 - 0.966 = 3.4%. That's why the proposal says mount within 15° of level.

![Fig 1](fig01_visual_aid.png)
Fig 1. Visual aid from the proposal.

![Fig 2](fig02_block_diagram.png)
Fig 2. Block diagram from the proposal.

![Fig 3](fig03_mechanical.png)
Fig 3. Enclosure and mounting.

---

## Sept 25, 2026

Goal: team contract.

- Roles: Adam = analog path + board. D'Angelo = embedded software. Me = computing
  (everything off the MCU).
- Lead means responsible for progress, not the only one allowed to touch it.
- Signed today.

---

## Oct 1, 2026

Goal: write my subsystem sections + R&V tables for the design doc.

Wrote 2.3.5, 2.3.6, 2.3.7.

- 2.3.5 Embedded processing and timing. 6 requirements. Main ones: 30 min recording
  with no gaps in sequence numbers, classification within 1 s, CPU load < 25%.
- 2.3.6 Data storage. 5 requirements, written for a microSD card. One record per event
  (class, severity, location, speed, time). Records have to survive power loss, test
  it 10 times.
- 2.3.7 User warning. 5 requirements. Sound within 30 m of a saved hazard, >= 80 dB at
  1 m, >= 2 s before the hazard at 30 km/h, no touching the device while moving.
- Warning is a sound, not a light. A rider can't look at a screen.

(Dec 9 note: the SD card got dropped later, events go in the STM32's own flash. So
some of 2.3.6 doesn't apply anymore. See Dec 9.)

---

## Oct 2, 2026

Goal: tolerance analysis. Can we actually tell a pothole from a speed bump using
motion only? Also software design, risk, ethics sections.

Quarter-car model (Gillespie). One corner of the car = two masses on springs.

| | value |
|---|---|
| body mass over one wheel, m_s | 300 kg |
| wheel + hub, m_u | 40 kg |
| suspension spring, k_s | 20,000 N/m |
| suspension damping, c_s | 1,500 N·s/m |
| tire stiffness, k_t | 200,000 N/m |

    f_body  = (1/2π) √(k_s/m_s)         = 1.30 Hz           (2)
    f_wheel = (1/2π) √((k_s+k_t)/m_u)   = 11.80 Hz          (3)

Hand check: √(20000/300) = 8.16 rad/s, /2π = 1.30. √(220000/40) = 74.2, /2π = 11.8. ok

Inputs:
- speed bump: 3.7 m long, 90 mm high, 15 mph (6.7 m/s). On it for 3.7/6.7 = 0.55 s.
  Half sine.
- pothole: 0.5 m long, 60 mm deep, 30 mph (13.4 m/s). Over it for 0.5/13.4 = 37 ms.
  Tire only falls ~7 mm before the far edge. The real event is the climb out, ~11 ms.

Ran it in `quarter_car.py` at 2 kHz, took the spectrum of body acceleration, then

    R = (energy 0.8 to 3 Hz) / (energy 8 to 40 Hz)        (4)

| | slow band | fast band | R |
|---|---|---|---|
| speed bump | 3.71e-2 | 6.26e-4 | 59.3 |
| pothole | 4.94e-6 | 3.41e-4 | 0.01 |

About 4,000x apart. Put the line at R = 1, lots of margin both sides. Bump hits the
body mode, pothole hits wheel hop (Fig 4).

- Extra check for free: pothole starts by going down, bump starts by going up.
- Useful signal goes to ~40 Hz. 100 samples/s is too tight for a filter, so the design
  doc asks for 400 samples/s from the motion sensor.
- Bikes: no suspension, ring at 15 to 40 Hz. Need their own boundary from real bike
  data.

Also wrote software sections 2.5.1 to 2.5.6, risk analysis, ethics. Main ethics point:
what we save is location data about a person.

(Dec 9 note: we never built the R classifier. Still the plan if someone continues.)

![Fig 4](fig04_tolerance_simulation.png)
Fig 4. Simulation: road input, body acceleration, spectra. Bump vs pothole.

---

## Oct 9, 2026

Goal: breadboard demo prep. Get a vibration signal into the ESP32 without frying it,
see it on screen, then make LEDs react to hits.

Why a dev board: our PCB won't be ready in time for the breadboard demo, so the demo
runs on an ESP32 dev board. Worked on this about 1:30 to 4:20 pm.

Parts: ESP32-WROOM-32UE dev board, piezo vibration sensor (DigiKey MSP1006-ND),
PS1240P02BT buzzer, LEDs, 330 Ω, 2x 100k, 10k, 2x 1N4148, 0.1 µF.

Input circuit (Fig 5). Piezo can make tens of volts and goes negative. ESP32 pin takes
0 to 3.3 V only.

- 2x 100k divider biases the sensor node to mid supply:

      V_A = 3.3 · R2/(R1+R2) = 3.3 · 100k/200k = 1.65 V       (5)

- 10k in series into GPIO34 to limit current
- two 1N4148 clamp it to ~0.6 V past each rail
- 0.1 µF across the supply by the divider
- Checked the bias node with a meter: about 1.6 V. Agrees with (5).

Buzzer on GPIO25. It's a passive buzzer, needs a tone. Steady HIGH = one click then
nothing (looks broken, isn't). LED on GPIO26 through 330 Ω.

Signal test sketch (`roadsense_signal_test.ino`): no detection, only the signal.
Samples at 2 kHz, keeps the biggest value in each 5 ms window, plots at 200 pts/s,
plus an envelope that decays slowly (0.93 per point). Had to do it this way because a
piezo spike is a few ms long and the plotter misses it otherwise.

Signal showing on the laptop by about 3:20 pm. Flick the sensor or tap the board ->
clear spike on the plotter.

Second half: LED ladder. Blue = quiet, yellow = one hit, red = 3 hits close together.

- Wired blue on GPIO26 (100 Ω), yellow GPIO27 (330 Ω), red GPIO33 (330 Ω). Blue gets
  the smaller resistor since a blue LED needs ~3.0 V and the pin is only 3.3 V.
- First try after replugging: red flashed once, then nothing. Working a few minutes
  later (didn't write down what fixed it).
- Set the hit threshold to 7 counts by eye from the plot. The plot shows idle noise
  reaching +8.4 / -7.6 though, so 7 is probably too low. Left it for today.

Problems today:
- Serial Monitor = garbage. It was at 9600, sketch is 115200. Changed it.
- Startup report scrolls by too fast. Read the port from a script after a reset.
- Some LEDs didn't light. Wrote `led_test.ino` (each LED on for 2 s, one at a time).
  The dead ones were in backwards. Flipped them.

![Fig 5](fig05_breadboard_wiring.png)
Fig 5. Breadboard wiring: piezo front end, buzzer, LED.

---

## Oct 14, 2026

Goal: get the ladder ready for the breadboard demo. Fix the threshold. Write the demo
script.

Measured on this board (the sketch prints it at startup):

    resting = 1833 counts -> 1833/4095 · 3.3 = 1.477 V          (6)

Lower than the 1.65 V from (5). Doesn't matter, the sketch measures resting at startup
and works from that. Idle noise = 16 counts peak to peak, so about ±8.

Threshold: the 7 from Oct 9 is inside the noise, so yellow could trigger on nothing.
Changed it to 12 (about 1.5x the noise).

Final settings in `roadsense_ladder.ino`:
- threshold: 12 counts from resting
- red = 3 hits inside 2000 ms
- red holds 3000 ms after the last hit
- hold-off 150 ms after each hit. One tap rings for a few ms and was counting as a
  bunch of hits.
- detection at 1000 Hz, plot at 100 Hz with peak hold
- only one LED on at a time

Other annoying stuff:
- port name changes every time I replug, IDE says not connected. Reselect port.
- closed Serial Monitor still held the port (leftover helper process). Killed it.
- Serial Plotter came up at the wrong baud once. Set to 115200.

Demo plan: we hit the underside of the breadboard and that stands in for a pothole
(not shaking the sensor itself). Wrote a short script and a longer one for the demo.

---

## Nov 4, 2026

Goal: full firmware project + dashboard ready for the PCB, with everything testable
without the board already tested. Also the individual progress report.

How the day went (breadboard demo was at about 10 am):
- ~8:40 got the KiCad schematic from the team.
- Installed STM32CubeIDE 2.2, then STM32CubeMX 6.18.1 separately. CubeIDE 2.2 doesn't
  come with CubeMX anymore, and its "empty project" has no HAL in it.
- CubeMX on first launch: the MCU search listed every part no matter what I typed.
  Its data refresh had failed. Restarting it fixed that.
- The CubeMX window barely responded, so the project was generated from its command
  line and built without opening the IDE.
- 10:07 had the binaries (bin/elf/hex) and zipped the project for the team.
- Flashing: we had no ST-LINK. PCB was plugged in over USB but I did not get the
  firmware onto it before the demo. The demo ran on the ESP32 breadboard.
- Looked at using the ESP32 as a Black Magic Probe to program the STM32. The ESP32
  already had Black Magic firmware on it (v1.9.1). Didn't finish that today.
- Wrote down two ways to flash for whoever has a programmer: ST-LINK on J2, or USB
  DFU (pull BOOT0 high at R5, reset, board shows up as 0483:DF11).
- Evening: wrote the progress report.

Schematic check. Pulled the netlist out of the KiCad file (196 nets, all 49 MCU pins)
so the pin map is from the schematic and not from memory:

| | pins |
|---|---|
| BMI270, SPI1 | SCK PA5, MISO PA6, MOSI PA7, CS PB0, INT1 PA4 |
| LSM303DLHC, I2C1 | SCL PB6, SDA PB7, addr 0x19, INT1 PB5 |
| MAX-M10S, USART2 | TX PA2, RX PA3, time pulse PA8 |
| USB | PA11/PA12 through 22 Ω, no bridge chip |
| LED D2 | PB2, active high, 1k |
| SWD (J2) | 3V3, GND, SWDIO, SWCLK, NRST |

Things I found doing this:
- BMI270 is on SPI. My driver was I2C. Rewrote it for SPI.
- only one LED we can control (D3 is just the power light)
- no memory chip on the board
- I2C pull-ups are 10k (weak) -> run the bus at 100 kHz

Clock: 8 MHz crystal, /8, x192 = 192 MHz. /2 = 96 MHz system, /4 = 48 MHz USB exactly.
Not 100 MHz, since you can't get exactly 48 out of that.

Filter (`rs_dsp.c`), one pole low-pass:

    y[n] = y[n-1] + α (x[n] - y[n-1]),   α = 1 - exp(-2π f_c/f_s)     (7)

Where α comes from: an RC low-pass with cutoff f_c has its pole at s = -2π f_c.
Sampled every 1/f_s seconds that pole lands at z = exp(-2π f_c/f_s), and α is 1 minus
that.

- noise filter: f_c = 15 Hz, f_s = 100 Hz -> α = 1 - e^(-0.942) = 0.610
- gravity tracker: f_c = 0.3 Hz -> α = 1 - e^(-0.0188) = 0.0187
- detection signal = filtered accel minus gravity estimate
- gravity estimate frozen during an event, release at half the threshold, 400 ms
  cooldown

Sensor gotchas (these ate time):
- BMI270 needs an 8192-byte config image at every power-on. Without it: answers with
  chip ID 0x24, then reads zero forever. Image is from Bosch's sensor API.
- BMI270 SPI read = one dummy byte first
- LSM303DLHC accel has no ID register. Check it by writing a control register and
  reading it back.
- LSM303DLHC multi-byte read needs bit 7 of the sub-address or all axes come back the
  same. Data is 12 bit, left justified.
- scale: BMI270 ±4 g = 8192 counts/g. LSM303DLHC ±4 g = 2 mg/count, so full scale is
  2047 x 2 mg = 4.094 g (not 4.000)

Link to the laptop: text lines. D = sample, S = status, G = position, E = event,
T = thresholds. Everything in thousandths as integers. -2147483648 = no reading.
Commands: PING, TB, TL, LED, DIAG, RST.

Results:
- build: 0 errors, 0 warnings. 78,752 + 708 bytes = 15.2% of flash. RAM 16,580 bytes
  = 12.7%.
- unit tests: 106 checks in 6 suites, all pass, no hardware. (filter/detection 15,
  axis mapping 9, GPS parser 22, message format 25, log writer 16, conversion 19)

Stuff that went wrong:
- GPS parser tests failed. Parser was fine, I had made up the checksums in my test
  sentences. Computed the real XOR ones.
- conversion test failed on LSM303 full scale. Code was right, my expected number was
  wrong (4.094, see above).

Hardware tests to run once we have the board (wrote the list today): power first,
STM32 over SWD, LEDs, BMI270 comms, LSM303DLHC comms, static acceleration (this one
proves the scaling), shake detection, GPS, CSV logging, full integration.

Progress report done. Fig 6 is from running the real filter code on my laptop: one
event at t = 9.04 s, nothing from tilting the sensor 90°. So the gravity tracker works.

![Fig 6](fig06_dsp_response.png)
Fig 6. Filter + detection response (progress report figure).

---

## Nov 29, 2026

Goal: find a BMI270 fast. We need one.

- Looked for somewhere near Chicago to buy one the same day.
- What I found:
  - SparkFun 6DoF IMU Breakout, BMI270 (Qwiic), part SEN-22397, about $15
  - smaller version of the same board, SEN-22398, about $18
  - Arduino Nano 33 BLE Sense Rev2 has a BMI270 on it. Whole board, not a breakout,
    but fine for testing the sensor.
  - Micro Center in Chicago sometimes has SparkFun boards. Couldn't confirm stock, need
    to call first.
  - online (SparkFun or DigiKey) is 1 to 3 days
  - SparkFun's older BMI270 board (SPX-17353) is retired, don't order that one
- Didn't write down why we needed it or whether we bought one. Two days later (Dec 1)
  the BMI270 on the PCB was giving "no reading" on almost every line, and by Dec 3 it
  was reporting.

---

## Nov 30, 2026

Goal: my slides for the mock presentation.

- 4 front-end slides: data path, live dashboard, hazard map, logging/verification.
  Plus intro + conclusion slides.
- Dashboard picture is from simulation mode and says so.

---

## Dec 1, 2026

Goal: read real data off the PCB over USB. Get the dashboard and hazard tools working
with it.

Setup: PCB on USB to my laptop, in the lab, 18:34 to 19:25.

```
[PCB: STM32 + BMI270 + LSM303DLHC + GPS] --USB--> [laptop: serial log + dashboard]
   on the bench, hit by hand
```

 Shows up as USB serial,
vendor 0483 product 5740. Doesn't send anything until the laptop opens the port (DTR).

- Saved console output to log files. 5 logs, longest has 34,576 sample lines.
- Board's saved event list: 24 events, all dated Dec 1 (UTC), impacts 0.602 g to
  1.221 g. Nothing under 0.6 g. Matches the 0.6 g trigger the firmware had today.
- Hit the board on the bench and pulled the hits out of the live stream: 16 hits,
  18:35:43 to 18:49:21, 0.46 g to 1.97 g. 10 medium, 6 high.
- Rewrote the dashboard (`main.py`, `protocol.py`).
- Wrote `hazards.py`: saved event list -> position, speed, impact in g, severity
  (low < 0.3 g, medium 0.3 to 0.8, high > 0.8).
- New test file for the event-list parser, 26 checks. Total now 132.
- First version of the campus route tool (`build_campus_map.py`).

PROBLEM: BMI270 not reporting. Its fields in the live stream were the "no reading"
value on almost every line:

| log | sample lines | BMI270 no reading |
|---|---|---|
| 18:34 | 1,370 | 1,370 |
| 18:35 | 34,576 | 34,082 |
| 18:41 | 1,354 | 862 |
| 18:47 | 30,245 | 30,245 |
| 19:24 | 8,109 | 8,109 |

LSM303DLHC was fine on every line, so detection today was LSM303 only. Changed the
dashboard to draw a gap for "no reading". Before that it tried to plot -2,147,483,648.

Preview pictures from today use fake data and have SIMULATED in the file name (Fig 7).

![Fig 7](fig07_dashboard_simulated.png)
Fig 7. Dashboard layout. Simulation mode, not real data.

---

## Dec 2, 2026

Goal: get D'Angelo's first real drive on the map. Get ready for the final demo.

- Parsed his event list: 32 events, 1 damaged line skipped. 24 from Dec 1 away from
  campus, 8 on campus on Dec 2 (UTC dates).
- Built the hazard map and route map from it.
- Wrote the command line tool (`roadsense_cli.py`): start, ports, monitor, dump, map,
  routes, last, test. Finds the board by USB vendor ID.
- Looked for a memory chip on the schematic. None. So saved events are in the STM32's
  own flash.
- Wrote the final demo script.

Problems:
- map tool crashed right after writing the file. `as_uri()` doesn't work on a relative
  path. Fixed with `resolve().as_uri()`.
- map said "Access blocked" on every tile. I had opened the page as a file and the
  OpenStreetMap servers refuse that. Served the folder at `http://127.0.0.1:8446`,
  tiles loaded.

Open question: 5 of the 32 events are under the 0.6 g trigger (0.505 to 0.596 g), all
from the campus part. Yesterday's 24 had none under 0.6. Don't know why yet.
(answered Dec 9)

Also noticed: first live line in the dump has board time 1,995,553 ms = 33 min of
uptime. So the board doesn't only print the list at startup.

---

## Dec 3, 2026

Goal: final demo + project video. Whole system outdoors: board, live plots, map.

Setup: PCB on USB to the laptop, outside. Port `/dev/cu.usbmodem3766369332351`.

```
[GPS antenna] --U.FL--> [PCB] --USB (power + data)--> [laptop: console / dashboard / map]
   carried by hand, laptop is the only power source
```

What the board was doing:
- both accelerometers reporting now. BMI270 problem from Dec 1 is gone.
- reprints its whole event list by itself. Timed it for 60 s: new list every 5.7 s,
  10 full lists, each takes ~0.7 s.
- full list at 11:11: 173 events, numbered 1 to 173, no gaps, ends with
  END_OF_EVENTS. All 173 have a position. 149 are on campus (Fig 8).
- event 173: 17:11:39 UTC (11:11 local), 0.1 km/h, 2.24 g. That's us handling the board
  outside a few minutes before. So GPS had a fix today.
- 20 s of data = 1,843 sample lines, zero status (S) lines, zero position (G) lines.
  The build on the board doesn't send them. That's why the dashboard's status and GPS
  boxes are empty. GPS itself is fine.

Problems, in the order they happened:
1. Map tiles blocked again. OpenStreetMap gave 403 even over localhost. Tried CARTO:
   needs an API key now. Esri World Street Map works. Changed every map template and
   rebuilt.
2. Dashboard and console can't both read the board. One program per serial port. Stop
   one, then connect the other.
3. Hits by hand weren't saving. Hits right where event 173 was recorded added nothing.
   Could be the firmware's duplicate filter (drops a hit near an existing event) or
   the GPS, which had just been power cycled. Didn't separate the two. Later hits did
   save: event 174 at 11:51:58 (0.30 g), event 175 at 11:52:53 (0.30 g, 4.5 km/h).
4. Board can't record without a computer. Schematic has 3 connectors: USB (J1), SWD
   (J2), antenna (J3). No battery. Unplug = off. Saved events are safe though:
   unplugged, replugged, list came back complete.
5. Buzzer. It's fitted where the status LED was. Tried driving it from the laptop with
   the LED command (3 short, 1 long). Board didn't answer PING and I can't confirm
   the buzzer made a sound. NOT verified.

Made today:
- a map page that starts empty and only shows events after a set time (used 11:38).
  Easier to see a new hit on video. It showed 174 and 175.
- laptop beep test: listens to the live stream, beeps on a jolt over 4.0 m/s². Wrote
  it and started it. Didn't write down a result.
- requirements demo map with made-up data. Says SIMULATED on the page.

End of day: 175 events on the board. Both maps rebuilt from real data.

![Fig 8](fig08_hazard_map_campus.jpg)
Fig 8. The 149 events recorded on campus.

---

## Dec 7, 2026

Goal: final presentation slides in the ECE template with real figures. Script.

- My slides: front-end data path, live dashboard, hazard map, conclusions + further
  work.
- Swapped the simulated pictures for real ones: campus hazard map (Fig 8), two-route
  map (Fig 9), one recorded impact (Fig 10).
- Re-ran all the test suites to check the number on my slide. It's 132 checks in 7
  files, not 106. Fixed the slide.
- Wrote a ~5 min script.

Talk outline (my part):
1. one cable is the whole link. Board detects and stores by itself.
2. dashboard: raw axes, combined, gravity removed, threshold line
3. hazard map: dot per hit, colour = severity, 30 m ring, routing
4. what we didn't meet, conclusions, further work

Mistake I found later: slides said the trigger is 0.6 g. That was the Dec 1 value.
See Dec 9.

![Fig 9](fig09_routes.jpg)
Fig 9. Fastest route (blue) vs hazard-avoiding route (green), ECEB to Illini Union.

---

## Dec 9, 2026

Goal: my final report sections (2.4 and 3.4) + the R&V table. Check every number
against the logs.

Sampling rate. From the timestamps the firmware puts on each sample, Dec 3 log,
35,301 samples in a row:

    f = 1 / T_mean = 1 / 11.02 ms = 90.7 Hz                 (8)

| | |
|---|---|
| median interval | 11.0 ms |
| mean | 11.02 ms |
| 95th percentile | 12 ms |
| max | 49 ms |
| over 15 ms | 0.06% |

Requirement is 100 samples/s. We're 9.3% short. Sampling runs in the main loop along
with GPS handling, the proximity check and sending each line, so the period comes out
at 11 ms and not 10. The long gaps line up with the board reprinting its event list.
Fix would be a timer interrupt for sampling.

Threshold is 0.29 g, NOT 0.6 g. Computed the impact of every stored event:

    impact = | √(Ax² + Ay² + Az²) / 9807 - 1 |     (in g)        (9)

(stored values are thousandths of m/s², 9807 = 1 g). Over the 173 events: smallest
0.291 g, 28 events under 0.30 g, largest 2.241 g. D'Angelo's part of the report says
he lowered the threshold to 0.29 g during road testing because it was missing small
bumps.

That answers the Dec 2 question. Trigger was 0.6 g on Dec 1 (smallest event 0.602 g)
and got lowered after, so events under 0.6 g start showing up in the campus data. My
report text, the R&V table and Fig 10 all had 0.6 g. Fixed all three to 0.29 g.

Fig 10: one impact from the Dec 3 live stream, gravity removed. Peak 4.63 g. Both
accelerometers track each other the whole way.

Host tool distances use the standard haversine formula:

    d = 2R · asin( √( sin²(Δφ/2) + cos φ1 · cos φ2 · sin²(Δλ/2) ) )     (10)

with R = 6371 km, φ = latitude, λ = longitude. Route tool adds a time penalty to any
road segment within 15 m of a hazard.

R&V status, all 32 requirements from the design doc:
- met: 4
- partly met: 7
- not met: 4
- not verified: 13
- superseded by a design change: 4

Met = detection runs on the board alone, trips combine into one map, firmware and
host agree on the threshold, no user interaction needed.
Not met = 100 samples/s (got 90.7) and the three classification ones (never built).
Superseded = the microSD and analog channel requirements. Neither is on the final
board.
Not verified = anything that needed a scope, a sound level meter, or a surveyed route.

Parts cost for one board: 50 parts, $49.48 (team parts list, some prices are
estimates).

Report outline (my sections):
- 2.4 Front-end application: design procedure, message format, live display, hazard
  map + route selection, verification without hardware
- 3.4 Front-end and system-level verification: event retrieval and position, sampling
  rate, threshold and impact, requirements not verified

![Fig 10](fig10_impact_trace.png)
Fig 10. One recorded impact, gravity removed. Measured Dec 3, 2026.

---

## Dec 10, 2026

Goal: get the semester's record into one notebook for checkout.

- Went through the project folders, serial logs and event dumps. One entry per day
  that left dated files.
- Recomputed the December numbers from the logs today where I could (Dec 1 lab hits
  and BMI270 line counts, Dec 1 and Dec 2 event counts).

---

## References

1. T. D. Gillespie, Fundamentals of Vehicle Dynamics, SAE International, 1992.
   (quarter-car model, Oct 2)
2. STMicroelectronics, STM32F411xC/xE datasheet and reference manual RM0383.
   (clock + USB, Nov 4)
3. Bosch Sensortec, BMI270 datasheet, and the BMI270 Sensor API on GitHub.
   (config image, SPI read format, Nov 4)
4. STMicroelectronics, LSM303DLHC datasheet. (registers + scaling, Nov 4)
5. u-blox, MAX-M10S datasheet and integration manual. (GPS, Nov 4)
6. TDK, PS1240P02BT piezo buzzer datasheet. (passive buzzer, Oct 9)
7. Leaflet map library, https://leafletjs.com. (maps, Dec 1 to 3)
8. Esri World Street Map tile service. (map background, Dec 3)
9. IEEE Code of Ethics. (ethics section, Oct 2 and final report)
10. ECE 445 course website: final report guidelines, lab notebook requirements.
11. SparkFun, 6DoF IMU Breakout BMI270 (Qwiic), SEN-22397 product page. (Nov 29)
