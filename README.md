<p align="center">
  <img src="assets/banner.svg" alt="Gazi Tuncay — full-stack developer" width="100%">
</p>

<p align="center">
  <img alt="Location" src="https://img.shields.io/badge/based_in-Canada-0b0f17?style=flat-square&labelColor=161b22">
  <img alt="Focus" src="https://img.shields.io/badge/focus-full--stack_·_game_servers_·_AI_·_desktop-0b0f17?style=flat-square&labelColor=161b22&color=ffb547">
  <img alt="Status" src="https://img.shields.io/badge/status-building-0b0f17?style=flat-square&labelColor=161b22&color=28c840">
</p>

## About me

I build things end to end: the website people land on, the account panel behind it, the game server it talks to, the Windows apps next to it, and the scripts that keep it all running on a Linux box.

- 🎮 Building **V-Roleplay** end to end: a Turkish MTA:SA roleplay server (~248k lines of Lua) and its web platform
- 🎙️ Developing **Asistan**, a Turkish voice assistant for Windows that runs on local and cloud AI models
- 🧠 Creating AI characters, mini-games and interactive systems inside online games
- 🖥️ Shipping small Windows tools in C#, most recently **Gazi Renk** and **Auto Clicker**
- 🤖 Running my own bots and automation services on a self-managed VDS
- 🧭 I care about security, honest data (no fake numbers on a dashboard) and tools that are easy to run

## Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=py,cs,dotnet,php,laravel,ts,js,astro,react,lua&theme=dark" alt="Languages and frameworks">
  <br>
  <img src="https://skillicons.dev/icons?i=html,css,mysql,sqlite,linux,bash,powershell,git,githubactions,vscode&theme=dark" alt="Tools and platforms">
</p>

| Area | What I use |
| --- | --- |
| **Frontend** | Astro, TypeScript, React, HTML/CSS |
| **Backend** | Laravel, PHP 8, Python (Flask), Node.js, REST APIs |
| **Desktop** | C#, .NET 10, .NET Framework, WPF, Win32 APIs, Direct3D 11 |
| **Data** | MariaDB / MySQL, SQLite |
| **Game dev** | MTA:SA Lua resources (server and client), binary game protocols, in-game logic |
| **AI** | LLM routing across local and cloud models, Whisper speech-to-text, agents with memory |
| **Ops** | Linux VDS, shell and PowerShell automation, GitHub Actions, git-crypt |
| **Security** | Semgrep, gitleaks, OWASP ZAP, dependency audits |

## Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎮 V-Roleplay Game Server</h3>
      <p>The full server codebase of a Turkish MTA:SA text roleplay server, written and rewritten by me.</p>
      <p><b>185 resources · ~1,100 Lua files · ~248k lines.</b> Accounts, factions, banking, businesses, property, vehicles, inventory, phone, prison, payday, anti-cheat, logs, Discord integration and a full DX interface layer.</p>
      <p>
        <img alt="Lua" src="https://img.shields.io/badge/Lua-0b0f17?style=flat-square&logo=lua&logoColor=white">
        <img alt="MTA:SA" src="https://img.shields.io/badge/MTA:SA-0b0f17?style=flat-square">
        <img alt="MySQL" src="https://img.shields.io/badge/MySQL-0b0f17?style=flat-square&logo=mysql&logoColor=white">
      </p>
      <sub>🔒 private codebase</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🏙️ V-Roleplay Web</h3>
      <p>The platform around the server: an SEO-friendly landing site, a player account panel and live city data read from the game database.</p>
      <p>2FA sign-in, game-account linking, characters, admin panel and a <b>support ticket system</b> with role separation and Discord notifications. Automated security checks: Semgrep, gitleaks, dependency audits and OWASP ZAP.</p>
      <p>
        <img alt="Astro" src="https://img.shields.io/badge/Astro-0b0f17?style=flat-square&logo=astro&logoColor=white">
        <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-0b0f17?style=flat-square&logo=typescript&logoColor=3178c6">
        <img alt="Laravel" src="https://img.shields.io/badge/Laravel-0b0f17?style=flat-square&logo=laravel&logoColor=ff2d20">
        <img alt="MariaDB" src="https://img.shields.io/badge/MariaDB-0b0f17?style=flat-square&logo=mariadb&logoColor=white">
      </p>
      <sub>🔒 private repository</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎙️ Asistan</h3>
      <p>A Turkish voice assistant for Windows, designed around safety from day one.</p>
      <p>Wake word and local Whisper speech-to-text, controlled PC actions behind a permission gate, on-demand screen understanding, memory, automations and scheduled tasks that resume after a restart. Routes between local and cloud models with a privacy gate, and has a global emergency-stop hotkey.</p>
      <p><b>150+ test files</b> covering each stage's acceptance criteria.</p>
      <p>
        <img alt="Python 3.12" src="https://img.shields.io/badge/Python_3.12-0b0f17?style=flat-square&logo=python&logoColor=ffd43b">
        <img alt="Whisper" src="https://img.shields.io/badge/Whisper-0b0f17?style=flat-square">
        <img alt="pydantic" src="https://img.shields.io/badge/pydantic-0b0f17?style=flat-square&logo=pydantic&logoColor=e92063">
        <img alt="pytest" src="https://img.shields.io/badge/pytest-0b0f17?style=flat-square&logo=pytest&logoColor=0a9edc">
      </p>
      <sub>🔒 private repository</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🧠 In-Game AI &amp; Logic Systems</h3>
      <p>AI agents and game logic for an online social game.</p>
      <ul>
        <li>A chat character with memory, backed by Gemini, and a web panel to run it.</li>
        <li>A <b>72×40 in-game video wall</b> that plays images, GIFs and animations uploaded from the browser.</li>
        <li>Complete multiplayer mini-games: rounds, teams, finals, rewards and leaderboards.</li>
      </ul>
      <p>
        <img alt="Python" src="https://img.shields.io/badge/Python-0b0f17?style=flat-square&logo=python&logoColor=ffd43b">
        <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-0b0f17?style=flat-square&logo=javascript&logoColor=f7df1e">
        <img alt="C#" src="https://img.shields.io/badge/C%23-0b0f17?style=flat-square&logo=dotnet&logoColor=a371f7">
        <img alt="Gemini" src="https://img.shields.io/badge/Gemini-0b0f17?style=flat-square&logo=googlegemini&logoColor=8e75b2">
      </p>
      <sub>🔒 private repository</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 Gazi Renk</h3>
      <p>Per-game display color profiles for Windows. Vibrance, brightness, contrast, gamma and temperature change only while the chosen game is in front, then return to normal.</p>
      <p>NVIDIA NvAPI and gamma ramps in full screen, a Direct3D 11 overlay in windowed mode, crash-safe color restore and its own installer. Never touches game memory.</p>
      <p>
        <img alt="C#" src="https://img.shields.io/badge/C%23-0b0f17?style=flat-square&logo=dotnet&logoColor=a371f7">
        <img alt="WPF" src="https://img.shields.io/badge/WPF-0b0f17?style=flat-square">
        <img alt=".NET Framework 4.8" src="https://img.shields.io/badge/.NET_Framework_4.8-0b0f17?style=flat-square&logo=dotnet&logoColor=a371f7">
        <img alt="Direct3D 11" src="https://img.shields.io/badge/Direct3D_11-0b0f17?style=flat-square">
      </p>
      <sub>🔒 private repository</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🖱️ Auto Clicker</h3>
      <p>Desktop automation for Windows: clicks, key rules, text typing and a macro recorder with step-by-step editing.</p>
      <p>Intervals from 1 ms to 7 days, many rules running at once, configurable hotkeys and one key that stops everything. No external dependencies, with engine, service and desktop tests.</p>
      <p>
        <img alt="C#" src="https://img.shields.io/badge/C%23-0b0f17?style=flat-square&logo=dotnet&logoColor=a371f7">
        <img alt=".NET 10" src="https://img.shields.io/badge/.NET_10-0b0f17?style=flat-square&logo=dotnet&logoColor=a371f7">
        <img alt="WPF" src="https://img.shields.io/badge/WPF-0b0f17?style=flat-square">
      </p>
      <sub>🔒 private repository</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔌 Game Protocols &amp; Marketplace Tools</h3>
      <ul>
        <li>A from-scratch client for an ENet (UDP) game protocol: compression, checksums, fragment reassembly and a two-stage handshake, verified byte for byte against captured packets.</li>
        <li>A multi-session manager that speaks a binary TCP protocol directly.</li>
        <li>An NFT marketplace agent on Immutable X: automatic repricing, wallet tracking and alerts.</li>
      </ul>
      <p>
        <img alt="Python" src="https://img.shields.io/badge/Python-0b0f17?style=flat-square&logo=python&logoColor=ffd43b">
        <img alt="Node.js" src="https://img.shields.io/badge/Node.js-0b0f17?style=flat-square&logo=nodedotjs&logoColor=5fa04e">
        <img alt="React" src="https://img.shields.io/badge/React-0b0f17?style=flat-square&logo=react&logoColor=61dafb">
        <img alt="Wireshark" src="https://img.shields.io/badge/Wireshark-0b0f17?style=flat-square&logo=wireshark&logoColor=1679a7">
      </p>
      <sub>🔒 private repository</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 Bots, Data &amp; Automation</h3>
      <p>Discord tooling for message archiving and search, with SQLite storage, keyword, regex and link filters, and notification relays.</p>
      <p>A TikTok profile analytics dashboard, and tracking services, self-hosted on a Linux VDS with versioned backups and encrypted secrets.</p>
      <p>
        <img alt="Python" src="https://img.shields.io/badge/Python-0b0f17?style=flat-square&logo=python&logoColor=ffd43b">
        <img alt="Flask" src="https://img.shields.io/badge/Flask-0b0f17?style=flat-square&logo=flask&logoColor=white">
        <img alt="SQLite" src="https://img.shields.io/badge/SQLite-0b0f17?style=flat-square&logo=sqlite&logoColor=4db6e2">
        <img alt="Linux" src="https://img.shields.io/badge/Linux-0b0f17?style=flat-square&logo=linux&logoColor=white">
      </p>
      <sub>🔒 private repository</sub>
    </td>
  </tr>
</table>

## Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=gazituncay&hide_border=true&background=0b0f17&ring=ffb547&fire=ff6b6b&currStreakLabel=ffb547&sideLabels=c9d1d9&currStreakNum=f0f6fc&sideNums=f0f6fc&dates=8b949e&stroke=21262d" alt="GitHub streak">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gazituncay/gazituncay/output/github-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/gazituncay/gazituncay/output/github-snake.svg">
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/gazituncay/gazituncay/output/github-snake-dark.svg">
  </picture>
</p>

---

<p align="center">
  <sub>Most of my work lives in private repositories. Happy to talk about it — open an issue here or reach out.</sub>
</p>
