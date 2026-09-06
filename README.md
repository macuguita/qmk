# macuguita qmk keyboard software

### 1. Enter Bootloader (DFU Mode)
1. **Unplug** the USB cable from the keyboard.
2. Press and hold the **`ESC`** key.
3. **Plug the cable back in** while still holding `ESC`.
4. Release the key.

### 2. Build & Flash
Run these commands in your terminal:

```sh
nix develop
./scripts/build.sh
./scripts/flash.sh
```

*(Note: Make sure the physical toggle switch on the back is set to **Cable** mode).*
