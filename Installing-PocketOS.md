# Installing PocketOS

## Before you start

You need:

- A Miyoo Mini Plus with a working SD card.
- [Onion OS](https://github.com/OnionUI/Onion/releases/latest) already installed and booted at least once.
- The latest files from the [PocketOS Releases page](https://github.com/BigCatMellow/PocketOS/releases/latest).

> PocketOS is a launcher for Onion OS. It does not replace Onion OS.

## Recommended: use the Setup Suite

1. On the Releases page, download the **PocketOS Installer** for Linux, Windows, or macOS.
2. Extract it if it is an archive, then run the installer.
3. Select the root of your Miyoo SD card when asked.
4. Choose **Install PocketOS** and wait for the success message.
5. Safely eject the SD card, put it back in the Miyoo, and boot it.

The Setup Suite can also import ROM ZIP files and prepare genre data for Browse.

## Manual install

Use this method if you prefer working directly with files.

1. Download `pocketOS-vX.X.X.zip` from the Releases page.
2. Extract it to the **root** of the Miyoo SD card. Do not put it inside another folder.
3. Open a terminal in the SD card root.
4. Run:

   ```sh
   python3 install-pocketos.py
   ```

5. Safely eject the card and boot the Miyoo.

## Updating

Install the latest release over the existing installation using the same method. Your selected theme is preserved. Your ROMs and saves are not touched.

## Uninstalling

Open the Setup Suite and choose **Uninstall PocketOS**. This restores Onion's normal launcher. Your games and saves remain on the card.
