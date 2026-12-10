HOKUTO NO KEN - RAOH GAIDEN - TEN NO HAOH  (PSP, ULJM05404 v1.02)
English Translation Patch v0.9 (beta) - Segata Kenshiro
======================================================================

WHAT YOU NEED
- The Japanese ISO of the game, version 1.02 (ULJM05404):
    size   314,834,944 bytes
    CRC32  D62919EC
    MD5    3c4c589f9692f367feed79685911ae74
    SHA-1  dbbe9faf1d135d4c0580a5c5c84cada6cfe47438
  Check the CRC32 before patching: the patch only works on this exact file.
- An xdelta patcher: xdelta UI, Delta Patcher (Windows/macOS/Linux), or the
  xdelta3 command line tool:
    xdelta3 -d -s "original.iso" "patch.xdelta" "Raoh Gaiden (English).iso"
- The patched ISO should have CRC32 460AC55A.

WHAT IS TRANSLATED
- Story mode: prologue, all 18 chapters and both endings.
- All menus, options, captions, results, pause, practice, network and save
  screens, the nickname (title) system and all battle quotes.
- The brush-written chapter title cards and special move names keep their
  original Japanese brush lettering, with an English subtitle added:
  technique names are transliterated ("Hokuto Hyakuretsuken"), as in our
  Hokuto no Ken 5 translation.
- Character select names, the title screen subtitle, the PSP menu title and
  the Memory Stick messages.
- Staff credits: roles are translated and all names romanized. Where no source with the
  person's own romanization was found, the standard reading of the name is used.
- The save data title and description in the PSP save list.

TRANSLATION CHOICES
- Names and terms follow the glossary of our Hokuto no Ken 5 English
  translation, so the two projects use the same words: original Japanese names
  in Latin letters (Raoh, Toki, Souther, Yuda...).
- "Ken-oh" (拳王) is Raoh's title, "the Fist King".
- "Touki" (闘気) is kept as it is: the visible fighting aura that the masters of
  Hokuto no Ken release when they fight. It is the same choice made in our
  Hokuto no Ken 5 translation, for consistency between the two games.

KNOWN LIMITS OF THIS BETA
- In the Nickname menu, a long word under the cursor is drawn slightly
  smaller so that it fits inside the orange box.
- Old saves made with the Japanese game keep working: they load normally and
  take the English title the next time the game saves.
- The patch file was checked with our own VCDIFF applier (it rebuilds the
  patched ISO byte for byte), not yet with xdelta3 or Delta Patcher themselves.
- Tested only on the PPSSPP emulator, not on a real PSP. The patch uses the
  decrypted game executable: PPSSPP runs it; custom firmware should too (untested).
- Checked on screen: title, main menu, Story Mode menu, Option menus,
  Nickname, character select, special moves of all 13 characters, the save
  screens, the whole normal scenario and the whole Extra Scenario (prologue,
  all chapters, title cards, intro and victory quotes, nicknames in the battle
  bars, both endings and the staff credits), the network lobby, the WLAN
  message and the save/load dialogs. Not yet seen on screen (checked for length
  and characters by our tools only): the battle request messages of network
  mode (they need a second PSP), the Memory Stick removal/full-card errors and
  the other battle quotes. Reports are welcome.

(C)2026 Segata Kenshiro English Translation
Free amateur work, not affiliated with the rights holders of Hokuto no Ken.
Do not distribute patched ISOs: distribute only this patch.
