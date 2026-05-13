# Sheh: Shell Exposed HTTP

> Seamlessly bridge the gap between local shell to your browser

[![NPM Version](https://img.shields.io/npm/v/@waxory/sheh?color=red)](https://www.npmjs.com/package/@waxory/sheh)
![License](https://img.shields.io/github/license/waxodium/sheh?color=blue)

---

### 💡 Overview
**Sheh** (Shell Exposed HTTP) is [Gotty](https://github.com/yudai/gotty) inspired. Sheh Is a command line tool that broadcast you terminal to your browser locally and with local network. To use your terminal through the browser. Works for every shells in existence

### 🛠 Features
*   **Zero-Config Routing:** Map shell scripts to URL paths instantly.
*   **JSON-First:** Automatically parses shell output into structured JSON responses.
*   **Environment Agnostic:** Runs anywhere if with Node.js
*   **Local Server:** Launch with localhost and with your local network.
*   **Browser Terminal:** Full UX experience in the terminal, that even your phone can easily controls it
*   **Cross-platform:** With Node.js, sheh able to work on all platform Linux, Unix, Windows. Across multiple shells Unix/Linux and powershell.

### Requirement:
- [Node.js](https://nodejs.org/en/download) (>v14)
- [npm](https://nodejs.org/en/download) (latest version)
- [nvm](https://nodejs.org/en/download)
- storage: >91MB
- shell: (any of your running & working shell binaries on linux/unix) OR powershell (on windows)

# Installation / Run from source
### Install from sheh official npm registry (reccomended)
```bash
npm install -g @waxory/sheh
sheh help
```

### Run from source
1. git clone the repo `github.com/waxodium/sheh`
```bash
git clone https://github.com/waxodium/sheh.git
cd sheh
npm install && npm run dev
```

# How sheh Works?
Sheh's project tree structure
```
.
├── main.js
├── public/
│   ├── css/
│   │   └── xterm.min.css
│   ├── index.html
│   └── lib/
│       ├── xterm-addon-fit.min.js
│       └── xterm.min.js
└── src/
    ├── child.js
    └── server.js
```
Backend

![express](https://img.shields.io/badge/express-111?style=flat-square&logo=express&logoColor=red)
![ws](https://img.shields.io/badge/ws-111?style=flat-square&logo=socketdotio&logoColor=white)
![node-pty](https://img.shields.io/badge/node--pty-111?style=flat-square&logo=gnometerminal&logoColor=white)
![node](https://img.shields.io/badge/node_standard_library-111?style=flat-square&logo=nodedotjs&logoColor=green)

Frontend

![xterm.js](https://img.shields.io/badge/xterm.js-111?style=flat-square&logo=anydesk&logoColor=white)
![morgan](https://img.shields.io/badge/morgan-111?style=flat-square&logo=datadog&logoColor=62F095)

The system is built on three primary pillars starting from first to last as low to high level:
### 1. The PTY
Sheh uses a native PTY or (Pseudo-Terminal) environment. This allows it to 
- maintain a live connection to the shell. Resulting a support for interactive commands and any custom loops program that has I/O
- Works across any shells

  ```
  sh, bash, zsh, ksh, dash, tcsh, csh, powershell, fish, nu, elvish, 
  murex, osh/ysh, ngs, xonsh, ion, yash
  ```
  - Inlcuding niche shells project: 
  
  [CGTerm](https://github.com/MasterArd/CGTerm), [fcsh](https://github.com/waxodium/fcsh), [arsh](https://github.com/sekiguchi-nagisa/arsh)

  (niche shells are not major projects. But it would most likely to work with sheh)

  - Loops Program with I/O
  

  Sheh would definitly works on any well loops program with I/O that ***AT LEAST*** handle `SIGINT`, `SIGTERM`, `SIGKILL`, `SIGSEGV`, `SIGQUIT` correctly by standard will able to interact with sheh. That loops program will becomes a loop of prompts handling all of the SIGNAL and executing sheh.

    Jump to: [How to apply your shell to sheh](https://github.com/waxodium/sheh/wiki/_new#how-to-apply-your-shell-with-sheh)

### 2. The Websocket
To achieve low-latency interaction, Sheh converts terminal data into a stream transmitted via WebSockets. This makes sure that as soon as a character is typed in the browser, it is sent to the underlying process, and the output is instantly broadcasted back.

This is considered as a bridge. And they're managed from the `./src/server.js` ([goto server.js](https://github.com/waxodium/sheh/blob/main/src/server.js))

### 3. XTerm as frontend
Finally on the client side, Sheh uses xterm.js and some custom written UX to render a full-featured terminal in the browser. This provides:  

  - Standard terminal emulation.

  - Mobile-responsive layouts with on-screen modifier keys:
    - sticky **CTRL** and **ALT** key
    - **ESC**, **TAB**, **HOME**, **END** keys.
    - the arrow keys for up, down, left and right: ↑ ↓ ← →.
    - the dash key `-`, slash `/`, backslash `\` and Pipe key `|`.
    - touch gestures for (pinch-to-zoom) to scale in and out of the terminal text.

The UI source wrote on `./public/index.html` ([goto index.html](https://github.com/waxodium/sheh/blob/main/public/index.html))

# How to apply your shell with sheh
To apply your custom shell, your program has to follow the ***at minimum*** standard to be able to use Sheh. It needs just `SIGINT`, `SIGTERM`, and `SIGKILL`, along with a looped user input-reader and raw outputting support, to allow Sheh to function correctly. Thus, it's not a guarantee, but it has been proven that unique custom-written shells can also apply Sheh's logic showcased from the [niche shells supports list](https://github.com/waxodium/sheh/tree/main#shells-support) with just any programming language that able to follow the ***at minimum*** standard as their program.
