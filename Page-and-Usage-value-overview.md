This page gives an overview of the keys, buttons and special event encoded thriough the page and usage attributes of an [action node](https://github.com/UserXXX/Claw/wiki/Action-Node).

### Mouse scroll wheel

| Page | Usage | Key / Button / special function                   | Notes |
| ---- | ----- | ------------------------------------------------- | ----- |
| 0x01 | 0x38  | Scroll wheel                                      | value set to 0x01 means scroll up (away from user) and 0xFF means scroll down (towards user) |

### Keyboard keys
The given key is the key, the scan code is mapped to on an american keyboard.

| Page | Usage | Print code | Key / Button / special function                   | Notes |
| ---- | ----- | ---------- | ------------------------------------------------- | ----- |
| 0x07 | 0x04  |    0x1E    | A                                                 |       |
| 0x07 | 0x05  |    0x30    | B                                                 |       |
| 0x07 | 0x06  |    0x2E    | C                                                 |       |
| 0x07 | 0x07  |    0x20    | D                                                 |       |
| 0x07 | 0x08  |    0x12    | E                                                 |       |
| 0x07 | 0x09  |    0x21    | F                                                 |       |
| 0x07 | 0x0A  |    0x22    | G                                                 |       |
| 0x07 | 0x0B  |    0x23    | H                                                 |       |
| 0x07 | 0x0C  |    0x17    | I                                                 |       |
| 0x07 | 0x0D  |    0x24    | J                                                 |       |
| 0x07 | 0x0E  |    0x25    | K                                                 |       |
| 0x07 | 0x0F  |    0x26    | L                                                 |       |
| 0x07 | 0x10  |    0x32    | M                                                 |       |
| 0x07 | 0x11  |    0x31    | N                                                 |       |
| 0x07 | 0x12  |    0x18    | O                                                 |       |
| 0x07 | 0x13  |    0x19    | P                                                 |       |
| 0x07 | 0x14  |    0x10    | Q                                                 |       |
| 0x07 | 0x15  |    0x13    | R                                                 |       |
| 0x07 | 0x16  |    0x1F    | S                                                 |       |
| 0x07 | 0x17  |    0x14    | T                                                 |       |
| 0x07 | 0x18  |    0x16    | U                                                 |       |
| 0x07 | 0x19  |    0x2F    | V                                                 |       |
| 0x07 | 0x1A  |    0x11    | W                                                 |       |
| 0x07 | 0x1B  |    0x2D    | X                                                 |       |
| 0x07 | 0x1C  |    0x15    | Y                                                 | Z for german keyboards |
| 0x07 | 0x1D  |    0x2C    | Z                                                 | Y for german keyboards |
| 0x07 | 0x1E  |    0x02    | One (1)                                           |       |
| 0x07 | 0x1F  |    0x03    | Two (2)                                           |       |
| 0x07 | 0x20  |    0x04    | Three (3)                                         |       |
| 0x07 | 0x21  |    0x05    | Four (4)                                          |       |
| 0x07 | 0x22  |    0x06    | Five (5)                                          |       |
| 0x07 | 0x23  |    0x07    | Six (6)                                           |       |
| 0x07 | 0x24  |    0x08    | Seven (7)                                         |       |
| 0x07 | 0x25  |    0x09    | Eight (8)                                         |       |
| 0x07 | 0x26  |    0x0A    | Nine (9)                                          |       |
| 0x07 | 0x27  |    0x0B    | Zero (0)                                          |       |
| 0x07 | 0x28  |    0x1C    | Enter                                             |       |
| 0x07 | 0x29  |    0x01    | Escape                                            |       |
| 0x07 | 0x2A  |    0x0E    | Backspace                                         |       |
| 0x07 | 0x2B  |    0x0F    | Tabstop (Tab)                                     |       |
| 0x07 | 0x2C  |    0x39    | Spacebar (Space)                                  |       |
| 0x07 | 0x2D  |    0x0C    | -                                                 | ß for german keyboards |
| 0x07 | 0x2E  | 0x0D / 0xE010 | =                                                 | Acute (´) for german keyboards |
| 0x07 | 0x2F  | 0x1A / 0xE011 | [                                                 | Ü for german keyboards |
| 0x07 | 0x30  |    0x1B    | ]                                                 | + for german keyboards (located on the main keyboard) |
| 0x07 | 0x31  |    0x2B    | \                                                 | # for german keyboards |
| 0x07 | 0x32  |    0x2B    | Unknown                                           |       |
| 0x07 | 0x33  |    0x27    | ;                                                 | Ö for german keyboards |
| 0x07 | 0x34  | 0x28 / 0xE012 | "                                                 | Ä for german keyboards |
| 0x07 | 0x35  | 0x29 / 0xE014 | ´                                                 | ^ for german keyboards |
| 0x07 | 0x36  |    0x33    | ,                                                 |       |
| 0x07 | 0x37  |    0x34    | .                                                 |       |
| 0x07 | 0x38  |    0x35    | /                                                 | - for german keyboards (located on the main keyboard) |
| 0x07 | 0x39  |    0x3A    | Capslock (Caps)                                   |       |
| 0x07 | 0x3A  |    0x3B    | F1                                                |       |
| 0x07 | 0x3B  |    0x3C    | F2                                                |       |
| 0x07 | 0x3C  |    0x3D    | F3                                                |       |
| 0x07 | 0x3D  |    0x3E    | F4                                                |       |
| 0x07 | 0x3E  |    0x3F    | F5                                                |       |
| 0x07 | 0x3F  |    0x40    | F6                                                |       |
| 0x07 | 0x40  |    0x41    | F7                                                |       |
| 0x07 | 0x41  |    0x42    | F8                                                |       |
| 0x07 | 0x42  |    0x43    | F9                                                |       |
| 0x07 | 0x43  |    0x44    | F10                                               |       |
| 0x07 | 0x44  |    0x57    | F11                                               |       |
| 0x07 | 0x45  |    0x58    | F12                                               |       |
| 0x07 | 0x46  |   0xE037   | Print                                             |       |
| 0x07 | 0x47  |    0x46    | Scroll                                            |       |
| 0x07 | 0x48  | 0x45 / 0xE046 | Num or Pause/Break                               |       |
| 0x07 | 0x49  |   0xE052   | Insert                                            |       |
| 0x07 | 0x4A  |   0xE047   | Home                                              | Pos1 for german keyboards |
| 0x07 | 0x4B  |   0xE049   | Page Up                                           |       |
| 0x07 | 0x4C  |   0xE053   | Del                                               |       |
| 0x07 | 0x4D  |   0xE04F   | End                                               |       |
| 0x07 | 0x4E  |   0xE051   | Page Down                                         |       |
| 0x07 | 0x4F  |   0xE04D   | Right arrow                                       |       |
| 0x07 | 0x50  |   0xE04B   | Left arrow                                        |       |
| 0x07 | 0x51  |   0xE050   | Down arrow                                        |       |
| 0x07 | 0x52  |   0xE048   | Up arrow                                          |       |
| 0x07 | 0x53  |   0xE045   | Num?                                              | Check this! |
| 0x07 | 0x54  |   0xE035   | Numpad /                                          |       |
| 0x07 | 0x55  |    0x37    | Numpad *                                          |       |
| 0x07 | 0x56  |    0x4A    | Numpad -                                          |       |
| 0x07 | 0x57  |    0x4E    | Numpad +                                          |       |
| 0x07 | 0x58  |   0xE01C   | Numpad Enter                                      |       |
| 0x07 | 0x59  |    0x4F    | Numpad 1                                          |       |
| 0x07 | 0x5A  |    0x50    | Numpad 2                                          |       |
| 0x07 | 0x5B  |    0x51    | Numpad 3                                          |       |
| 0x07 | 0x5C  |    0x4B    | Numpad 4                                          |       |
| 0x07 | 0x5D  |    0x4C    | Numpad 5                                          |       |
| 0x07 | 0x5E  |    0x4D    | Numpad 6                                          |       |
| 0x07 | 0x5F  |    0x47    | Numpad 7                                          |       |
| 0x07 | 0x60  |    0x48    | Numpad 8                                          |       |
| 0x07 | 0x61  |    0x49    | Numpad 9                                          |       |
| 0x07 | 0x62  |    0x52    | Numpad 0                                          |       |
| 0x07 | 0x63  |    0x53    | Numpad Del / Period                               |       |
| 0x07 | 0x64  | 0x00 / 0x56 | Unknown                                           | < for german keyboards |
| 0x07 | 0x65  |   0xE05D   | Menu (opens context menus)                        |       |
| 0x07 | 0x66  |   0xE05E   | Power                                             |       |
| 0x07 | 0x67  |    0x59    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x68  |    0x64    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x69  |    0x65    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x6A  |    0x66    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x6B  |    0x67    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x6C  |    0x68    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x6D  |    0x69    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x6E  |    0x6A    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x6F  |    0x6B    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x70  |    0x6C    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x71  |    0x6D    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x72  |    0x6E    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x73  |    0x76    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x85  |    0x7E    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x87  |    0x73    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x88  |    0x70    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x89  |    0x7D    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x8A  |    0x79    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x8B  |    0x7B    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x8C  |    0x5C    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x92  |    0x78    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x93  |    0x77    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0x94  |    0x76    | Unknown                                           | Keyboard dependant special key |
| 0x07 | 0xE0  |    0x1D    | Left Ctrl                                         |       |
| 0x07 | 0xE1  |    0x2A    | Left Shift                                        |       |
| 0x07 | 0xE2  |    0x38    | Left Alt                                          |       |
| 0x07 | 0xE3  |   0xE05B   | Left Windows                                      |       |
| 0x07 | 0xE4  |   0xE01D   | Right Ctrl                                        |       |
| 0x07 | 0xE5  | 0x36 / 0xE036 | Right Shift / Fake Right Shift                    |       |
| 0x07 | 0xE6  |   0xE038   | Right Alt                                         |       |
| 0x07 | 0xE7  |   0xE05C   | Right Windows                                     |       |

### Mouse buttons

| Page | Usage | Key / Button / special function                   | Notes |
| ---- | ----- | ------------------------------------------------- | ----- |
| 0x09 | 0x01  | Left mouse button (1st button)                    |       |
| 0x09 | 0x02  | Right mouse button (2nd button)                   |       |
| 0x09 | 0x03  | Scroll Wheel button (3rd button)                  |       |
| 0x09 | 0x04  | First additional button (X-button 1, 4th button)  |       |
| 0x09 | 0x05  | Second additional button (X-button 2, 5th button) |       |

### Hotkeys

| Page | Usage | Key / Button / special function                   | Notes |
| ---- | ----- | ------------------------------------------------- | ----- |
| 0x0C | 0x0B0 | Play                                              |       |
| 0x0C | 0x0B1 | Pause                                             |       |
| 0x0C | 0x0B3 | Fast Forward                                      |       |
| 0x0C | 0x0B4 | Rewind                                            |       |
| 0x0C | 0x0B5 | Next Track                                        |       |
| 0x0C | 0x0B6 | Previous Track                                    |       |
| 0x0C | 0x0B7 | Stop                                              |       |
| 0x0C | 0x0B8 | Eject                                             |       |
| 0x0C | 0x0CC | Stop / Eject                                      |       |
| 0x0C | 0x0CD | Play / Pause                                      |       |
| 0x0C | 0x0CE | Play / Skip                                       |       |
| 0x0C | 0x0E2 | Mute                                              |       |
| 0x0C | 0x0E9 | Volumne Up                                        |       |
| 0x0C | 0x0EA | Volumne Down                                      |       |
| 0x0C | 0x183 | Launch Media Player                               |       |
| 0x0C | 0x18A | Launch E-Mail Program                             |       |
| 0x0C | 0x192 | Launch Calculator                                 |       |
| 0x0C | 0x194 | Launch 'Computer'                                 |       |
| 0x0C | 0x221 | Search                                            |       |
| 0x0C | 0x223 | Launch Browser                                    |       |
| 0x0C | 0x224 | Back                                              |       |
| 0x0C | 0x225 | Forward                                           |       |
| 0x0C | 0x226 | Stop                                              |       |
| 0x0C | 0x227 | Refresh                                           |       |
| 0x0C | 0x22A | Bookmarks                                         |       |