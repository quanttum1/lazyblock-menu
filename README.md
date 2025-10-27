**lazyblock-menu** is a cute & simple wofi wrapper that allows you to enter lazyblock mode, preventing yourself from accessing certain programs. The list of the programs you don't want to access is in the file `~/.config/lazyblock-menu/blocklist.txt`. By the way, this program loves and respects you as a user ❤️

## Usage
Create `~/.config/lazyblock-menu/blocklist.txt` file and put there the list of programs you don't want to use when the program is lazyblocked. For example:
```txt
firefox
discord
```

After that run lazyblock-menu, and type/select `toggle_lazyblock`. Now it won't let you open those programs. Use `toggle_lazyblock` again to toggle it back off.

That's it!

## Installation
Run these commands:
```bash
curl https://raw.githubusercontent.com/quanttum1/lazyblock-menu/refs/heads/main/main.py > ~/.local/bin/lazyblock-menu
chmod u+x ~/.local/bin/lazyblock-menu
```
Just make sure `~/.local/bin/` is in your `$PATH`

---

Thank you for reading me :3
