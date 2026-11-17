# PET 2001 LRE – Hardware

320×200-Grafik und 16 umschaltbare Zeichensätze für PETs ohne CRTC
(PET 2001, 2001N/30xx/40xx ohne CRTC). Software: `pet2001-lre-sw`.

## Teile

- **CPU-Karte** im 6502-Sockel: 27512 mit zwei ROM-Sätzen (BASIC 2 / BASIC 4), 32 KB RAM, GAL (`gal/PET2001LRE_CPU.pld`)
- **Grafikplatine**: 62256-SRAM, 27C512 als Zeichen-EPROM, GAL22V10 (`gal/PET2001LRE_GLUE.pld`), 74HCT1G17 für φ1
- **Zeichen-ROM-Adapter**: Kombiplatine für 6540 und 2316
- **Video-RAM-Adapter**: für 6550 bzw. 2114, 26-poliger Wannenstecker (R/W an Pin 2 zwischen GND)

Die alten Video-RAMs können bleiben: Pin 8 (/CS) beim 2114 bzw. Pin 18 (/CS4) beim 6550 abknipsen,
der Adapter hält ihn über 100 kΩ (R7–R10) auf High. Wer die RAMs auslötet, lässt R7–R10 weg.

## Stand

Entwurf, noch nicht gefertigt und nicht an echter Hardware getestet.
Offen: Sockelabstände und Bauteilfreiheit auf den einzelnen Boards
(320008, 320081, 320132, 320137, 320349), /WE-Timing bei 2114-Boards.
