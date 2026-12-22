# vurev

Image metadata scrubber CLI: vurev shows what a photo says about you and removes it without touching a single pixel.

## What hides in a picture

A phone photo can record the coordinates where you stood, the serial number of the lens, the owner name typed during setup, and a small preview image of the frame before you cropped it. Share the file and all of that travels with it.

## Look first

```sh
vurev show beach.jpg
```

```
gps          52.3702 N, 4.8952 E
body serial  042119007731
owner        M. de Vries
thumbnail    160x120 (differs from main image)
orientation  rotate 90
```

The thumbnail warning means the preview does not match the picture, which usually indicates a crop or a blur that the preview never received.

## Then strip

```sh
vurev strip beach.jpg -o beach.clean.jpg
```

For JPEG the tool copies compressed scan data byte for byte and drops the APP1, APP13 and comment segments. For PNG it keeps the chunks required for decoding and discards `tEXt`, `iTXt`, `zTXt`, `eXIf` and `tIME`. No recompression happens, so quality cannot degrade.

## Things worth keeping

Two fields change how the image looks, and removing them blindly causes complaints:

| Field | Default | Flag to remove |
|---|---|---|
| orientation | kept as a minimal Exif block | `--drop-orientation` |
| ICC colour profile | kept | `--drop-icc` |

Wide gamut photos look washed out without their profile. Sideways photos confuse everyone.

`--keep copyright,artist` preserves attribution while removing location and device details.

## Batches

```sh
vurev strip -r ./export --in-place --backup .orig
```

Files are written to a temporary name and renamed into position, so an interrupted run leaves either the old file or the new one. Without `--backup`, the `--in-place` flag asks for confirmation.

## Install

vurev is a single Zig program. `zig build -Doptimize=ReleaseSafe` produces the binary, with no libraries to install beside it.

## Limits

HEIC and camera raw formats are shown but not rewritten; their containers store offsets that are easy to corrupt, and vurev would rather decline than damage a negative. Nothing here can remove what is visible in the frame. A street sign, a reflection or a screen in the background identifies a place as well as any coordinate.

Sidecar files are a separate matter. If your editor wrote `beach.xmp` next to the photo, it may hold the same location, and vurev lists such neighbours so you remember to leave them out of the upload.

## Checking the result

Run `vurev show` on the cleaned copy. The expected answer is two lines at most, orientation and colour profile. Anything else means the file uses a vendor segment the program does not recognise, and it prints the segment marker and size so you can decide whether to drop it with `--drop-marker APP4`.

Some upload services strip metadata themselves and some preserve every byte, including attachments on issue trackers and files in shared drives. Cleaning before the file leaves your machine means you never have to remember which kind you are dealing with.

## Return codes

0 on success, 1 if any file was skipped because of its format, 2 if a write failed. A failed write leaves the source untouched.
