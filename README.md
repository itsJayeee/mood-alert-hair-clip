# Mood Alert Hair Clip: materials, tutorial & code

Nov 30, 2026 · Jaye

A wearable pixel screen that shows how you feel and what people can do for you. One button changes your mood, the other changes your request. Beginner-friendly, about a weekend of work.

## Materials

You need one dev board, one small battery with the right plug, and a hair clip. Everything else is a computer and a USB-C cable.

| Item | What to look for | Notes |
| --- | --- | --- |
| LilyGO T-Display S3 | The basic version (no touch) is enough | The “brain”: ESP32-S3 chip, 1.9" colour screen (320 × 170) and two buttons. See the [LilyGO wiki](https://wiki.lilygo.cc/products/t-display-series/t-display-s3/). |
| 3.7 V Li-Po battery | Single cell, small enough to sit behind the board, with a **JST-GH 1.25 mm 2-pin** plug | The board's battery socket is [JST-GH 1.25 mm 2-pin](https://wiki.lilygo.cc/products/t-display-series/t-display-s3/). Most hobby Li-Pos come with the bigger JST-PH 2.0 mm plug, which does not fit. That is the mistake I made. |
| JST 1.25 mm battery cable (optional) | 2-pin pigtail “for LilyGO” | Use this if your battery has the wrong plug. Some boards come with one in the box, so check first. |
| Metal snap hair clip | Flat, at least as wide as the board | Plus something to attach it: \[how I attached mine\] |
| Charm (optional) | Keyring or star charm | Hang it from the clip for extra cute. |
| USB-C data cable | Must carry data, not just charge | Charge-only cables are a common reason the board doesn't show up on your computer. |
| Computer | Mac or Windows | For Arduino IDE. |

Check the battery polarity before you plug it in. The red wire must go to the **+** on the board; some cables are wired the other way round, and reversing it can damage the board.

## Software setup

All free. Do this once before you build.

1. **Install Arduino IDE 2** from [arduino.cc/en/software](https://www.arduino.cc/en/software).
2. **Install the ESP32 board package, version 2.0.14.** Open the Boards Manager (board icon in the left sidebar), search `esp32`, pick **esp32 by Espressif Systems**, choose **2.0.14** in the version dropdown and click Install. The screen library had problems with the newer 3.x versions on this board, and 2.0.14 is also a much smaller download.
3. **Install the screen library.** Open the Library Manager (books icon), search `TFT_eSPI`, install **TFT\_eSPI by Bodmer**.
4. **Tell the library which screen you have.** Open `Documents/Arduino/libraries/TFT_eSPI/User_Setup_Select.h` in a text editor (on a Mac: Finder → Cmd+Shift+G and paste the path). Put `//` in front of `#include <User_Setup.h>`, remove the `//` in front of `#include <User_Setups/Setup206_LilyGo_T_Display_S3.h>`, and save.
5. **Set the board options** under the Tools menu:

| Setting | Value |
| --- | --- |
| Board | ESP32S3 Dev Module |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| PSRAM | OPI PSRAM |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| USB Mode | Hardware CDC and JTAG |
| Port | The USB one that appears when you plug the board in |

## Step-by-step build

1. **Design your screens.** Mine has four moods (each with its own colour) and four requests, drawn in a pixel style at the screen's real size, 320 × 170 px. You can use mine as-is and skip to step 2.
2. **Download the code** (Code section below) and unzip it. Keep `mood_hairclip.ino` and `mood_assets.h` together in the `mood_hairclip` folder.
3. **Open `mood_hairclip.ino`** in Arduino IDE.
4. **Plug the board into your computer** with the USB-C cable. The screen lights up with the LilyGO logo the first time.
5. **Click Upload** (the arrow button, top left). The first compile takes a few minutes. When it says “Done uploading”, your mood screen appears.
6. **Try the buttons.** One button (GPIO14) changes the mood; the BOOT button (GPIO0) changes the request. The third button is reset. Your choice is remembered after you unplug it.
7. **Connect the battery** to the JST socket on the back of the board, red wire to **+**. Unplug USB and the screen should stay on.
8. **Attach the board to the hair clip.** \[How I attached mine.\] Tuck the battery behind the board so it sits flat against your hair.
9. **Clip it in.** If the text reads upside down once it's in your hair, change `SCREEN_ROTATION` from `1` to `3` at the top of the code and upload again.

Mine is still a prototype: I bought a battery with the wrong plug, so the wires are held together with sticky tack for now. Buy the JST-GH 1.25 mm plug and you won't need to.

## Code

The project is two files. `mood_hairclip.ino` (below) is the program. `mood_assets.h` holds every line of text and kaomoji as tiny pictures, so the board needs no font files; it's about 38 KB of numbers, so get it from the download instead of copying it.

**Download:** the zip at the end of this section has both files, ready to open in Arduino IDE.

```cpp
// Mood hairclip for LilyGO T-Display S3 (320x170)
//
// Top line:    how i feel right now      -> GPIO14 button cycles it
// Bottom line: what you can do for me    -> BOOT button (GPIO0) cycles it
// Both choices are remembered when the power is cut.
//
// Library: TFT_eSPI (Bodmer). In TFT_eSPI/User_Setup_Select.h, comment out
// "#include <User_Setup.h>" and enable
//   #include <User_Setups/Setup206_LilyGo_T_Display_S3.h>
// Board: "ESP32S3 Dev Module", USB CDC On Boot: Enabled, Flash 16MB, PSRAM: OPI PSRAM.
//
// All text is stored as pictures in mood_assets.h, so no font files are needed.

#include <TFT_eSPI.h>
#include <Preferences.h>
#include "mood_assets.h"

#define PIN_POWER_ON 15
#define PIN_LCD_BL   38
#define PIN_BTN_ASK  0     // BOOT button
#define PIN_BTN_MOOD 14

// Set to 3 if the picture is upside down when the clip is in your hair.
#define SCREEN_ROTATION 1

#define SCREEN_W 320
#define SCREEN_H 170
#define WHITE    0xFFFF

TFT_eSPI    tft;
TFT_eSprite spr(&tft);
Preferences prefs;

int  moodIndex = 0;
int  askIndex  = 0;
bool moodWasDown = false;
bool askWasDown  = false;
uint32_t lastPressAt = 0;

void drawText(const TextBitmap &t, int x, int y, uint16_t color) {
  spr.drawBitmap(x, y, t.bits, t.w, t.h, color);
}

void drawIcon(const uint8_t *rows, int x, int y, int scale, uint16_t color) {
  for (int r = 0; r < 8; r++)
    for (int c = 0; c < 8; c++)
      if (rows[r] & (0x80 >> c))
        spr.fillRect(x + c * scale, y + r * scale, scale, scale, color);
}

void drawScreen() {
  const Mood &m = MOODS[moodIndex];

  // Background with a 2 px outline.
  spr.fillSprite(m.ink);
  spr.fillRect(2, 2, SCREEN_W - 4, SCREEN_H - 4, m.bg);

  // Corner doodle.
  drawIcon(m.icon, 284, 10, 3, WHITE);

  // "how i feel right now" label box.
  int pillW = lbl_feel.w + 16;
  int pillH = lbl_feel.h + 6;
  spr.fillRect(13, 10, pillW, pillH, m.ink);
  spr.fillRect(15, 12, pillW - 4, pillH - 4, WHITE);
  drawText(lbl_feel, 21, 13, m.ink);

  // The mood itself.
  drawText(m.text, 12, 10 + pillH + 6, m.ink);

  // "what you can do for me" box with a hard shadow.
  const int cx = 13, cy = 103, cw = SCREEN_W - 29, ch = 55;
  spr.fillRect(cx + 3, cy + 3, cw, ch, m.ink);
  spr.fillRect(cx, cy, cw, ch, m.ink);
  spr.fillRect(cx + 2, cy + 2, cw - 4, ch - 4, WHITE);
  drawText(lbl_ask, cx + 10, cy + 4, m.soft);
  drawText(ASKS[askIndex], cx + 10, cy + 19, m.ink);

  spr.pushSprite(0, 0);
}

void setup() {
  pinMode(PIN_POWER_ON, OUTPUT);
  digitalWrite(PIN_POWER_ON, HIGH);   // keeps the screen powered on battery
  pinMode(PIN_LCD_BL, OUTPUT);
  digitalWrite(PIN_LCD_BL, HIGH);
  pinMode(PIN_BTN_MOOD, INPUT_PULLUP);
  pinMode(PIN_BTN_ASK, INPUT_PULLUP);

  tft.init();
  tft.setRotation(SCREEN_ROTATION);
  spr.setColorDepth(16);
  spr.createSprite(SCREEN_W, SCREEN_H);

  prefs.begin("moodclip", false);
  moodIndex = constrain(prefs.getInt("mood", 0), 0, MOOD_COUNT - 1);
  askIndex  = constrain(prefs.getInt("ask", 0), 0, ASK_COUNT - 1);

  drawScreen();
}

void loop() {
  bool moodDown = digitalRead(PIN_BTN_MOOD) == LOW;
  bool askDown  = digitalRead(PIN_BTN_ASK) == LOW;
  uint32_t now  = millis();

  if (now - lastPressAt > 180) {
    if (moodDown && !moodWasDown) {
      moodIndex = (moodIndex + 1) % MOOD_COUNT;
      prefs.putInt("mood", moodIndex);
      drawScreen();
      lastPressAt = now;
    }
    if (askDown && !askWasDown) {
      askIndex = (askIndex + 1) % ASK_COUNT;
      prefs.putInt("ask", askIndex);
      drawScreen();
      lastPressAt = now;
    }
  }
  moodWasDown = moodDown;
  askWasDown  = askDown;
  delay(10);
}
```

📦 **Download all files:** mood\_alert\_hair\_clip.zip (the sketch, `mood_assets.h`, the make-your-own script and a README)

## Make it yours

The download includes `make_your_own/generate_assets.py`, which turns your own words and colours into a new `mood_assets.h`. Because the text is stored as pictures, any character the font has works, kaomoji included.

1. Open `generate_assets.py` in any text editor and change the `MOODS` and `ASKS` lists near the top. Each mood has its text, background colour, text colour, label colour and a corner icon (`moon`, `sparkle`, `squiggle`, `cloud` or `heart`). You can have more or fewer than four.
2. Download the free font [DotGothic16](https://fonts.google.com/specimen/DotGothic16) and put `DotGothic16-Regular.ttf` next to the script.
3. Install two helpers once: `pip install pillow fonttools`
4. Run `python generate_assets.py`. It writes `mood_assets.h` and a `preview.png` of every screen, and warns you if a line is too long for the 320 px screen.
5. Copy the new `mood_assets.h` into the `mood_hairclip` folder, replacing the old one, and upload again.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Board package download fails (503, timeout) | Install version **2.0.14** instead of the newest. It's what this project uses anyway, and it's smaller. If it times out, try another network or wait and retry. |
| Can't find `User_Setup_Select.h` | Install TFT\_eSPI first. Then check Arduino IDE → Settings → Sketchbook location; the file is in `libraries/TFT_eSPI/` inside it. |
| Board doesn't show up as a port | Try another USB-C cable (some only charge). |
| Upload can't connect | Hold BOOT, tap reset, let go of BOOT, then upload again. |
| Screen stays black or the board keeps restarting | Check the ESP32 board package is 2.0.14, not 3.x, and that the TFT\_eSPI setup file was changed. |
| Battery plug doesn't fit | The board needs **JST-GH 1.25 mm 2-pin**. A JST-PH 2.0 mm plug is too big. Use a 1.25 mm adapter cable or buy a battery with the right plug. |
| Text is upside down in your hair | Change `SCREEN_ROTATION` from `1` to `3` and upload again. |

Stuck on something else? Ask in the comments and I'll help.

## Sources

- [LilyGO T-Display S3 wiki](https://wiki.lilygo.cc/products/t-display-series/t-display-s3/): specs, JST-GH 1.25 mm battery socket, TFT\_eSPI setup file
- Pixel font: [DotGothic16](https://fonts.google.com/specimen/DotGothic16) (SIL Open Font License)
