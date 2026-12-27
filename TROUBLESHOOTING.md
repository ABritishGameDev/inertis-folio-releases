# Troubleshooting

## Windows says "Windows protected your PC"

The installer is not code-signed yet. If you downloaded it from this repository, choose **More info**, then **Run anyway**. You can [check the SHA-256](INSTALLATION.md#check-the-download) first. Do not turn off SmartScreen or your antivirus.

## My files do not appear

1. Choose **Scan library** and wait for it to finish.
2. Check that the file type is in the [format table](docs/compatibility.md). Folio skips types it does not know.
3. Look at **Library exclusions**. A folder name listed there is skipped everywhere.
4. Press **Clear** next to the search box, and set **Browse** to **All assets**.

## Assets are marked unavailable

The drive is unplugged, has a different letter, or the files were moved. Reconnect it and choose **Scan library**. If the folder has moved for good, add its new location as a library.

## A filter finds nothing

Image size and triangle filters only match files Folio has looked inside. Choose **Analyse page** for the page you are on, then filter again.

## A preview is missing

- Check the [format table](docs/compatibility.md). Some types are listed without a preview.
- Very large files are skipped on purpose: images over about 32 megapixels and models over 24 MB or 150,000 triangles.
- Video and compressed audio need FFmpeg installed and on your PATH.

## A duplicate check is slow

Same-size files must be read in full to compare them. Large files on an external drive take time. You can cancel, and finished work is kept.

## Folio says the catalogue is damaged

Folio offers to restore the newest good backup when it starts, and keeps the damaged file. Your original assets are not affected.

## Still stuck?

Open **About > Verify installation**, then **Repair** if it finds a problem. If that does not help, [report it](https://github.com/ABritishGameDev/inertis-folio-releases/issues/new?template=bug-report.yml).
