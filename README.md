# Hi, I'm TGV 👋

I tinker with cars, CAN buses and microcontrollers. Lately that means a **comma four** running
sunnypilot on my 2021 Hyundai Elantra (CN7, EU spec): reading what the car says on its buses,
decoding what nobody has decoded yet, and turning raw logs into something you can see.

## 🚗 comma / openpilot

| Project | What it is | Status |
|---|---|---|
| [**CN7 radar decode**](https://github.com/sunnypilot/opendbc/pull/541) | First decode of the Elantra CN7 front radar's object list (bus 1, 0x238–0x255): distance, lateral position, speed, class, object ID and heading. Checked against openpilot's vision lead and projected onto the camera video. | PR to sunnypilot/opendbc |
| [**Stop Assist**](https://github.com/TheGoldenV/sunnypilot-stop-assist) | A small hook in sunnypilot's longitudinal planner for red lights and stop signs: brakes earlier and steadier, never harder than −2.5 m/s². Safety rules are tested by replaying 117 real stops on every push. | Experimental · one car |
| [**CN7 Replay Tools**](https://github.com/TheGoldenV/cn7-replay-tools) | CN7 Overlay Studio (rlog → frame-aligned telemetry → dashcam overlay: who's driving, pedals, brake pressure, steering, g-forces) and CN7 Radar Replay (radar tracks drawn on the video, in the browser). | Working |

## 🚌 Bucharest public transport

| Project | What it is | Status |
|---|---|---|
| [**Bucharest. STB tracker**](https://github.com/TheGoldenV/Bucharest-STB-tracker) | Records every bus, tram and trolleybus from the public MO-BI feed: live map, journey planner and reports on bunching and long gaps against the timetable. Unofficial, not affiliated with STB. | Working |

## 🖼️ Wall

<table>
<tr>
<td width="50%"><img src="assets/radar-tracks.gif" alt="CN7 radar tracks drawn on dashcam video"></td>
<td width="50%"><img src="assets/overlay.gif" alt="Telemetry overlay on comma four footage"></td>
</tr>
<tr>
<td><sub><b>Radar Replay.</b> Each box is a track from the CN7's own front radar, decoded from bus 1, with ID, class and distance. Top-down view on the right.</sub></td>
<td><sub><b>Overlay Studio.</b> openpilot accelerating (green path, <code>OP-ACCEL</code>). Pedal and brake pressure come from raw CAN.</sub></td>
</tr>
<tr>
<td><img src="assets/radar-truck.jpg" alt="Radar classifies a truck at 12.7 m"></td>
<td><img src="assets/stop-assist-replay.png" alt="Stop Assist replay plot"></td>
</tr>
<tr>
<td><sub>The radar calls object #32 a <b>truck</b> at 12.7 m, and the camera agrees.</sub></td>
<td><sub><b>Stop Assist</b> replayed open loop on a recorded stop: it brakes earlier than stock and never past −2.5 m/s².</sub></td>
</tr>
<tr>
<td colspan="2"><a href="https://github.com/TheGoldenV/Bucharest-STB-tracker"><img src="assets/bucharest-bunching.png" alt="Tram line 41 in Bucharest: trams bunching up over three hours"></a></td>
</tr>
<tr>
<td colspan="2"><sub><b>Bucharest. STB tracker.</b> Tram 41 on an ordinary Thursday afternoon, each line one tram: red is where they caught each other up and ran in a bunch.</sub></td>
</tr>
</table>

## 🔧 Before the car

Arduino scooter controller, servo rigs, LD2450/LD2451 radar sensors on ESP32, and Processing visualisers.
