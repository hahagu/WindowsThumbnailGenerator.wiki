## Software does not start or states ".NET framework is required..."

Most likely, you did not install `.NET 5.0 Desktop Runtime` on your computer.

You can find the installer [here](https://dotnet.microsoft.com/download/dotnet/5.0).

**Be sure to install the desktop runtime, and not the normal runtime for the GUI.**

**The normal runtime is only necessary for the CLI (Console) variant.**

## Thumbnails not updating

If thumbnails are not updating, it is most likely the thumbnail cache not being properly updated.

Therefore, you need to reset the thumbnail cache.

To do this, you just need to check the `Clear Icon Cache` option when running the Thumbnail Generator.

**Please note that this option will restart Windows Explorer. Save your work before proceeding!**

## Folders containing special characters

The `desktop.ini` file by default, is always made in the native language encoding that your Windows is in.

However, when the software manually writes the `desktop.ini` file in UTF-8 encoding.

Therefore, your system needs to support UTF-8.

To enable the UTF-8 support, open Settings > Time & Language > Language & Region > Administrative language settings,

Open the Administrative tab, click on change system locale, and check the box that reads `Beta: Use Unicode UTF-8 for worldwide language support.

After restarting the PC, generate the thumbnails again, and the thumbnails should work.