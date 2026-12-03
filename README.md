# Build Rush – IoT Project

Build Rush is a construction-themed carnival game where players use a phone to drive a miniature truck through a maze and push Sand, Rock, and Brick blocks into a marked finish zone. The ESP32 on the truck creates its own Wi-Fi network and serves the player controls and booth admin dashboard.

After a scored round, the player submits a finish-zone photo. A Python worker on the booth laptop counts the blocks, and the ESP32 applies the game rules, shows the result, and saves it for the booth operator. This repository includes the truck firmware, browser interfaces, scoring models, and a desktop simulator.

## Contents

- [System overview](#system-overview)
- [How to play](#how-to-play)
- [Game modes and scoring](#game-modes-and-scoring)
- [Repository layout](#repository-layout)
- [Hardware and active pin map](#hardware-and-active-pin-map)
- [Run the simulator locally](#run-the-simulator-locally)
- [Connect and program the ESP32](#connect-and-program-the-esp32)
- [Set up the booth admin dashboard](#set-up-the-booth-admin-dashboard)
- [Start photo scoring](#start-photo-scoring)
- [Export and import round records](#export-and-import-round-records)
- [Checks and useful commands](#checks-and-useful-commands)
- [Troubleshooting](#troubleshooting)
- [Privacy and deployment notes](#privacy-and-deployment-notes)

## System overview

```text
Player phone   <--> controls, photos, results --+
Admin browser  <--> queue, status, exports -----+-- ESP32
Scoring laptop <--> photos, counts, retakes ----+     |
                                                      +--> TB6612 --> DC motors
                                                      +--> LittleFS records
```

The phone, admin device, and scoring laptop use the ESP32's `BuildRush-Car` network. All gameplay traffic stays on the local network. The booth shares one truck, so only one approved player can have an active turn.

## How to play

1. Join **BuildRush-Car** and open <http://192.168.4.1/> in your regular browser. You can also scan the [player QR card](BuildRush-Play-QR.png) after joining.
2. Read the **Data Privacy Notice**, enter your full name and Student Number, and keep the page open while the operator approves your turn. Enter digits only for the Student Number, including any leading zeros.
3. Choose **Practice**, **Classic**, or **Challenge**, then press **Start**. Check the assigned block counts before starting Challenge. Both scored modes start with a **3, 2, 1, GO** countdown.
4. Hold the on-screen direction buttons to drive and release them to stop. Push blocks into the marked finish zone before time runs out. In Classic or Challenge, you can finish early.
5. After Practice, tap **Done** to return to mode selection under the same approval. After Classic or Challenge, tap **Evaluate**, use the camera or **Gallery**, review the image, then tap **Submit for scoring**.
6. Review the result on the player page. If a retake is requested, take a clear overhead photo with the entire finish zone and all delivered blocks visible.

## Game modes and scoring

| Mode | Default time | Goal |
| --- | --- | --- |
| Practice | 20 seconds | Learn the controls. Available once per registration and unscored. |
| Classic | 60 seconds | Deliver blocks to earn points toward a prize class. |
| Challenge | 60 seconds | Match all three counts in the assigned target to win the Challenge prize. |

| Material | Points per block in Classic | Configured stock |
| --- | ---: | ---: |
| Sand | 20 | 30 |
| Rock | 50 | 15 |
| Brick | 70 | 10 |

Classic adds the points from the detected blocks and caps the result at **1,600 points**. The highest qualifying prize class applies.

| Classic score | Result |
| --- | --- |
| 300–1,600 | Class A |
| 200–299 | Class B |
| 100–199 | Class C |
| 0–99 | No prize |

The Challenge combinations are `(2, 1, 1)`, `(1, 2, 1)`, and `(2, 0, 2)` in **Sand, Rock, Brick** order. The result is an exact match only when every count matches the assigned target, including any zero.

## Repository layout

| Path | Role |
| --- | --- |
| [`firmware/BuildRush/`](firmware/BuildRush/) | ESP32 sketch, admin authentication, LittleFS records, and generated `WebAssets.h`. |
| [`web/`](web/) | Player and admin pages, JavaScript, shared styles, and the truck photo. |
| [`buildrush.py`](buildrush.py) | Desktop simulator, firmware bundling, and record import and export commands. |
| [`records.py`](records.py) | SQLite storage and rule evaluation for the simulator and desktop tools. |
| [`game_rules.json`](game_rules.json) | Block values, stock limits, score cap, prize thresholds, and Challenge targets. |
| [`vision_worker.py`](vision_worker.py) | Retrieves finish-zone photos, counts blocks, and returns counts or a retake request. |
| [`models/`](models/) | Trained detectors and model evaluation notes. |

## Hardware and active pin map

The booth uses an ESP32 development board, a TB6612FNG motor driver, a miniature truck with DC drive motors, and a marked course with labeled blocks. Players use a camera-equipped phone. The scoring worker runs on a booth laptop.

| Signal | ESP32 GPIO | Role |
| --- | ---: | --- |
| TB6612 PWMA | 25 | Left motor PWM |
| TB6612 AIN1 | 26 | Left motor direction |
| TB6612 AIN2 | 27 | Left motor direction |
| TB6612 PWMB | 14 | Right motor PWM |
| TB6612 BIN1 | 12 | Right motor direction |
| TB6612 BIN2 | 13 | Right motor direction |
| TB6612 STBY | 33 | Motor driver standby |
| ESP32 BOOT | 0 | First-time admin account setup |

Connect the left motor to `AO1` and `AO2` and the right motor to `BO1` and `BO2`. Use `VCC` for the logic supply and `VM` for the motor supply. Use suitable supply voltages for the hardware and connect the ESP32, driver, and supply grounds together.

## Run the simulator locally

From the project folder, run the following with Python 3.

```powershell
python buildrush.py
```

Open the player page at <http://127.0.0.1:8000/> and the admin dashboard at <http://127.0.0.1:8000/admin>. Create an admin account on the first visit to approve a test registration. The simulator uses the source files in `web/` and lets you try the booth flow without a physical truck.

For an end-to-end photo scoring test, run the scoring worker in a second terminal with `--url http://127.0.0.1:8000` and use the simulator admin credentials.

## Connect and program the ESP32

1. Open [`BuildRush.ino`](firmware/BuildRush/BuildRush.ino) in Arduino IDE. The firmware was built for **ESP32 Dev Module** with Arduino-ESP32 core **3.3.12** and uses the core 3.x `ledcAttach` and `ledcWrite` APIs.
2. If you changed the web assets or game rules, run `python buildrush.py --bundle` to regenerate `WebAssets.h` before uploading.
3. Connect the board by USB, select the board and serial port, and upload the sketch. Raise the drive wheels before the first powered test.
4. Join the open **BuildRush-Car** Wi-Fi. If your phone says the network has no internet, choose to stay connected. Open <http://192.168.4.1/> and check for **Truck connected**.
5. Set up the admin account and approve a Practice turn. With the wheels still raised, test each direction, release, and **Stop**. Interrupt Wi-Fi while holding a direction to check the connection-loss stop. The firmware stops the motors and ends a moving round after about 350 ms without a fresh motion command.

## Set up the booth admin dashboard

1. On a device connected to **BuildRush-Car**, open <http://192.168.4.1/admin>.
2. On the first visit, choose a username and a dedicated booth password of at least 12 characters. With the ESP32 already powered on, hold **BOOT** while clicking **Create account**, then release it. Use the saved account to sign in on later visits.
3. Select a waiting registration and click **Call next player**. The waiting list follows registration order. Use **Return to queue** to release a turn without scoring it.
4. Open **Round timers** to adjust future rounds. The truck restores the default durations on restart. Use the dashboard to monitor the current turn, scoring status, and results.

Restarting the truck ends admin sessions and preserves the saved account, registrations, and completed results. Unfinished turns need approval again.

## Start photo scoring

Install the scoring dependencies on the booth laptop before going offline.

```powershell
python -m pip install ultralytics onnxruntime Pillow
```

Connect the laptop to **BuildRush-Car**. In the same Python environment, start the worker from the project folder.

```powershell
python vision_worker.py --username YOUR_ADMIN_USERNAME
```

Enter the booth admin password when prompted and leave the worker running while players submit photos. Check the scorer status on the dashboard before starting scored rounds.

If the Windows booth laptop already has its dedicated scoring environment, use its Python interpreter.

```powershell
& "$env:LOCALAPPDATA\BuildRushVision\venv\Scripts\python.exe" .\vision_worker.py --username YOUR_ADMIN_USERNAME
```

The worker uses `buildrush-blocks-booth.onnx` for standard photos and can use `buildrush-blocks-finish-zone.onnx` when it detects long green tape edges. It requests a retake by default when no blocks qualify or a count exceeds the configured stock. Use `--model` for a custom ONNX detector with the labels `sand`, `rock`, and `brick`. Use `--roi LEFT TOP RIGHT BOTTOM` to configure a normalized counting rectangle for consistently framed photos.

## Export and import round records

Between rounds, choose **Download scores** in the signed-in admin dashboard to save `buildrush-records.jsonl`. The file contains completed round results keyed by Student Number. The dashboard also shows registrations without a completed round.

```powershell
python buildrush.py --import-records "$env:USERPROFILE/Downloads/buildrush-records.jsonl"
python buildrush.py --export-records student-rounds.jsonl --student-number 202400123
```

Importing the same file again skips records already in the database. On Windows, the import and export tools use `%LOCALAPPDATA%\BuildRush\records.sqlite3` by default. The simulator uses `simulation.sqlite3` in the same directory. Use `--db` to pick another database.

## Checks and useful commands

| Command | Purpose |
| --- | --- |
| `python buildrush.py --bundle` | Regenerate the firmware bundle after editing `web/` or `game_rules.json`. Upload the sketch to apply the changes to the truck. |
| `python buildrush.py --check-bundle` | Verify that the firmware bundle matches the web assets and game rules. |
| `python buildrush.py --help` | List simulator, bundle, and record options. |
| `python vision_worker.py --help` | List model, local URL, and counting options. |

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Player or admin page fails to load | Rejoin **BuildRush-Car**, choose to stay connected, and reload the page. If your phone prompts for an old password, forget the saved network and rejoin. |
| A registered player cannot start | Confirm that the operator clicked **Call next player** for that registration and released any previous turn. After a truck restart, sign in and approve the turn again. |
| The truck moves in the wrong direction | Raise the wheels, check the motor driver wiring, and verify `INVERT_LEFT` and `INVERT_RIGHT` in the sketch. |
| First-time admin setup fails | Confirm that the truck is already powered on, hold **BOOT** while clicking **Create account**, and use a password of at least 12 characters. |
| The phone camera does not open | Use **Continue in browser**, then **Copy link**. Open the link in your regular browser on the same phone while connected to **BuildRush-Car** to resume the photo step. |
| Scoring stays pending | Check that the laptop is on **BuildRush-Car**, the worker is signed in, and the admin dashboard shows it as ready or scoring. Check the worker terminal for errors. |
| A photo needs a retake | Photograph the full finish zone from above, improve the lighting, and keep all delivered blocks visible. |
| Storage is unavailable | Check Arduino Serial Monitor at `115200` baud for LittleFS errors. Preserve the flash data while diagnosing the problem. |
| Score download fails during play | Wait until the active drive ends, then click **Download scores** in the signed-in admin dashboard. |

## Privacy and deployment notes

- The truck serves the booth over local HTTP and stores registrations and completed results in LittleFS. Keep admin credentials and identifiable exports with authorized booth staff.
- Finish-zone photos stay temporarily in memory. The truck clears them after scoring, a retake request, turn release, or 10 minutes.
- Players can ask the lead organizer at the registration desk to access, correct, or delete their data. The signed-in admin can use **Delete data** or **Delete all player data** after finishing or releasing the active turn.
- The booth privacy notice calls for deleting identifiable records and copies within 30 days after prize distribution, or after the exhibit if there are no prizes. Apply the same schedule to exports, imported databases, and backups.
