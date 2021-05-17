### Controlling the keyboard

```python
from pynput.keyboard import Key, Controller

keyboard = Controller()

# Press and release space
keyboard.press(Key.space)
keyboard.release(Key.space)

#Press key and release after press
keyboard.tap(Key.space)
# Type a lower case A; this will work even if no key on the
# physical keyboard is labelled 'A'
keyboard.press('a')
keyboard.release('a')

# Type two upper case As
keyboard.press('A')
keyboard.release('A')
with keyboard.pressed(Key.shift):
    keyboard.press('a')
    keyboard.release('a')

# Type 'Hello World' using the shortcut type method
keyboard.type('Hello World')
```

### Monitoring the keyboard
Use `pynput.keyboard.Listener` like this:
```python
from pynput import keyboard

def on_press(key):
    try:
        print('alphanumeric key {0} pressed'.format(
            key.char))
    except AttributeError:
        print('special key {0} pressed'.format(
            key))

def on_release(key):
    print('{0} released'.format(
        key))
    if key == keyboard.Key.esc:
        # Stop listener
        return False

# Collect events until released
with keyboard.Listener(
        on_press=on_press,
        on_release=on_release) as listener:
    listener.join()

# ...or, in a non-blocking fashion:
listener = keyboard.Listener(
    on_press=on_press,
    on_release=on_release)
listener.start()
```

### Keys

__alt__ = 0
A generic Alt key. This is a modifier.

__alt_gr__ = 0
The AltGr key. This is a modifier.

__alt_l__ = 0
The left Alt key. This is a modifier.

__alt_r__ = 0
The right Alt key. This is a modifier.

__backspace__ = 0
The Backspace key.

__caps_lock__ = 0
The CapsLock key.

__cmd__ = 0
A generic command button. On PC platforms, this corresponds to the Super key or Windows key, and on Mac it corresponds to the Command key. This may be a modifier.

__cmd_l__ = 0
The left command button. On PC platforms, this corresponds to the Super key or Windows key, and on Mac it corresponds to the Command key. This may be a modifier.

__cmd_r__ = 0
The right command button. On PC platforms, this corresponds to the Super key or Windows key, and on Mac it corresponds to the Command key. This may be a modifier.

__ctrl__ = 0
A generic Ctrl key. This is a modifier.

__ctrl_l__ = 0
The left Ctrl key. This is a modifier.

__ctrl_r__ = 0
The right Ctrl key. This is a modifier.

__delete__ = 0
The Delete key.

__down__ = 0
A down arrow key.

__end__ = 0
The End key.

__enter__ = 0
The Enter or Return key.

__esc__ = 0
The Esc key.

__f1__ = 0
The function keys. F1 to F20 are defined.

__home__ = 0
The Home key.

__insert__ = 0
The Insert key. This may be undefined for some platforms.

__left__ = 0
A left arrow key.

__media_next__ = 0
The next track button.

__media_play_pause__ = 0
The play/pause toggle.

__media_previous__ = 0
The previous track button.

__media_volume_down__ = 0
The volume down button.

__media_volume_mute__ = 0
The volume mute button.

__media_volume_up__ = 0
The volume up button.

__menu__ = 0
The Menu key. This may be undefined for some platforms.

__num_lock__ = 0
The NumLock key. This may be undefined for some platforms.

__page_down__ = 0
The PageDown key.

__page_up__ = 0
The PageUp key.

__pause__ = 0
The Pause/Break key. This may be undefined for some platforms.

__print_screen__ = 0
The PrintScreen key. This may be undefined for some platforms.

__right__ = 0
A right arrow key.

__scroll_lock__ = 0
The ScrollLock key. This may be undefined for some platforms.

__shift__ = 0
A generic Shift key. This is a modifier.

__shift_l__ = 0
The left Shift key. This is a modifier.

__shift_r__ = 0
The right Shift key. This is a modifier.

__space__ = 0
The Space key.

__tab__ = 0
The Tab key.

__up__ = 0
An up arrow key.

#### Use keyboard and MouseController at same time:
```python
from pynput.keyboard import Key, Controller as KeyboardController
from pynput.mouse import Button, Controller as MouseController

keyboard = KeyboardController()
mouse = MouseController()
```

#### Keyboard Tab rebuild Prozedure for pyinstaller exe
Prozedure:
```python
def key_tap(anzahl, keyname):
    k = int(anzahl)
    for j in range(k):
        keyboard.press(keyname)
        keyboard.release(keyname)
```

Maincode:
```python
# im Maincode dann die anzahl der Taps und danach den gewünschten key eintragen
key_tap(12, Key.tab)
```

#### Keyboard Combi of more keys in combination like alt + f4 or some else
Prozedure:
```python
def key_combi(keyzahl, keys):
    k = int(keyzahl)
    for j in range(0, k):
        keyboard.press(keys[j])
    for j in range(0, k):
        keyboard.release(keys[j])
```

Maincode:
```python
# signal in first character set the number of buttons to press
# say in the brackets [...,...,...]  which key in order from left to right you want to press and release
key_combi(2, [Key.alt_l, Key.f4])
```
Quelle: https://pythonhosted.org/pynput/keyboard.html
