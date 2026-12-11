# Lab Notebook - Jovan Kular (hkula2)

ECE 445, Fall 2026. Team 36, RoadSense.
Team: D'Angelo Manzo, Adam Moine, me. TA: Shengkun Cui.

Typed up on Dec 10, 2026 from my project folders, serial logs and saved event dumps.
The date on each entry is the day the work happened (from the file and log
timestamps). Days with no files or logs don't have an entry. In some weeks I was helping
Adam and D'Angelo with their parts and left no files of my own. Those weeks are short
entries marked "from memory". What they were working on is taken from the schedule
table in our final report. I have nothing for Oct 19 to 25.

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

Numbers that went in the proposal's problem section (sources as cited there):
- TRIP: rough urban roads cost US drivers about $130 billion a year, about $1,049 per
  driver
- AAA (2016): pothole damage about $3 billion a year, 16 million drivers, ~$300 a repair
- ASCE 2025 report card: US roads get a D+, 39% of major roads poor or mediocre
- NHTSA: 1,166 cyclists killed in crashes with cars in 2023
- FHWA: about $6.3M to set up road data collection for an average state, $3.4M a year
  to keep it going

How roads get measured now and what's wrong with each:
1. someone drives around and scores it by eye. Slow, and two raters disagree.
2. survey truck with lasers. Expensive, so it only goes on main roads. Never bike lanes.
3. people call 311. No exact spot, no depth, no way to rank it.

Parts and rough prices (budget $150, list comes to about $135):

| part | about |
|---|---|
| BMI270 motion sensor | $8 |
| ADXL356 analog accelerometer (or ADXL1002, one axis, $28) | $38 |
| MCP6004 op-amp | $1 |
| MAX-M10S GPS | $25 |
| GPS antenna | $8 |
| STM32F411CEU6 | $8 |
| crystal + caps | $1 |
| microSD socket + 32 GB card | $8 |
| Raspberry Pi | $0, already have one |

Architecture call made today: split the computing. STM32 does the sampling and timing
(that's the custom PCB). The Pi does storage and the harder classification. Didn't want
the Pi sampling the sensors directly, Linux timing jitter would make the sensor
alignment impossible to prove.

Risks, most likely to stop us first:
- R1 no spare of the analog chip ($28 to $38, needs an oven to solder). Medium.
- R2 first board has a mistake. High. Costs 2 to 3 weeks.
- R3 GPS bounces off tall buildings on campus, 10 to 30 m off. High in some spots.
- R4 classifier doesn't reach 80%. Medium.
- R5 not enough surveyed defects to prove 90% (need to know where 60+ potholes are).
- R6 vibration shakes a connector loose. Medium.
- R7 money. ~$135 of $150, nothing spare.
- R8 software harder than it looks (interrupt timing, file writes that block).
- R9 bikes don't behave like the car model. High, expected.
- R10 trying to do too much. High.

Order of work (stages, not dates):
1. things that need no hardware: board cost, order a dev board and breakouts, start the
   campus survey, get the toolchain working
2. learn from real data: dev board in a car, check the slow/fast band idea, set trigger
   levels from recordings
3. design and order the board
4. software in order of risk: storage and timing first, then sensors, then filters,
   the deciding logic last
5. assemble, bring up one section at a time (power, sensors, storage), 30 min test,
   campus drive

From the plan: the survey and the early recordings are the most time-critical work
even though they need no finished hardware.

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

Ground rules we agreed:
- everyone at the weekly TA meeting and the weekly work session. Can't make it = say so
  24 h ahead.
- come having done what you said, or say beforehand that you couldn't
- answer messages within 24 h on weekdays
- nobody commits the team to a deadline without checking with the team
- say early when you're falling behind

How we run things: shared agenda doc anyone can add to, notes that record what was
decided and who does what by when, shared task list with owners and due dates.

The three areas only meet at integration, which is late. So the interfaces between
them get agreed early and written down.

Also in the contract: a forward camera on the on-board computer is a later extension,
only after the board and the motion sensing work.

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

The plan changed a lot this week (group chat with Adam and D'Angelo), so the doc had to
be reworked to match. Also went through the rubric feedback we got back.

All the requirements I wrote, with how each gets checked:

2.3.5 (STM32F411 reads the motion sensor over I2C, the analog front end through its
ADC, GPS over UART, and stamps every reading against the GPS timing pulse):
- sample all 3 sources at full rate for 30 min, no lost or corrupt records (read the
  log, check checksums and sequence numbers)
- classification within 1 s (repeatable impulse on the enclosure, 20 trials)
- CPU load under 25% (toggle a spare pin, measure duty cycle on a scope)
- two 16 kB buffers, survive an 800 ms storage stall, count any overrun
- clock locked to the GPS pulse, drift under 100 µs between pulses
- close the log within 500 ms of the stop control

2.3.6:
- every event stored with all 5 fields
- 30 min retained, every record checkable
- records survive power loss (10 interruptions)
- return the hazards near a location within 200 ms (toggled pin + scope)
- no single write holds the interface longer than 800 ms

2.3.7:
- warning fires between 25 and 35 m before a saved hazard
- >= 80 dB at 1 m (sound level meter, then again in a car at 30 km/h)
- >= 2 s before the hazard at 30 km/h
- <= 1 warning per km over 5 km of road with nothing recorded
- whole trip without touching the device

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

Simulation settings: 2000 Hz step, 3 s run, scipy `solve_ivp`, Welch spectrum.

Software design sections I wrote, one line each:
- 2.5.1 acquisition + timing: BMI270 data-ready interrupt, analog through the ADC on a
  hardware timer, GPS pulse-per-second captured by a timer. Timestamps for everything
  in between are interpolated from the counter.
- 2.5.2 filtering + orientation: sample the analog channel fast, reduce to 1000
  samples/s with an FIR filter. Orientation from accelerometer + gyro (complementary
  filter) so gravity can be taken out.
- 2.5.3 detection: event when the vertical signal leaves its slow-moving baseline by
  more than a threshold. Minimum spacing between events. Throw out events that are
  mostly forward/sideways (braking, cornering).
- 2.5.4 classification: ratio R from (4), sign of first motion, and duration x speed =
  physical length of the defect.
- 2.5.5 logging: fixed-length records, two buffers used in turn (a card can pause over
  100 ms), sequence number + checksum on every block.
- 2.5.6 lookup + warning: hazards stored grouped by area so only nearby ones get
  searched. Minimum gap between warnings.

Risk analysis: biggest risk is the analog front end + ADC. The failure to worry about
is aliasing. Anything above half the sample rate folds down and looks like a slow
signal that was never on the road.

Ethics: the main issue is privacy of whoever carries the device. de Montjoye et al.
(2013): four time-and-place points are enough to pick out 95% of people in a mobility
data set. What we save is location data about a person.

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

Checks before plugging in:
1. node A about 1.65 V with nothing touching the piezo
2. diodes the right way: D1 points toward 3V3, D2 toward node A
3. LED long leg to the resistor, short leg to GND
4. nothing bridging 3V3 to GND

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

How the code counts: it keeps the times of the recent hits and counts how many fall
inside the last 2000 ms. On power-up the lamps walk blue, yellow, red, then blue stays
on, which also proves all three LEDs work.

A capacitor stretches the piezo pulse. The film by itself gives a pulse of about 25 µs,
too short to catch at 1000 samples a second. With the capacitor it's about 5 ms.

Demo plan: we hit the underside of the breadboard and that stands in for a pothole
(not shaking the sensor itself, and don't touch the film). Wrote a short script and a
longer one. Script outline:
1. what it is: feels an impact, decides how rough, shows it on 3 lights, all on the
   board
2. the board left to right: piezo, bias resistors (rests at 1.477 V), capacitor,
   protection diodes
3. the decision: measures its own resting level, hit = 12 counts (noise is 8), 150 ms
   lockout, blue/yellow/red rules
4. run it

Same week, from memory: Adam finished the schematic and started the PCB layout and
routing (Oct 12 to 18 in our schedule). I helped him with that. Details are in his
notebook.

---

## Week of Oct 26 to Nov 1, 2026 (from memory)

Goal: help D'Angelo get ready for PCB assembly.

- D'Angelo started the firmware this week and got things ready for assembling the PCB.
  I helped him with that.
- No files or logs of mine from this week. Typed up Dec 10 from memory. Details are in
  D'Angelo's notebook.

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

Three things I had assumed that the schematic says are wrong. Each one would have given
firmware that builds and runs but reads nothing:

| | I assumed | schematic says | what changed |
|---|---|---|---|
| microcontroller | STM32F103C8T6 | STM32F411CEU6 (UFQFPN-48) | different HAL. This one has an FPU, 512 kB flash, 128 kB RAM (the F103 has 64 kB flash, no FPU) |
| BMI270 bus | I2C, address 0x68 | SPI1, chip select PB0 | rewrote the driver's transport |
| LEDs | several | one (D2 on PB2). D3 is across the supply | states shown by blink pattern |

Also from the schematic:
- no microSD socket, so logging moved to the laptop side
- USB goes straight to PA11/PA12, no bridge chip, so USB CDC is the only data path
- I2C pull-ups are 10k (weak) -> run the bus at 100 kHz

Several days of firmware had been written for the wrong processor. Should have read
the schematic first and not gone by the part number I was told.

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

Line formats:
- `D,<board_ms>,<bmi x,y,z>,<lsm x,y,z>,<bmi filt>,<lsm filt>,<bmi dyn>,<lsm dyn>,<flags>`
  100 per second
- `S,<board_ms>,<bmi status>,<lsm status>,<gps status>,<rate>,<events>,...` 2 per second
- `G,<board_ms>,<fix ok>,<lat>,<lon>,<speed>,<sats>,...` 1 per second
- `E,<board_ms>,<sensor>,<peak>,<threshold>,<duration>,...` when an event fires
- `T,<bmi threshold>,<lsm threshold>` reply to a threshold change

Bandwidth check: a D line is about 70 bytes. 70 x 100 = 7 kB/s, about 78 kbit/s with
start and stop bits. 115200 baud only carries ~11 kB/s, too tight once S, G and E lines
are added. Matters only if a UART bridge is used (then 460800). Our board is native
USB, where the baud setting is ignored.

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

Hardware tests to run once the firmware is on the board (from the progress report):

| # | test | how | pass |
|---|---|---|---|
| 1 | LED | power on, watch startup | LED on PB2 responds |
| 2 | LSM303DLHC there | write CTRL_REG1_A, read back | value matches |
| 3 | BMI270 there | send config image, read status | chip ID 0x24, status ok |
| 4 | static accuracy | board still and level, 60 s | both read 9.81 ± 0.3 m/s², dynamic < 0.1 |
| 5 | orientation | rest on each of 6 faces | magnitude steady within 0.3 m/s² |
| 6 | tilt rejection | rotate 90° over ~5 s | no event |
| 7 | impact detection | 10 hits with pauses | 10 events |
| 8 | sensor agreement | compare the two sensors on the same hits | peaks within 20% |
| 9 | GPS fix | antenna on, outdoors | valid fix, within 10 m of a known point |
| 10 | sustained run | 5 min, everything on | 100 ± 5 Hz, nothing dropped |

Before any of that: continuity check, 3.3 V rail to GND must not beep, and look at every
fine-pitch joint under magnification.

Backup plans written today:
- no programmer -> use the STM32's built-in USB bootloader (BOOT0 high during reset)
- one sensor doesn't answer -> the other still works, firmware carries on with one
- I2C errors -> already at 100 kHz because of the weak pull-ups
- noise higher than expected -> thresholds can be changed from the laptop while running
- link can't keep up at 100 Hz -> send fewer plot lines, detection still runs at full
  rate
- no GPS fix indoors -> expected. Events get logged with "no valid location".

Progress report done. Fig 6 is from running the real filter code on my laptop: one
event at t = 9.04 s, nothing from tilting the sensor 90°. So the gravity tracker works.

Where things stand tonight: software side is ahead (firmware, protocol, dashboard, tests
all done and it builds for the board). The system side is behind, none of it has run on
the PCB yet. That's down to getting a programmer, and it has cost about a week.

![Fig 6](fig06_dsp_response.png)
Fig 6. Filter + detection response (progress report figure).

Rest of this week (Nov 2 to 8), from memory: Adam was doing the PCB review, component
and footprint checks and final layout prep. D'Angelo was assembling and soldering the
PCB, troubleshooting the hardware, and working on USB communication and the LSM303. I
helped both of them. My own part that week is the schematic check and firmware above.

---

## Week of Nov 9 to 15, 2026 (from memory)

Goal: help D'Angelo with programming and firmware testing.

- D'Angelo was programming and debugging with the ESP32 and testing firmware. I helped
  him with that.
- No files or logs of mine from this week. Typed up Dec 10 from memory.

---

## Week of Nov 16 to 22, 2026 (from memory)

Goal: help D'Angelo with GPS and the sensors on the PCB.

- D'Angelo was working on GNSS communication, live sensor measurements, and
  troubleshooting the BMI270. I helped him with that.
- No files or logs of mine from this week. Typed up Dec 10 from memory.

---

## Week of Nov 23 to 28, 2026 (from memory)

Goal: help D'Angelo with the detection firmware.

- D'Angelo was working on hazard detection, flash storage, proximity monitoring, BMI270
  integration and threshold calibration. I helped him with that.
- The BMI270 was still being troubleshot these weeks. See my Nov 29 entry about finding
  another one.
- No files or logs of mine from this week. Typed up Dec 10 from memory.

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

All 16 bench hits (peak of the gravity-removed signal):

| # | time | peak m/s² | g | |
|---|---|---|---|---|
| 1 | 18:35:43 | 7.93 | 0.81 | high |
| 2 | 18:40:37 | 4.51 | 0.46 | medium |
| 3 | 18:41:19 | 11.23 | 1.14 | high |
| 4 | 18:47:22 | 5.90 | 0.60 | medium |
| 5 | 18:47:30 | 6.57 | 0.67 | medium |
| 6 | 18:47:32 | 5.62 | 0.57 | medium |
| 7 | 18:47:35 | 7.42 | 0.76 | medium |
| 8 | 18:47:51 | 18.87 | 1.92 | high |
| 9 | 18:47:52 | 6.45 | 0.66 | medium |
| 10 | 18:49:11 | 12.96 | 1.32 | high |
| 11 | 18:49:12 | 7.35 | 0.75 | medium |
| 12 | 18:49:13 | 5.11 | 0.52 | medium |
| 13 | 18:49:14 | 13.60 | 1.39 | high |
| 14 | 18:49:18 | 7.31 | 0.75 | medium |
| 15 | 18:49:19 | 19.30 | 1.97 | high |
| 16 | 18:49:21 | 4.92 | 0.50 | medium |

PROBLEM: BMI270 not reporting. Its fields in the live stream were the "no reading"
value on almost every line:

| log | sample lines | BMI270 no reading |
|---|---|---|
| 18:34 | 1,370 | 1,370 |
| 18:35 | 34,576 | 34,082 |
| 18:41 | 1,354 | 862 |
| 18:47 | 30,245 | 30,245 |
| 19:24 | 8,109 | 8,109 |

Not completely dead: the 18:35 and 18:41 logs have about 490 lines each where it did
answer. So it comes and goes. LSM303DLHC was fine on every line, so detection today
was LSM303 only. Changed the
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

Numbers from the 173-event list (computed with (9), see Dec 9):
- severity: 11 high, 134 medium, 28 low
- impact: median 0.34 g, 90% are under 0.67 g
- by UTC date: 24 on Dec 1, 59 on Dec 2, 90 on Dec 3
- speed when hit: median 37.7 km/h, max 110.5 km/h. Campus events only: median 37.2,
  max 67.1 km/h.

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

Design choices I wrote up in 2.4, with the alternatives:

| choice | options | picked | why |
|---|---|---|---|
| getting data off the board | microSD card, wireless, USB | USB | USB is built into the STM32, no extra parts, no driver on the laptop. Card needs a socket and has to be pulled out. Wireless needs a radio and power we don't have. |
| laptop program | web page, desktop app | desktop app (Python, Qt, pyqtgraph) | a web page can't open a serial port without a helper service |
| number format on the link | decimals, integers in thousandths | integers | firmware never has to format a decimal number |

The program is three parts that don't know about each other: one turns a line of text
into a record, one owns the serial port on its own thread, one draws. That's why the
parser could be tested with no board, and why the dashboard was done before the PCB.

Screen redraws 25 times a second from a timer and samples are buffered in between, so a
slow redraw can't hold up reading the port. A line that doesn't parse gets counted and
dropped.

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
12. Y.-A. de Montjoye, C. A. Hidalgo, M. Verleysen, V. D. Blondel, "Unique in the crowd:
    The privacy bounds of human mobility," Scientific Reports, vol. 3, no. 1376, 2013.
    (ethics, Oct 2)
13. Sources for the road cost and safety numbers, as cited in our proposal: TRIP, AAA
    (2016), ASCE 2025 Report Card, NHTSA (2023), FHWA. (Sept 18)
