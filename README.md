# xusas

Image metadata removal tool: xusas strips location, device and author details from photographs before you share them.

## What a photo carries

A phone picture usually records the coordinates where it was taken, the handset model, the lens, the exact time and sometimes a serial number. Many also contain a small embedded thumbnail that was generated before you cropped the image, so the part you removed is still there.

## Usage

```sh
xusas holiday.jpg
xusas --inspect *.heic
xusas --keep orientation,icc --out clean/ photos/
```

`--inspect` changes nothing and lists every block found, decoded where possible.

## What is removed

| Block | Contents |
|---|---| 
| EXIF | camera, time, GPS, thumbnail |
| XMP | editing history, author, face regions |
| IPTC | captions, contact details |
| Maker notes | vendor specific data |
| PNG text chunks | free form comments |

## Keeping what matters

Two things are retained unless you say otherwise: the orientation flag and the colour profile. Dropping the first makes portrait shots appear sideways, and dropping the second shifts colours on wide gamut screens.

## Lossless

Pixel data is never re-encoded. xusas rewrites the container and copies the compressed image segments byte for byte, so quality is identical and the operation takes milliseconds. The result is verified by decoding both versions and comparing them when `--verify` is given.

## Not covered

Metadata removal does not hide what the picture shows. Street signs, reflections and name badges are visible in the pixels, and the tool has no opinion about them. Sensor noise can also link a photograph to a specific camera, which no header edit can change.

## Video and documents

Only still images are handled: JPEG, PNG, WebP, HEIC and TIFF. Given a movie or a PDF, it refuses rather than reporting success on a file it did not clean.

## Exit status

0 means every file was cleaned, 1 means some metadata could not be removed and 2 means a file was unreadable. Originals are overwritten only with `--in-place`; otherwise copies are written with a `-clean` suffix.

## Batch safety

Files are processed one at a time and each result is written under a temporary name before being renamed into place, so an interrupted run never leaves a half written photograph behind. A summary at the end lists how many files held coordinates.

## Sidecar files

Photo managers often keep edits and ratings in a separate `.xmp` file next to the image, and some phones export an `.aae` file with adjustment history. These can repeat the location you just removed. xusas lists any sidecar it finds beside an input and leaves it out of the output folder, so copying that folder shares only the cleaned images.

## File names

A name such as `IMG_20240612_Lisbon_hotel.jpg` says as much as the header did. `--rename` replaces names with a short random token and writes the mapping to a local file that is not part of the output.

## Checking afterwards

Running `--inspect` on the output is the honest test, and the expected listing is short: orientation, colour profile and the basic image dimensions. Services that re-encode uploads often strip metadata themselves, but their behaviour varies between upload paths and changes without notice.
