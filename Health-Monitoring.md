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

## Turn it off

Delete `.tmp_update/logs/pocketos_health.csv` from the SD card. PocketOS will stop recording immediately on its next start.

## Sharing a report

If you ask for help, share `pocketos_health.csv` and, if present, `pocketos_health.csv.prev`. The files contain only the health data listed above.
