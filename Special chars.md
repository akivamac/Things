
### Lines:


Em-dash:
```text
—
```
Box-drawing pipe:
```text
│
```

### Corners:

Straight corner 1:
```text
┌
```
Straight corner 2:
```text
┐
```
Straight corner 3:
```text
└
```
Straight corner 4:
```text
┘
```

curved corner 1:
```text
╭
```

curved corner 2:
```text
╮
```

curved corner 3:
```text
╰
```

curved corner 4:
```text
╯
```

### Double line chars:

Horizontal:
```python
═
```

Vertical:
```python
║
```

Top left:
```python
╔
```

Top right:
```python
╗
```

Bottom left:
```python
╚
```

Bottom right:
```python
╝
```

Left T:
```python
╠
```

Right T:
```python
╣
```

Top T:
```python
╦
```

Bottom T:
```python
╩
```

Cross:
```python
╬
```

### T-junctions:

Left T:
```python
├
```

Right T:
```python
┤
```

Top T:
```python
┬
```

Bottom T:
```python
┴
```

Cross:
```python
┼
```

### Arrows
Normal arrows:

Left:
```python
←
```

Right:
```python
→
```

Up:
```python
↑
```

Down:
```python
↓
```

Thick arrows:

Left:
```python
⬅
```

Right:
```python
➡
```

Up:
```python
⬆
```

Down:
```python
⬇
```
### Symbols
Check / x:

Check:
```python
✓
```

Cross:
```python
✗
```

Bullets / symbols:

Bullet:
```python
•
```

Black circle:
```python
●
```

White circle:
```python
○
```

Small bullet:
```python
◦
```

Copy:
```python
⧉
```

Download:
```python
⤓
```

Upload:
```python
⤒
```

Menu:
```python
☰
```

Dots:
```python
⋮
```

Horizontal dots:
```python
⋯
```
**Section sign**
```text
§
```

**Pilcrow**
```text
¶
```

**Plus/minus**
```text
±
```

**Not equal**
```text
≠
```

**Less than or equal**
```text
≤
```

**Greater than or equal**
```text
≥
```

**Approximately equal**
```text
≈
```

**Infinity**
```text
∞
```

**Multiply**
```text
×
```

**Divide**
```text
÷
```

**Degree**
```text
°
```

**Micro**
```text
µ
```

**Middle dot**
```text
·
```

**Bullet**
```text
•
```

**Copyright**
```text
©
```

**Registered**
```text
®
```

**Trademark**
```text
™
```
### Block chars:

Full block:
```text
█
```

Upper half block:
```text
▀
```

Lower half block:
```text
▄
```

Dark shade:
```text
▓
```

Medium shade:
```text
▒
```

Light shade:
```text
░
```
Black square
```text
■
```

White square
```text
□
```
### Python Colors

Black:
```python
"\033[30m"
```

Red:
```python
"\033[31m"
```

Green:
```python
"\033[32m"
```

Yellow:
```python
"\033[33m"
```

Blue:
```python
"\033[34m"
```

Magenta:
```python
"\033[35m"
```

Cyan:
```python
"\033[36m"
```

White:
```python
"\033[37m"
```

Bright black:
```python
"\033[90m"
```

Bright red:
```python
"\033[91m"
```

Bright green:
```python
"\033[92m"
```

Bright yellow:
```python
"\033[93m"
```

Bright blue:
```python
"\033[94m"
```

Bright magenta:
```python
"\033[95m"
```

Bright cyan:
```python
"\033[96m"
```

Bright white:
```python
"\033[97m"
```

Backgrounds use `4x` instead of `3x`:
```python
"\033[41m"   # red background
```

Brighter backgrounds use `10x`:
```python
"\033[101m"  # bright red background
```

RGB tweak:
```python
"\033[38;2;R;G;Bm"   # foreground
"\033[48;2;R;G;Bm"   # background
```

Example:
```python
"\033[38;2;255;100;0m"
```

Reset (everything):
```python
"\033[0m"
```

Bold:
```python
"\033[1m"
```

Dim:
```python
"\033[2m"
```

Underline:
```python
"\033[4m"
```
### Python movement

Up:
```python
"\033[1A"
```

Down:
```python
"\033[1B"
```

Right:
```python
"\033[1C"
```

Left:
```python
"\033[1D"
```

Move to column 10:
```python
"\033[10G"
```

Move to row 5, column 10:
```python
"\033[5;10H"
```

Turn cursor off:
```python
"\033[?25l"
```

Turn cursor on:
```python
"\033[?25h"
```

### Python deleting

Delete character in front of cursor:
```python
"\033[P"
```

Delete character behind cursor:
```python
"\033[D\033[P"
```

Delete from cursor to end of line:
```python
"\033[K"
```

Delete from start of line to cursor:
```python
"\033[1K"
```

Delete entire line:
```python
"\033[2K"
```

Delete from cursor down:
```python
"\033[J"
```

Delete from start to cursor:
```python
"\033[1J"
```

Delete entire screen:
```python
"\033[2J"
```