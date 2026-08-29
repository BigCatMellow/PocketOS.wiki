# Troubleshooting

## PocketOS does not start

1. Turn the Miyoo off.
2. Remove the SD card and check that Onion OS still starts normally.
3. Reinstall the latest PocketOS release using the Setup Suite.

PocketOS uses a fail-open launcher hook. If PocketOS cannot start, Onion's standard menu should be used instead of leaving the device stuck.

## I do not see my games

- Check that each game is in the correct `Roms` subfolder.
- Make sure the file type is supported by the system emulator in Onion OS.
- Start Onion or PocketOS again after copying files so the library is re-read.

## Browse says there is no genre data

Run the PocketOS Genre Scanner on your computer and point it at the SD card. See [Your Game Library](Your-Game-Library) for the short walkthrough.

## I want to go back to the normal Onion menu

Run the Setup Suite and choose **Uninstall PocketOS**. This restores the standard Onion launcher and leaves your ROMs and saves alone.

## A theme or font is not what I expected

Open **Settings → Appearance** and choose another theme or font. Theme changes preview before you confirm them, so you can press **B** to cancel a preview.

## Reporting a problem

Create an issue on the [PocketOS repository](https://github.com/BigCatMellow/PocketOS/issues). Include:

- PocketOS version (shown in Settings → About PocketOS)
- Onion OS version
- Miyoo model
- What you pressed and what happened
- A photo or screenshot, if possible
