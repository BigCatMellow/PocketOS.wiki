# Health monitoring

PocketOS can keep a small local record of its own health. This is useful if you want to check for a memory problem or unexpected battery drain over a longer period.

## What it records

Once each minute while PocketOS is open, it records:

- Date and time
- Which PocketOS screen is open
- PocketOS memory use
- Available system memory
- Battery percentage
- Brightness level

It also records a row when PocketOS starts and exits.

It does **not** record game names, ROM paths, personal files, or send data online.

## Turn it on

After installing PocketOS v1.2.2 or later:

1. Put the SD card in your computer.
2. Open the `.tmp_update/logs` folder on the card.
3. Create an empty file named `pocketos_health.csv`.
4. Put the card back in the Miyoo and use PocketOS normally.

PocketOS will add samples to that file. The log is capped at 512 KB; when it is full, PocketOS keeps the previous log as `pocketos_health.csv.prev` and starts a new one.

## Create a report

1. Put the SD card in your computer.
2. Open a terminal in the folder that contains `pocketos-health-report.py` from the PocketOS release.
3. Run:

   ```sh
   python3 pocketos-health-report.py /path/to/your/SD-card
   ```

The report shows the sampled period, minimum and maximum PocketOS memory use, available memory, battery readings, and the last recorded event.

## Run an unattended active test

PocketOS v1.2.3 and later includes a Terminal runner that actively cycles the launcher without launching any games or saving your theme/font choices.

1. Open **Terminal** from Onion's Apps section.
2. Run this 30-minute test:

   ```sh
   sh /mnt/SDCARD/pocketos-stress-test.sh 30
   ```

3. Leave the Miyoo on. PocketOS keeps itself awake, changes views, exercises list rendering, font changes, and theme previews, then stops on its own.
4. Put the SD card back in your computer and run the health report.

You may use any whole-number duration from 1 to 180 minutes. A 30-minute run is a good first check; use 60–120 minutes for a stronger memory-stability test.

This automated test covers PocketOS. A stock Onion comparison must remain a separate passive/manual test because Onion's MainUI does not provide a safe built-in way to inject navigation input automatically.

## Record a stock Onion baseline

PocketOS v1.2.4 and later includes a separate monitor for Onion's normal MainUI. It runs in the background after you leave Terminal and records MainUI memory, available system memory, battery, and CPU governor once per minute.

1. Open **Terminal** from Onion's Apps section.
2. Start a 30-minute baseline:

   ```sh
   sh /mnt/SDCARD/onion-baseline-monitor.sh start 30
   ```

3. Exit Terminal to return to Onion's normal menu, then leave the Miyoo on for the same duration used for your PocketOS test.
4. Put the SD card in your computer and run:

   ```sh
   python3 pocketos-health-report.py --onion /path/to/your/SD-card
   ```

Use `status` instead of `start 30` to check whether it is running, or `stop` to end it early:

```sh
sh /mnt/SDCARD/onion-baseline-monitor.sh status
sh /mnt/SDCARD/onion-baseline-monitor.sh stop
```

For a fair battery comparison, use the same brightness, Wi-Fi state, volume, SD card, and test duration for both runs. Compare the reports rather than relying on a single battery reading.

## Turn it off

Delete `.tmp_update/logs/pocketos_health.csv` from the SD card. PocketOS will stop recording immediately on its next start.

## Sharing a report

If you ask for help, share `pocketos_health.csv` and, if present, `pocketos_health.csv.prev`. The files contain only the health data listed above.
