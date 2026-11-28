# jwjooth

```
       /\\                     jwjooth@archlinux
      /  \\                    ------------------
     / /\\ \\                   OS: Arch Linux x86_64
    / /__\\ \\                  Host: ThinkPad T480 (TrackPoint Only)
   / /____\\ \\                 Kernel: Linux 6.12-zen
  /_/      \\_\\                 Uptime: 42 days, 404 uncommitted stashes
                             Shell: zsh + st + tmux
                             WM: dwm (suckless patch #1337)
                             Editor: neovim (lua)
                             Terminal Font: JetBrainsMono Nerd Font
```

---

### `$ cat ~/.identity`

```ini
handle      = jwjooth
class       = Terminal Hermit / Arch Larper
residence   = Inside a 240Hz st terminal window
keyboard    = Corne split (lubed switches, QMK)
creed       = If it takes more than 10MB of RAM, rewrite it in C.
motto       = :wq is my love language
```

---

### `$ ls ~/dotfiles/`

- `dwm/` — patched from scratch, zero GUI bloat
- `nvim/` — custom lua configuration (no prebuilt distros)
- `tmux/` — session persistence across reboots
- `zsh/` — prompt optimized for speed & vim motions

---

### `$ cat ~/.values.ts`

```ts
// compiled daily, zero external dependencies
export const creed = {
  rejoice: "always",
  pray: "continually",
  giveThanks: "in all circumstances", // 1 Thess 5:16-18
} as const;
```

---

`root@arch:~#` rm -rf /windows
