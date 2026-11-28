<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColor_list=10,20,30&height=160&section=header&text=jwjooth&fontSize=50&fontColor=58a6ff&animation=fadeIn&fontAlignY=50&desc=kernel%20architect%20%7C%20tmux%20survivor%20%7C%20arch%20btw&descSize=13&descAlignY=78&descColor=8b949e&fontFamily=monospace" />

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&size=13&duration=3000&pause=1000&color=58a6ff&center=true&vCenter=true&width=640&lines=%24+exec+--mode%3Dcyber-hermit;%24+sysctl+-w+kernel.sched_latency_ns%3D1200000;%24+git+commit+-m+%22fix%3A+reality+segfault%22;%24+nvim+init.lua+%23+the+eternal+refactor;i+run+arch+btw.)](https://git.io/typing-svg)

<br/>

<table>
  <tr>
    <td align="center"><img src="https://komarev.com/ghpvc/?username=jwjooth&style=flat-square&color=58a6ff&labelColor=0d1117&label=VIEWS" /></td>
    <td align="center"><img src="https://img.shields.io/badge/ARCH-BTW-1793D1?style=flat-square&logo=archlinux&logoColor=white&labelColor=0d1117" /></td>
    <td align="center"><img src="https://img.shields.io/badge/NEOVIM-NIGHTLY-57A143?style=flat-square&logo=neovim&logoColor=white&labelColor=0d1117" /></td>
    <td align="center"><img src="https://img.shields.io/badge/WM-DWM-8b949e?style=flat-square&logo=dwm&logoColor=white&labelColor=0d1117" /></td>
    <td align="center"><img src="https://img.shields.io/badge/UPTIME-42d_1337h-58a6ff?style=flat-square&labelColor=0d1117" /></td>
  </tr>
</table>

</div>

---

### ⚡ `$ top -b -n 1 | head -n 5`

> **Active Processes & System Health**

| PID | USER | PR | NI | VIRT | RES | SHR | S | %CPU | %MEM | COMMAND |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| `001` | root | 20 | 0 | 12.4g | **4.2g** | 512m | S | 0.0 | 26.8 | `systemd --switched-root` |
| `1337`| jwjooth | 20 | 0 | 48.2g | **12.8g**| 2.1g | R | 98.4 | 82.1 | `nvim init.lua (lua runtime furnace)` |
| `2048`| jwjooth | 20 | 0 | 8.1g | **1.2g** | 320m | S | 1.2 | 7.6 | `tmux: server [session: fsociety]` |
| `4096`| jwjooth | 20 | 0 | 4.2g | **890m** | 180m | S | 0.5 | 5.2 | `zsh + starship + zoxide` |

---

### 📂 `$ tree ~/.config/ -L 2`

<details>
<summary><b>Click to inspect dotfiles hierarchy & weaponized configs</b></summary>

```bash
~/.config/
├── nvim/                   # 4,800 lines of pure Lua wizardry
│   ├── lua/
│   │   ├── core/           # options, autocommands, keymaps
│   │   ├── plugins/        # lazy.nvim spec sheet
│   │   └── lsp/            # custom LSP attach hooks & diagnostics
│   └── init.lua
├── tmux/
│   └── tmux.conf           # prefix C-a, resurrect, vim-pane navigation
├── zsh/
│   ├── .zshrc              # fast prompt, autosuggestions, syntax highlight
│   └── aliases             # rm -rf safety nets & git shortcuts
└── dwm/                    # suckless window manager source patchset
    ├── config.h            # dynamic tiling, gaps, scratchpads
    └── patch/              # autostart, pertag, swallow
```
</details>

---

### 🛠️ `$ lsp-workspace --stack`

<div align="center">

<img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,nodejs,python,rust,go,postgres,docker,git,linux,bash,neovim,vim,tmux&theme=dark&perline=8" />

</div>

| Layer | Primary Toolchain | Description / Philosophy |
|:---|:---|:---|
| **Language** | TypeScript / Rust / Go | Strict types, zero-cost abstractions, goroutine concurrency |
| **Frontend** | React / Next.js | Server components, SSR, sub-100ms hydration |
| **Backend & DB** | Node.js / Python / Postgres | Event loop mastery, connection pooling, ACID compliance |
| **Environment** | Arch Linux / DWM / St | Custom zen kernel patches, tiling window manager, zero GUI bloat |

---

### 📡 `$ journalctl -u jwjooth.service -f`

```log
[03:14:02] [kernel]   fsociety subsystem online. welcome back, operator.
[03:14:15] [oom]      low memory warning: browser process executed for safety override.
[03:15:00] [git]     index updated: 4,096 uncommitted thoughts cached in reflog.
[04:20:00] [cron]    daily reminder: "touch grass" daemon rejected by user policy.
[05:00:00] [matrix]  connection established with localhost:240hz.
```

---

<div align="center">

### 📊 `$ ./github-telemetry.sh --all`

<br/>

<img height="170" src="https://github-readme-stats.vercel.app/api?username=jwjooth&show_icons=true&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9&icon_color=58a6ff&count_private=true" />
&nbsp;&nbsp;
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=jwjooth&layout=compact&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9" />

<br/><br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=jwjooth&theme=dark&hide_border=true&background=0d1117&ring=58a6ff&fire=58a6ff&currStreakLabel=58a6ff&sideLabels=8b949e&dates=6e7681&currStreakNum=c9d1d9&sideNums=c9d1d9" />

<br/><br/>

<img src="https://ghchart.rshah.org/58a6ff/jwjooth" alt="jwjooth github contribution chart" />

</div>

---

<div align="center">

### `$ cat ~/.values.ts`

```ts
// Compiled daily with zero external dependencies
export const creed = {
  rejoice: "always",
  pray: "continually",
  giveThanks: "in all circumstances", // 1 Thess 5:16-18
} as const;
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:161b22,100:0d1117&height=70&section=footer&text=sunlight_is_a_compiler_error.&fontSize=13&fontColor=8b949e&animation=fadeIn&fontAlignY=55&fontFamily=monospace"/>

<sub>`root@fsociety:~#` rm -rf /windows</sub>

</div>
