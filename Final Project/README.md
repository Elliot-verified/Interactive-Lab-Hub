# Surfcast: Kinetic Surf Report

Final project for [Interactive Device Design](https://github.com/FAR-Lab/Developing-and-Designing-Interactive-Devices/), Fall 2026.

1. [Project plan](#1-project-plan)
2. [Functioning project](#2-functioning-project)
3. [Documentation of design process](#3-documentation-of-design-process)
4. [Archive of code and design files](#4-archive-of-code-and-design-files)
5. [Video demonstrating testing](#5-video-demonstrating-testing)

## 1. Project plan

This is the plan as originally turned in, with a note under each part on what changed.

### Big idea

A sculpture of waves coming towards the viewer. Under the hood, multiple motors run a conveyor belt. Fixed to the belt is a series of long round rods that span the width of the device. Fixed to the rods are 3D-printed wave shapes that turn with the rods, driven by servos. Depending on how the rods are turned, the "water" can be flat or show waves. The Pi pulls data from the cloud and sets the speed of the belt and which rods to turn, based on the waves the sculpture is set to represent.

**What changed.** The conveyor belt was dropped, because it proved too unwieldy to work with. The waves now sit on rods that spin in place on a fixed stand. Each rod is turned by a stepper motor on an ESP32 instead of a servo, and the Pi sets the rod's speed from the wave period at the chosen surf spot. Several rods were run together in testing, and the demo-day version used one wave. A web page and a face-swap surf video were added near the end.

### Timeline

Work on Monday and Wednesday nights, and finish by December 4th.

### Parts needed

- A conveyor belt
- More servos to make the rods spin
- A decision on the structure and what material to build it from

Multiple motors were already in hand, courtesy of Professor Ju.

**What changed.** The final build uses no belt and no servos. The structure is 3D-printed in PLA. The parts actually used are listed under [Parts for one wave rod](#parts-for-one-wave-rod).

### Fall-back plan

A holographic projection of the waves, which would be much easier.

**What changed.** The fall-back I actually took was simpler still: a stationary version of the sculpture, without the conveyor belt.

## 2. Functioning project

The finished device is a kinetic wave sculpture paired with a display. The display is a web page, hosted on Vercel at <https://kinetic-surf-report.vercel.app/>.

To use it:

1. Type a surf spot, such as Malibu, into the page.
2. The page shows that spot's wave height, its wave period, and the speed in rotations per minute for the wave rod in the sculpture.
3. The wave rod starts to spin at that speed.

The same page shows the "Surf like a pro" video: stand in front of the webcam and your face is swapped onto the surfer.

<img src="docs/process/wave_on_stand.png" width="480" alt="Black 3D-printed wave on a steel rod between two blue printed stand ends, with a cardboard front and a white backdrop">

_The finished wave on its stand, with a cardboard front hiding the base and a white backdrop behind it._

<img src="docs/process/display.png" width="480" alt="Laptop with a webcam on top showing the Kinetic Surf Report page: Rincon, 5.0 ft wave height, 13 s period, wave rod at 5 rpm, and the face-swap surf video">

_The display: the live page on the laptop, with the Pi's webcam clipped on top. Asked about Santa Barbara, it reports Rincon at 5.0 ft with a 13 s period, so the wave rod turns at 5 rpm. On the right is the "Surf like a pro" video with a viewer's face swapped onto the surfer._

## 3. Documentation of design process

### Starting idea and sketches

The original idea was a wave sculpture made from 3D-printed parts that moves in step with the actual surf conditions at a surf spot the user chooses.

The first design put the waves on a conveyor belt. At least three waves would rotate towards the viewer to look like they were crashing, while the belt carried them forward. Out of sight, the belt would carry them back to the start.

The conveyor belt proved extremely unwieldy to work with. So I built a first prototype out of cardboard and planned a stationary version that I could build first if all else failed.

_To add: the initial hand sketches._

### Early prototypes

**Cardboard.** The first prototype was a cardboard box with notches cut in it to hold a rod. The rod turned in one direction, towards the viewer. I put a small cardboard cutout shaped like a fin on the rod. That cutout inspired the 3D-printed wave: I modelled it to look like a curling wave crashing to the right.

<img src="docs/process/cardboard_prototype.png" width="420" alt="Cardboard box with notches holding two brass rods; a cardboard fin taped to one rod is spinning">

_The cardboard prototype: a box with notches holding the rods, and a cardboard fin taped to one rod, mid-spin._

**First printed wave.** The hole in the first printed wave was too small for the 8 mm rod. I forced it on with a hammer, which dented the rod so badly that the bearing the rod spins in would no longer slide over it. Luckily I had spare rods, and I reprinted the wave with a larger hole (8.6 mm).

**Couplers.** The couplers that join each motor to its rod have to be screwed on, so they need holes for the screws. Getting those right took several reprints.

_To add: photos of the dented rod and the coupler versions._

### Iterations and what changed

The project went through many iterations, and it got a little simpler each time. I kept cutting the more ambitious parts to make room for something I could realistically finish.

- **Conveyor belt to fixed rods.** The belt was dropped in favour of rods that spin in place.
- **Several rods at once.** I did get multiple rods running together, which gives the effect of several waves crashing at once or in quick succession.
- **Power became the limit.** Each ESP32 needs its own USB-C cable and a reliable power source. I had also planned to solder a 5 V buck converter onto the 12 V supply I bought, but the final build did not need it.
- **One wave for demo day.** I wanted the demo to be extremely simple, the full set was too big, and I had to carry the project to and from work. So the demo used a single wave.
- **Novelty features.** A single wave answering a request for the surf report felt thin, so near the end I added some sillier features. A website tied to the Raspberry Pi plays a looping video of someone on a surfboard. When a person steps in front of the webcam (plugged into the Pi and clipped to the top of my laptop), their face is swapped onto the surfer. Some people found that fun.

### User testing

**Before demo day.** I tested the project with some friends. That is when I realised that the trouble with the conveyor belt and with chaining several ESP32s together had left the project feeling somewhat barren.

**Demo day.** Many classmates tried it. The face swap did not perform well, because the room did not match the conditions I had tested in. Without realising it, I had set up in a darker part of the classroom, and the face detection struggled with poorly lit faces.

_To add: how many people tested, what they were asked to do, and anything they said._

### What I changed after testing

- After the test with friends, I added the last-minute software features (the surfer video and the face swap) to make the project more fun.
- During demo day, I shone a flashlight on people or turned up the screen brightness so that their faces were lit well enough for the model to find them.

### Reflection

**With another two weeks,** I would lean into physical parts that are easier to work with and still make for an interesting and useful experience. Specifically, I would use servos to point at cutouts showing set surf conditions: high or low tide, surf height, period, and a rating for how clean the waves are. I would also put more into presentation. The project looked poor because I spent too much effort on technical problems that I never fully solved.

**Starting over,** I would test the interaction with users along the way. After each new feature I would check whether it sparked new ideas or showed up a behaviour I did not expect while building.

## 4. Archive of code and design files

This section covers everything physical: the printed parts and their print files, the parts to buy, and the wiring. The software documentation follows it.

### What is in this folder

| Path | What it is |
| --- | --- |
| `wave_S_8.6mm.gcode.3mf`, `wave_M_8.6mm.gcode.3mf`, `wave_S_and_M_8.6mm.gcode.3mf` | Ready-to-print files for the wave pieces |
| `stand_set.gcode.3mf` | Ready-to-print file for one bench stand (motor end and far end) |
| `stand.py` | Script that generates the stand's two 3D models |
| `hardware/wave_motor_wifi/wave_motor_wifi.ino` | ESP32 sketch that drives one wave rod over Wi-Fi |
| `hardware/check_rods.py` | Checks from the laptop that every ESP32 is on the network and reaching the Pi |
| `hardware/surfcast-remote.service` | systemd unit that restarts the demo after a Pi reboot |
| `hardware/faceswap/` | Surf clip and face track for the face-swap stream, with its source and licence in `SOURCE.md` |
| `src/surfcast/`, `tests/`, `pyproject.toml` | The Python package that runs on the Pi, and its tests |
| `site/` | The live web page |
| `docs/prints/` | Preview images of the print files, used below |

### 3D-printed parts

All four print files were sliced in Bambu Studio 2.09 for a **Bambu Lab X1 Carbon with a 0.4 mm nozzle**, which is the printer at the makerspace. The makerspace asks for files in `.gcode.3mf` format, so that is what is archived here.

| File | Preview | What it prints | Size of each piece (mm) | Print time | Filament |
| --- | --- | --- | --- | --- | --- |
| `wave_S_8.6mm.gcode.3mf` | <img src="docs/prints/wave_S_8.6mm.png" width="120"> | One small wave | 56 x 63 footprint, 180 tall | 1 h 31 min | 44.6 g (14.7 m) |
| `wave_M_8.6mm.gcode.3mf` | <img src="docs/prints/wave_M_8.6mm.png" width="120"> | One medium wave | 62 x 71 footprint, 180 tall | 1 h 29 min | 47.6 g (15.7 m) |
| `wave_S_and_M_8.6mm.gcode.3mf` | <img src="docs/prints/wave_S_and_M_8.6mm.png" width="120"> | One small and one medium wave on the same plate | as above | 2 h 32 min | 91.8 g (30.3 m) |
| `stand_set.gcode.3mf` | <img src="docs/prints/stand_set.png" width="120"> | One stand: motor end and far end | motor end 81 x 70 x 89, far end 63 x 70 x 89 | 2 h 23 min | 95.7 g (31.6 m) |

Print times and filament use are the slicer's estimates stored in each file.

**The wave pieces.** Each wave is a 180 mm long curling-wave profile with a tube along one edge. The tube slides over an 8 mm steel rod, and the rod's rotation is what makes the wave roll. They print standing on end, with no supports. The `8.6mm` in the file names is the bore of that tube: the first print had a bore that did not fit the 8 mm rod, so the bore was opened up to 8.6 mm. The small and medium waves have the same shape and differ in how far the crest reaches from the rod.

**The stand.** One stand holds one rod. The motor end is a box with a plate for a 28BYJ-48 stepper motor (M3 screw holes 35 mm apart) and a cradle for a 608 bearing. The far end is a second bearing cradle with a buttress on each side. Both have 4.5 mm holes in the base for screwing down. The rod centre sits 75 mm above the table. Print one `stand_set` per rod.

**Settings used for every file**

| Setting | Value |
| --- | --- |
| Process preset | 0.20mm Standard @BBL X1C |
| Filament preset | Bambu PLA Basic @BBL X1C |
| Layer height | 0.2 mm |
| Walls | 2 |
| Top / bottom layers | 5 / 3 |
| Infill | 15 %, grid |
| Supports | Off |
| Build plate | Textured PEI |
| Nozzle / bed temperature | 220 °C / 55 °C |

**To print one.** Open the `.gcode.3mf` in Bambu Studio (or hand it to the makerspace), check that the printer is an X1 Carbon with a 0.4 mm nozzle, a textured PEI plate and PLA loaded, and send it. The file already holds the finished G-code, so nothing needs slicing. To read the raw G-code, rename the file to `.zip`, unzip it, and open `Metadata/plate_1.gcode`.

**To change the stand.** `stand.py` rebuilds the two stand models from the dimensions at the top of the file (rod height, bearing slot, motor hole spacing and so on):

```bash
pip install numpy trimesh manifold3d
python3 stand.py        # writes stand_motor_end.3mf and stand_far_end.3mf
```

Open both in Bambu Studio, slice with the settings above, and export as `.gcode.3mf`.

**Not in this folder yet**

- _The 3D model source for the waves. The print files hold G-code only, so they can be reprinted on an X1 Carbon but not edited or re-sliced for another printer._
- _A print file for the large (L) wave._
- _The coupler that joins the motor shaft to the 8 mm rod._

### Parts for one wave rod

These are the parts that the stand design and the motor sketch are built around.

| Part | Quantity | Notes |
| --- | --- | --- |
| Printed wave | 1 | From the print files above |
| Printed stand set | 1 | Motor end and far end |
| 8 mm x 300 mm steel shaft | 1 | The rod the wave slides onto |
| 608 bearing (8 mm bore, 22 mm outside, 7 mm wide) | 2 | One drops into each end of the stand |
| 28BYJ-48 stepper motor, 12 V | 1 | Screws to the motor plate |
| ULN2003 driver board | 1 | Comes with the motor |
| ESP32 dev board | 1 | Runs `wave_motor_wifi.ino` |
| 12 V supply with an inline fuse | 1 | Powers the motor through the driver board |
| USB-C power for the ESP32 | 1 | Phone charger or laptop |
| M3 screws and nuts | 2 | Hold the motor to the plate |
| Shaft coupler, motor shaft to 8 mm rod | 1 | _To fill in: which coupler was used_ |

The whole system also needs a Raspberry Pi, which runs surfcast and sends commands to every ESP32. _To fill in: microphone, speaker, push button, screen and any other parts on the Pi side._

### Wiring for one wave rod

| From | To |
| --- | --- |
| ULN2003 IN1 | ESP32 GPIO 16 |
| ULN2003 IN2 | ESP32 GPIO 17 |
| ULN2003 IN3 | ESP32 GPIO 18 |
| ULN2003 IN4 | ESP32 GPIO 19 |
| ULN2003 `+` | Fused 12 V |
| ULN2003 `-` | 12 V ground **and** an ESP32 GND pin |
| ESP32 USB-C socket | 5 V from a charger or laptop |

Never connect 12 V to any ESP32 pin. The motor plugs into the white socket on the ULN2003 board.

To set up a board, fill in the Wi-Fi name and password at the top of `hardware/wave_motor_wifi/wave_motor_wifi.ino`, upload it once over USB, then start surfcast on the Pi with `--motor tcp:5555`. See "Kinetic wave rod" below for the commands, and run `python3 hardware/check_rods.py` on the laptop to confirm each board is connected.

### Network

Everything talks over a phone hotspot. The Raspberry Pi, the ESP32 on each wave rod, and the laptop that shows the page all join the same hotspot, so the project needs no other Wi-Fi and no cable between the Pi and the rods.

- Put the hotspot's name and password at the top of `wave_motor_wifi.ino` before uploading it.
- Each ESP32 finds the Pi by name (`raspberrypi.local`). If that lookup fails it falls back to the address in `PI_IP` in the sketch, so update that line if the hotspot gives the Pi a different address.
- `hardware/check_rods.py` expects an iPhone hotspot (addresses starting `172.20.10.`).

The build supports several rods at once, and that was tested. The demo-day version ran a single wave rod.

<img src="docs/process/bench_build.png" width="480" alt="Black wave on a rod between two blue printed stand ends on a workbench, wired to ULN2003 driver boards and ESP32 boards">

_The build on the bench: the wave on its rod between the two stand ends, with the motor and coupler in the motor end (right), the ULN2003 driver boards and the ESP32s behind. A spare motor with its coupler sits in front._

### Assembling one wave rod

1. Push the coupler firmly onto one end of the rod.
2. Slide the first bearing onto the rod, up towards the coupler.
3. Tighten an M3 screw into the coupler to lock it to the rod.
4. Slide the printed wave onto the rod.
5. Slide the second bearing onto the rod, after the wave.
6. Lower the rod into the stand so that each bearing drops into its cradle, with the coupler at the motor end. The bearings slide in easily and let the rod spin freely.
7. Screw the stepper motor to the motor end of the stand, with its shaft pushed into the coupler.

### How the software works

```mermaid
flowchart TD
    mic["Microphone and push button"]
    typed["Spot typed on the web page"]
    cam["USB webcam<br/>plugged into the Pi"]

    subgraph PI["Raspberry Pi"]
        remote["surfcast remote, port 8080<br/>starts and stops the demo,<br/>takes typed spots, serves status and video"]
        listen["surfcast listen<br/>the demo loop"]
        voice["voice.py<br/>Vosk speech recognition,<br/>Piper spoken answer"]
        client["client.py<br/>fetches the forecast"]
        motor["motor.py<br/>wave period to rod speed,<br/>rpm = 60 / period, kept between 1 and 15"]
        web["web.py, port 8000<br/>live page and status.json"]
        screen["screen.py<br/>Mini PiTFT screen"]
        face["faceswap.py<br/>puts the viewer's face on the surfer"]
    end

    api[("Open-Meteo<br/>marine and weather APIs")]
    speaker["Speaker"]
    site["Public page<br/>site/ on Vercel"]

    subgraph ROD["Wave rod, one or more"]
        esp["ESP32<br/>wave_motor_wifi.ino"]
        drv["ULN2003 driver"]
        stepper["28BYJ-48 stepper"]
        wave["Printed wave on the rod"]
    end

    mic --> voice
    voice -->|spot name| listen
    typed --> site
    site -->|HTTPS through Tailscale Funnel| remote
    remote -->|status and video| site
    remote -->|launches, passes typed spots| listen
    listen --> client
    client --> api
    api -->|wave height, period, wind| client
    listen -->|report text| voice
    voice --> speaker
    listen --> motor
    motor -->|rpm commands, TCP 5555 over the hotspot| esp
    esp --> drv
    drv --> stepper
    stepper --> wave
    listen --> web
    listen --> screen
    web -->|status| remote
    cam --> face
    face -->|video stream| remote
```

What happens when someone asks for a surf report:

1. **Ask.** Press the button and say a spot into the microphone, or type a spot on the web page. Speech is recognised on the Pi by Vosk. A typed spot goes from the page to `surfcast remote` on the Pi, which hands it to the running demo.
2. **Fetch.** `client.py` asks the Open-Meteo marine and weather APIs for that spot's wave height, swell period and wind. No API key is needed.
3. **Answer.** The Pi speaks a short report through the speaker (Piper), shows the spot, height and period on its small screen, and updates the live page.
4. **Move.** `motor.py` turns the wave period into a rod speed, one turn per wave: a 10 s swell is 6 rpm and a 5 s chop is 12 rpm. It sends that speed over the hotspot to every ESP32 that has connected on port 5555, and each ESP32 steps its motor through the ULN2003 driver.
5. **Face swap.** Separately, `faceswap.py` loops the surfer clip, watches the webcam, and swaps in the face of whoever is standing in front of it. `surfcast remote` serves that video to the page.

`surfcast remote` runs as a systemd service, so the demo comes back by itself after the Pi restarts. The public page reaches it through Tailscale Funnel, which gives the Pi a public HTTPS address from whatever network it is on.

### Software: surfcast

A small command-line tool that pulls surf forecast data for any surf spot:
wave height, swell height/period/direction, and wind.

Data comes from the free [Open-Meteo](https://open-meteo.com/) marine and
weather APIs. No API key required. Zero runtime dependencies (voice mode
optionally adds [Vosk](https://alphacephei.com/vosk/) for offline speech recognition,
and the face-swap stream adds OpenCV).

#### Install

```bash
pip install git+https://github.com/Elliot-verified/surfcast.git
```

Or for development:

```bash
git clone https://github.com/Elliot-verified/surfcast.git
cd surfcast
pip install -e ".[dev]"
```

#### Usage

Just run `surfcast` and it will ask you where:

```
$ surfcast
Where do you want to know the surf forecast? rockaway beach nyc

Here is the surf forecast for Rockaway Beach:

Rockaway Beach  (40.5790, -73.8360)  tz=America/New_York  source=open-meteo
Time       Waves  Swell  Period  Swell dir  Wind    Wind dir
---------  -----  -----  ------  ---------  ------  --------
Wed 06:00  2.6ft  2.3ft  9s      ESE        6.2kt   N
...

Where do you want to know the surf forecast?
```

Spot names are matched loosely: slugs, full names, nearby cities and nicknames
all work ("rockaway beach nyc", "pipe", "sf", "nazare"). Press Enter on an
empty line or type `quit` to finish.

Or skip the question and pass the place directly:

```bash
surfcast ask rockaway beach nyc
surfcast ask "north shore oahu" --days 5
```

#### Voice mode

On a Raspberry Pi (or any Linux box) with a microphone and speaker, surfcast
can answer spoken questions with a short surf report:

```bash
pip install "surfcast[voice]"      # adds vosk (offline speech recognition) and piper-tts (natural voice)
sudo apt install alsa-utils ffmpeg # mic capture and playback, audio file decoding

surfcast listen
# Listening. Ask "what are the waves in rockaway?" or say "hey surf" and a spot name.
# Heard: what are the waves in rockaway new york
# Here is the surf forecast for Rockaway Beach: ...
# Here's Rockaway Beach today. It's looking fun sized, 3 to 4 feet and holding steady,
# from a 3 foot east swell at 9 seconds. Wind is light, around 5 knots out of the west.
# Should be a fun one.
```

Any question that mentions waves, surf, swell or a forecast is answered
straight away; anything else needs the wake phrase first. Add "tomorrow" to
hear the next day. The first run downloads a ~40 MB English speech model and a
~60 MB voice to `~/.cache/surfcast`. Everything runs offline except the
forecast request itself. Recognition is constrained to the spot catalogue and
a few question words, so even a small model gets names like "Teahupo'o" right.
Useful flags:

```bash
surfcast listen --mic plughw:2,0 --speaker plughw:3,0   # pick ALSA devices (see arecord -l / aplay -l)
surfcast listen --voice en_US-amy-medium                 # another Piper voice (or a path to a .onnx file)
surfcast listen --no-wake                                # answer any speech, no "hey surf" needed
surfcast listen --wake "ok waves"                        # custom wake phrase
surfcast listen --no-speak --once                        # print only, exit after one forecast
surfcast listen --audio clip.wav                         # transcribe a recording instead of the mic
```

Without `piper-tts` installed, surfcast falls back to `espeak-ng` if present.
Say "quit" to stop.

##### Push button

For a display, wire a push button between a GPIO pin and GND on the Pi and
surfcast waits for a press instead of a wake phrase. The press asks "Which
spot?" and the next thing said is the question.

```bash
pip install "surfcast[button]"                  # gpiozero + lgpio (Raspberry Pi only)
surfcast listen --button 17 --motor /dev/ttyUSB0 # BCM pin 17 (header pin 11) to GND
```

Add `--default-spot rockaway` and a name it doesn't know, or eight seconds
of silence after the press, gets Rockaway's report instead of an apology
(`--answer-after` changes the wait). `--screen` puts the spot, wave height
and period on an Adafruit Mini PiTFT after each answer (`pip install
"surfcast[screen]"`). Both also work in text mode: `surfcast --screen
--default-spot rockaway` answers for Rockaway when you just press Enter.

##### Live page

`--web 8000` serves one page from whatever machine runs surfcast. Open
`http://<that machine>:8000/` on anything sharing its network (a phone on
the same hotspot, a laptop, a TV browser) and it shows the spot the demo
last answered, the day's wave height and period, and the speed the wave
rods are turning at, refreshed within two seconds of each answer. Before
the first answer it shows what the demo is waiting for. The same data is
at `/status.json` if you want to build something else on it.

```bash
surfcast listen --button 23 --motor tcp:5555 --screen --web 8000   # Pi screen and web page together
surfcast ask --web 8000                                            # ask mode, page only
```

The same page also lives on the public internet at
<https://kinetic-surf-report.vercel.app/>, with Start and Stop buttons, for
people who are not on the Pi's network. It is a static page (the `site/`
folder, deployed with `vercel deploy --prod` from there) that talks straight
to the Pi: `surfcast remote` on the Pi serves a small API on port 8080, and
[Tailscale Funnel](https://tailscale.com/kb/1223/funnel) gives that port a
stable public HTTPS address from whatever network the Pi is on. Nothing is
stored on the site and nothing polls a server, so there are no usage limits
to run into. The page shows "Pi: offline" whenever the Pi is unreachable.

##### Starting and stopping from the site

The page's Start and Stop buttons ask for the demo secret once (remembered
in the browser) and send it to the Pi's API. The spot box needs no secret:
anyone on the page can type a spot (the box suggests the ones the demo knows
and keeps the last few as one-tap buttons), and only known spots are
accepted. A spot typed while another is being answered waits its turn; only
the newest one waits, so a burst of typing does not queue up. `surfcast remote` launches
`surfcast listen` with the arguments given after `--`, interrupts it on
Stop (so the rods stop), runs the optional `--before` / `--after` commands
around it, and relaunches it if it dies while wanted. It writes the last
wish ("running" or "stopped") to `~/.config/surfcast/remote.want`, so after
a reboot or a service restart a demo that was running comes straight back
without anyone pressing Start (`--state ""` turns that off). Its
`/status.json` proxies the running demo's own page, so the public page
shows the same spot, height, period and rod speed.

```bash
SURFCAST_PUBLISH_SECRET=... surfcast remote --port 8080 \
  --before "sudo -n systemctl stop piscreen" --after "sudo -n systemctl start piscreen" \
  -- --button 23 --motor tcp:5555 --default-spot rockaway --screen --web 8000 \
     --mic plughw:2,0 --speaker plughw:3,0
```

On the Pi this runs as the `surfcast-remote` systemd service (unit in
`hardware/surfcast-remote.service`, secret in
`~/.config/surfcast/remote.env`), and `tailscale funnel --bg 8080` exposes
it once and survives reboots. While the service runs, start the demo from
the page rather than by hand, or the two will fight over the button pins
and the rod port.

##### Surf like a pro (face swap)

Plug a USB webcam into the Pi and the demo can put the face of whoever is
standing in front of it onto a surfer riding a wave. The clip loops; while
nobody is in front of the camera it plays untouched, and as soon as a face
shows up it gets the ride. The result is a video stream the public page
shows next to the report. Nothing is recorded or stored anywhere: a webcam
frame lives in memory only for the one output frame it goes into, and the
camera is not even read while nobody is watching the stream. Only use it
with people who are actually standing in front of the demo's webcam.

The surfer clip lives in `hardware/faceswap/` with its source and licence
in `hardware/faceswap/SOURCE.md`. It needs OpenCV and numpy, which are the
only non-standard-library packages in the project:

```bash
pip install "surfcast[faceswap]"     # opencv-python-headless and numpy (on the Pi: into .venv)
```

(`sudo apt install python3-opencv` works too, but only for a venv created
with `--system-site-packages`; the Pi's `.venv` is not, so use pip there.)

The surfer's face is found once, offline, and saved next to the clip, so the
Pi only has to find the one live face. The saved track for the bundled clip
is in the repo; redo it only if you swap the clip. Do it on a laptop with
MediaPipe installed (`pip install "surfcast[prepare]"`): surf footage is
tilted, wide-angle and covered in spray, and OpenCV's own face detector,
which is used when MediaPipe is missing, finds the surfer in a fifth of the
frames where MediaPipe finds him in nearly all of them.

```bash
surfcast faceswap --prepare hardware/faceswap/surfer.mp4   # writes hardware/faceswap/surfer.json
```

To try it on its own, plug the webcam in, find it, and start the stream:

```bash
ls /dev/video*                     # the webcam is usually /dev/video0 (the Pi's own
                                   # video19 and up are not cameras); v4l2-ctl --list-devices names them
surfcast faceswap hardware/faceswap/surfer.mp4 --camera /dev/video0 --port 8090
```

Then open `http://<the Pi>:8090/` on anything on the same network and stand
in front of the camera. The stream itself is `/faceswap.mjpg` (an MJPEG
stream any `<img>` tag can show) and one frame of it is `/faceswap.jpg`.
`--fps 12` and `--width 640` are the defaults and keep a Pi 5 comfortable
alongside the voice demo; the clip is found with OpenCV's bundled face and
eye detectors, the webcam face is turned and scaled so its eyes land on the
surfer's, and it is blended in with a feathered edge and the clip's colours.

For the public page, give `surfcast remote` the clip and it serves the same
stream from its own port, so Tailscale Funnel already publishes it:

```bash
surfcast remote --port 8080 --faceswap hardware/faceswap/surfer.mp4 --faceswap-camera /dev/video0 -- ...
```

`/status.json` then carries a `faceswap` entry (`available`, `face`, `fps`,
`watchers`) and the page shows the stream next to the report, or a note
while it connects, and hides it when the Pi or the stream is off. The
systemd unit in `hardware/surfcast-remote.service` has the flags in place.

##### Kinetic wave rod

Plug an ESP32 running the wave-motor sketch into USB and surfcast turns the
rod once per wave after each answer: a 10 s swell is 6 rpm, a 5 s chop is
12 rpm, within the sketch's 1 to 15 rpm. No extra packages are needed.

```bash
surfcast --motor /dev/ttyUSB0                   # ask for a beach, show the forecast, spin the rod
surfcast listen --motor /dev/ttyUSB0            # the same by voice
surfcast motor /dev/ttyUSB0 --period 8          # bench test: spin as if the wave period were 8 s
surfcast motor /dev/ttyUSB0 10 f r s            # raw sketch commands: 10 rpm, forward, reverse, stop
```

With `--motor tcp:5555` surfcast waits for the rod to connect over the
network instead of opening a serial port. The first command gives a rod up
to eight seconds to show up (a Wi-Fi board retries every three), so a
forecast asked for right after start-up still reaches it. Two things can
connect:

- `surfcast bridge` on whatever machine the ESP32 is plugged into (say, a
  laptop with the only cable that fits):

  ```bash
  surfcast listen --button 23 --motor tcp:5555                  # on the Pi
  surfcast bridge /dev/cu.usbserial-0001 10.56.130.14:5555      # on the laptop with the ESP32
  ```

- the ESP32 itself over Wi-Fi (as many boards as you like: every one that
  connects gets the same commands, so several rods move together), running
  [`hardware/wave_motor_wifi/wave_motor_wifi.ino`](hardware/wave_motor_wifi/wave_motor_wifi.ino).
  Fill in the Wi-Fi name and password at the top, upload once over USB, and
  from then on the board only needs power: it finds the Pi by name
  (`raspberrypi.local`), connects to port 5555, reconnects by itself, and stops
  the rod if the Pi goes away. To check which boards are on the network and
  reaching the Pi, run `python3 hardware/check_rods.py` on the laptop (it pings
  the hotspot, then listens on the Pi for 15 s and reports every board that
  connects).

Both sketches take the same one-line commands, so surfcast does not care
which one is on the board.

The scripted commands below are still there for exact control and
machine-readable output:

```bash
# 3-day forecast for a built-in spot (daylight hours only)
surfcast forecast --spot malibu

# any coordinates, 5 days, every hour
surfcast forecast --lat 33.38 --lon -117.59 --name "Lowers" --days 5 --all-hours

# machine-readable output
surfcast forecast --spot pipeline --format json
surfcast forecast --spot pipeline --format csv > pipeline.csv

# list built-in spots
surfcast spots
```

Example table output:

```
Malibu (Surfrider)  (34.0356, -118.6775)  tz=America/Los_Angeles  source=open-meteo
Time       Waves  Swell  Period  Swell dir  Wind    Wind dir
---------  -----  -----  ------  ---------  ------  --------
Tue 06:00  3.9ft  3.3ft  13s     W          3.5kt   SSW
Tue 07:00  4.1ft  3.4ft  13.5s   W          4.3kt   SSW
...
```

Heights are shown in feet and wind in knots in the table; JSON and CSV output
include both metric source values and converted fields.

#### Use as a library

```python
from surfcast import fetch_forecast, Spot

spot = Spot("Trestles", 33.3828, -117.5886)
forecast = fetch_forecast(spot, days=2)
for hour in forecast.daylight():
    print(hour.time, hour.swell_height_ft, hour.swell_period_s, hour.swell_compass)
```

`SurfForecastClient` accepts a custom `fetcher` callable, so you can plug in
caching or a different HTTP library without touching the parsing code.

#### Development

```bash
pip install -e ".[dev]"
pytest
ruff check . && ruff format --check .
```

Tests run entirely offline against recorded fixtures in `tests/fixtures/`.

#### Notes

- Open-Meteo marine data is model output (not buoy observations) and is free for
  non-commercial use. See their [terms](https://open-meteo.com/en/terms).
- Forecasts cover 1 to 16 days.
- The wind forecast comes from a separate endpoint and is aligned to the marine
  series by timestamp. Hours without wind data show `-`.

#### License

MIT

## 5. Video demonstrating testing

Video of the project being tested: <https://youtube.com/shorts/BuNzxMQGDfI>
