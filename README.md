<div align="center">

# nvd7

**Ferramentas desktop · extensões de navegador · automação local**  
**Desktop tools · browser extensions · local automation**

![PT-BR](https://img.shields.io/badge/idioma-PT--BR-0b1220?style=flat-square)
![EN](https://img.shields.io/badge/lang-EN-0b1220?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776ab?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-2-24c8db?style=flat-square&logo=tauri&logoColor=white)
![MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-34d399?style=flat-square)

</div>

---

## Sobre

Desenvolvo ferramentas que rodam na máquina de quem as usa: um companheiro de
Valorant em Rust/Tauri, uma extensão de navegador Manifest V3 e um bot de Fortnite
com visão computacional. O denominador comum é privacidade e ausência de backend
próprio — nada sai do computador sem configuração explícita. Cada projeto tem
licença MIT, integração contínua e documentação para compilar ou executar localmente.

## Stack

- **Rust e Tauri 2** — backend desktop para Windows, comandos IPC, permissões e
  comunicação com APIs locais do Riot Client.
- **Python 3.11+** — OpenCV, Tkinter, OCR do Windows, leitura incremental de logs,
  threads e testes offline.
- **JavaScript** — Chrome Extensions (Manifest V3), service workers, Shadow DOM,
  `chrome.storage.local` e máquinas de estado.
- **HTML5 e CSS3** — interfaces estáticas e temas escuros, sem etapa de build web.
- **GitHub Actions** — testes automatizados, validação e builds de release.

## Projetos em destaque

| Projeto | O que faz | Stack | Status |
|---|---|---|---|
| [Crymora](https://github.com/nvd7/crymora) | Companheiro local de Valorant para Windows: pré-jogo do seu time, amigos, tracker por Riot ID e ajustes. Somente leitura. | Rust, Tauri 2, JS | v0.2.0 · MIT · 3 ★ |
| [Pirate Farm](https://github.com/nvd7/fortnite-pirate-farm) | Automação local do token Pirate Shop Access no Fortnite: captura em segundo plano, detecção por OpenCV e OCR. | Python, OpenCV, Tkinter | v1.4.0 · MIT · 10 ★ |
| [RiftStream AutoFarm](https://github.com/nvd7/riftstream-autofarm) | Extensão Chrome/Edge (MV3) com painel flutuante dentro do jogo para gestão de inventário e busca de lives na Twitch. | JavaScript, MV3 | v3.4.0 · MIT |

### Crymora

Leitor passivo das APIs locais do Riot Client: roster e elos do seu time, presença
de amigos, perfil completo por Riot ID e ajustes de tema/idioma. Sem leitura de
memória, injeção, overlay, automação de input ou telemetria. Instalador por usuário,
com SHA-256 publicado na release.
[Site](https://nvd7.github.io/crymora/) · [Releases](https://github.com/nvd7/crymora/releases/latest) · [Repositório](https://github.com/nvd7/crymora)

### Pirate Farm

Máquina de estados que combina o `FortniteGame.log` com `PrintWindow` + OpenCV para
identificar lobby, partida e tela de recompensa. Interface Tkinter em PT-BR, modo
segundo plano, OCR do Windows para nomes de recompensa e webhook opcional.
117 verificações offline no `selftest.py` e CI no Windows.
[Repositório](https://github.com/nvd7/fortnite-pirate-farm)

### RiftStream AutoFarm

Service worker, content scripts isolados em Shadow DOM e configuração em
`chrome.storage.local`. A engine lê a API oficial do jogo na própria página; o popup
consulta o ranking público e abre o chat da Twitch. Sem build e sem telemetria.
[Releases](https://github.com/nvd7/riftstream-autofarm/releases/latest) · [Repositório](https://github.com/nvd7/riftstream-autofarm)

## Trabalhando agora

- **Crymora** — roadmap: histórico de partidas no tracker, mais idiomas e assinatura do instalador.
- **Pirate Farm** — manutenção da v1.4.0 (movimento anti-AFK, OCR e retenção de capturas).
- **RiftStream AutoFarm** — manutenção da v3.4.0 (tema único e estratégia Top 1 de lives).

## Links

- GitHub: [@nvd7](https://github.com/nvd7)
- Crymora: [site](https://nvd7.github.io/crymora/) · [baixar](https://github.com/nvd7/crymora/releases/latest)
- RiftStream AutoFarm: [baixar](https://github.com/nvd7/riftstream-autofarm/releases/latest)

---

## About

I build tools that run on the user's machine: a Valorant companion in Rust/Tauri,
a Manifest V3 browser extension and a Fortnite bot with computer vision. The common
thread is privacy and no backend of my own — nothing leaves the computer without an
explicit setting. Every project is MIT licensed, covered by CI and documented so it
can be built or run locally.

## Stack

- **Rust and Tauri 2** — Windows desktop backend, IPC commands, scoped permissions,
  and integration with the local Riot Client APIs.
- **Python 3.11+** — OpenCV, Tkinter, Windows OCR, incremental log parsing, threads
  and offline tests.
- **JavaScript** — Chrome Extensions (Manifest V3), service workers, Shadow DOM,
  `chrome.storage.local` and state machines.
- **HTML5 and CSS3** — static interfaces and dark themes, with no web build step.
- **GitHub Actions** — automated tests, validation and release builds.

## Featured projects

| Project | What it does | Stack | Status |
|---|---|---|---|
| [Crymora](https://github.com/nvd7/crymora) | Local Valorant companion for Windows: allied pre-game roster, friends, Riot ID tracker and settings. Read-only. | Rust, Tauri 2, JS | v0.2.0 · MIT · 3 ★ |
| [Pirate Farm](https://github.com/nvd7/fortnite-pirate-farm) | Local automation of the Fortnite Pirate Shop Access token: background capture, OpenCV detection and OCR. | Python, OpenCV, Tkinter | v1.4.0 · MIT · 10 ★ |
| [RiftStream AutoFarm](https://github.com/nvd7/riftstream-autofarm) | Chrome/Edge extension (MV3) with an in-game floating panel for inventory and a popup that finds Twitch streams. | JavaScript, MV3 | v3.4.0 · MIT |

### Crymora

A passive reader of the local Riot Client APIs: allied roster and ranks, friend
presence, full Riot ID profile and theme/language settings. No game memory reads,
injection, overlay, input automation or telemetry. Per-user installer with a
published SHA-256 in each release.
[Site](https://nvd7.github.io/crymora/) · [Releases](https://github.com/nvd7/crymora/releases/latest) · [Repository](https://github.com/nvd7/crymora)

### Pirate Farm

A state machine combining `FortniteGame.log` with `PrintWindow` + OpenCV to detect
lobby, match and reward screen. PT-BR Tkinter interface, background mode, Windows OCR
for reward names and an optional webhook. 117 offline checks in `selftest.py` plus
Windows CI. [Repository](https://github.com/nvd7/fortnite-pirate-farm)

### RiftStream AutoFarm

Service worker, content scripts isolated in Shadow DOM and settings in
`chrome.storage.local`. The engine reads the game's official API from the page
itself; the popup queries the public ranking and opens the Twitch chat. No build,
no telemetry.
[Releases](https://github.com/nvd7/riftstream-autofarm/releases/latest) · [Repository](https://github.com/nvd7/riftstream-autofarm)

## Currently working on

- **Crymora** — roadmap: match history in the tracker, more languages and installer signing.
- **Pirate Farm** — maintaining v1.4.0 (anti-AFK movement, OCR and screenshot retention).
- **RiftStream AutoFarm** — maintaining v3.4.0 (single theme and Top 1 stream strategy).

## Links

- GitHub: [@nvd7](https://github.com/nvd7)
- Crymora: [site](https://nvd7.github.io/crymora/) · [download](https://github.com/nvd7/crymora/releases/latest)
- RiftStream AutoFarm: [download](https://github.com/nvd7/riftstream-autofarm/releases/latest)

---

<h2 align="center">Atividade · Activity</h2>

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=nvd7&show_icons=true&hide_border=true&bg_color=0d0d12&title_color=a855f7&text_color=e8e8f0&icon_color=f5c451" alt="GitHub stats for nvd7" width="460">
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=nvd7&layout=compact&hide_border=true&bg_color=0d0d12&title_color=a855f7&text_color=e8e8f0&langs_count=8" alt="Top languages for nvd7" width="460">

</div>
