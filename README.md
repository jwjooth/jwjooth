```
0x00000000:  4a 57 41 4f 4f 54 48  [ JWJOOTH_KERNEL_v6.12.8 ]
0x00000008:  61 72 63 68 20 62 74  [ ARCH_BTW_SYS_INIT ]
```

---

### `$ uname -a && uptime && free -h`

```
Linux archlinux 6.12-zen1-1-zen #1 SMP PREEMPT_DYNAMIC Zen x86_64 GNU/Linux
 04:20:13 up 42 days, 1337 panes, load average: 0.01, 0.03, 0.00
total        used        free      shared  buff/cache   available
Mem:           15Gi       2.1Gi        11Gi       128Mi       2.1Gi        12Gi
Swap:          8.0Gi         0B       8.0Gi
```

---

### `$ cat /proc/jwjooth/state --obsessions`

```ini
[!] FOCUS STATE      : Hyperfixated on reducing Neovim startup time by 0.4ms
[!] OCD ALIGNMENT    : All tmux pane borders must align on exact 80-column boundaries
[!] SLEEP STATUS     : Segmented (compiling LLVM/rustc acts as my alarm clock)
[!] HARDWARE         : ThinkPad T480 (Battery dead, tethered to wall, TrackPoint only)
[!] INPUT DEVICE     : Corne split keyboard, QMK firmware, homerow mods, zero mouse
[!] GIT REFLOG       : 4,096 uncommitted thoughts staged in local memory
```

---

### `$ nvim --headless +lua "print(vim.inspect(package.loaded))"`

```
- core/options.lua     → tabstop=2, shiftwidth=2, expandtab, number, relativenumber
- core/keymaps.lua     → leader = <Space>, hjkl muscle memory ingrained
- plugins/lazy.nvim    → telescope, treesitter, lspconfig, fugitive, harpoon
- statusline           → custom lua string, zero heavy UI plugins
```

---

### `$ tail -n 5 /var/log/kernel_panics.log`

```
[  420.1337] oom-killer: terminated Chrome tab to save 45MB RAM for `cargo build`
[  666.0000] dwm: suckless source patched (pertag + swallow + fibonacci layout)
[  900.0000] zsh: history file reached 1,000,000 lines (auto-deduplicated)
[ 1337.0000] warning: human social interaction attempted (connection refused)
```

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
