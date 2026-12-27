# XwdPlaneBerth

[配布ZIPをダウンロード](./XwdPlaneBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Reversible offline compatibility conversion of a narrow, complete, 8-plane indexed XWD v7 XYPixmap into a normal byte-per-pixel ZPixmap. A legacy file can store a palette index across eight separately stored bit planes, while some readers only implement packed pixel data. We preserve the exact 8-bit indices, all 256 original 16-bit RGB palette records, the name and unrelated header fields, and recover the old layout plus arbitrary scanline padding bits from a receipt.

A one-time preflight with a completely synthetic normal 9×3 XYPixmap returned "Not yet implemented in FFmpeg" on installed FFmpeg 7.1.6; a separately encoded ordinary ZPixmap read all 27 pixels exactly. This is a version/route limitation, not a corrupted image or security investigation. No live screen acquisition or user window data. We did not retry the unsupported source; formal and replay readers receive only normal candidates and independently generated normal references.

## Quick use

Python 3.10+ standard library. No network, account, fee, installation or external source files required. Use new output paths.

~~~
python3 -B xwd_plane_berth.py normalize examples/verification/case-00-source.xwd repaired.xwd receipt.json --accept-full-x11-xy-planes
python3 -B xwd_plane_berth.py restore repaired.xwd receipt.json original.xwd
~~~

The authority option confirms the input contains all eight index bit planes in the documented X11 order, along with a complete authoritative palette. The decoder does not infer lost planes or palette keys. The original remains unchanged. The receipt contains the former layout fields and only logical scanline padding bits (not a copy of the visible raster), together with input/output SHA-256 and dimensions. Restore repacks the plane bits from candidate pixel indices, uses the saved padding, checks both hashes and repeats the conversion to check the complete receipt. A receipt is not a signature; an edited candidate is deliberately rejected. Exit code 0 PASS or RESTORED; 2 HOLD, invalid arguments or I/O error. No overwriting existing files.

## Supported input

- XWD version 7, 100-byte big-endian header, one terminated window-name field, complete indexed 8-bit PseudoColor XYPixmap (format 1, depth 8, bits_per_pixel 1), xoffset 0, pixel masks zero.
- Width/height 1–4096, area ≤1,000,000, name extent 1–257 bytes including terminal NUL, simple window dimensions matching image and border 0. Window origin fields are retained. Total file ≤4,000,000 bytes.
- Image byte order and bitmap bit order independently 0 or 1 (least/most significant first). Bitmap unit and scanline pad independently 8,16,32 bits, with unit ≤ pad. Exact row stride ceil(width/pad)×pad/8; eight complete equal-size planes, most-significant index bit first, no unexplained bytes. Any padding value allowed. 24 legal order/layout combinations.
- Exactly 256 color records, both declared counts 256, in canonical index order 0…255. All three RGB fields present (flags 7, record padding zero); bits_per_rgb 1–16. Full 16-bit color words and even duplicate RGB entries are retained byte-for-byte; index identity is independent from visible color. Unordered/duplicate/missing color IDs HOLD rather than applying an unrelated palette repair.
- Candidate: format 2, depth 8, bpp 8, tight width-byte rows, byte/bit order 1 and unit/pad 8. Only format, byte order, unit, bit order, pad, bpp and row stride fields may change. All other header bytes, name and palette stay exact.

Other depth/visual format, packed or partial plane inputs, nonzero offset, unexpected stride/trailing bytes, incomplete/ambiguous palette or unknown header profile are HOLD. No RGB conversion, color management, resizing, alpha, actual screen capture, server connection, personal data, external resources, physical/industrial use. This is not a general XWD decoder or sanitizer.

## Exact conversion

For each plane p=7…0, visit rows top-to-bottom. For each scanline unit u of U bits, read its raw bytes as the unsigned integer in the recorded byte order. For the logical bit position k from the unit's left side, test bit k for LSBFirst bitmap order or U−1−k for MSBFirst. At x<width accumulate that bit into index position p of (x,y). At x≥width append to that plane-row's saved logical padding integer, from left to right. The padding width is known from row stride ×8−width; leading zero bits are therefore not lost. The normalized raster is simply the resulting index bytes by row.

Restore reverses that mapping. For every plane row, take candidate index bit p at each visible x, then the saved logical tail for other positions, assemble the original bit order per unit and emit the original byte order. Each stored visible bit has exactly one inverse position; each non-visible bit appears in the receipt exactly once. No approximations or palette word transformations. The independent oracle builds and reads planes using bit strings and sequence reversals (instead of production word shifts), constructs the ordinary reference directly from the known index grid, and tests exact candidate/reference, raw metadata, receipt and source restoration.

## Verified evidence

~~~
sh tests/verify_release.sh review
~~~

A fresh output directory is required. The format conversion and independent oracle need only the Python standard library. Native tests need installed ImageMagick Q16 and FFmpeg/ffprobe. This package was tested with ImageMagick 7.1.1-43 Q16 and FFmpeg 7.1.6-0+deb13u1. All supplied assets were created synthetically, with no user screen, real image or audio.

- 2,808 image cases, 569,767 exact index pixels / 4,558,136 visible bit values. All 24 XY layouts, all 32 possible tail widths (0–31), all 256 index values, every 65,536 code value of each of the three 16-bit palette channels.
- 746,768 source plane bytes, 1,416,008 padding bits (708,654 set), 8,626,176 unchanged palette bytes, 243,186 unchanged non-target header/name bytes, 9,694,754 restored original bytes. 41 unsupported input HOLDs + 14 damaged receipt/candidate HOLDs.
- ImageMagick Q16: 48 pairs of ordinary candidate/independent reference (96 decodes, 7,792 pixels, 46,752 RGB bytes) exactly match independent RGB16 big-endian code output.
- FFmpeg: same 48 pairs / 96 decodes / 7,792 pixels, 23,376 RGB bytes exactly match independent high-byte RGB8. FFmpeg's observed output conversion is 8-bit; full source 16-bit palette precision remains in output XWD bytes. No guarantee of universal display, other readers or other formats.
- Formal native comparisons and replay never feed the unsupported input path to FFmpeg or ImageMagick. The independently constructed references and candidates are byte-identical normal ZPixmaps; native tests therefore validate decoded semantics of independently assembled files rather than old decoder support.

See docs/SOURCES.md and examples/verification/{oracle,native}.json. MIT license.
