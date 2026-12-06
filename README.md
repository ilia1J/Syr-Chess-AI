<p align="center"><img src="docs/banner.svg" alt="Syr Chess AI · Analysis Studio" width="840"></p>

<h1 align="center">♟️ Syr Chess AI</h1>
<p align="center"><strong>Study a position. Compare engines. Replay the game.</strong></p>
<p align="center"><a href="https://github.com/ilia1J/Syr-Chess-AI/releases/tag/v3.2"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows_x64-174838?style=for-the-badge"></a> <img alt="Version 3.2" src="https://img.shields.io/badge/Release-3.2-956529?style=for-the-badge"> <a href="LICENSE"><img alt="GPL 3.0 or later" src="https://img.shields.io/badge/License-GPL--3.0--or--later-233950?style=for-the-badge"></a></p>
<p align="center"><a href="README_RU.md">Russian guide</a> · <a href="#-verify-the-download">Verify the download</a></p>

Syr Chess AI is a Windows chess analysis studio powered by Stockfish. It opens in Chrome and can analyze positions and run engine duels locally. The app interface is in Russian.

## ♟️ What you can do

| Feature | What it does |
| --- | --- |
| 🔎 **Study** | Load FEN or PGN and inspect the suggested move, score, and principal variation. |
| ⚔️ **Syr Duel** | Compare two UCI engines on one computer with a configurable clock. |
| 🛡️ **Guardian** | Recover from an engine process failure or switch to the reserve engine. |
| ⏱️ **Search modes** | Choose Smart, Maximum, Aggressive, or Blitz; tune the time, threads, and hash. |
| 📚 **History** | Replay local games and export them as PGN. |

## ⚡ Run on Windows

1. Open [Releases → 3.2](https://github.com/ilia1J/Syr-Chess-AI/releases/tag/v3.2) and download the ZIP under **Assets**.
2. Extract the entire archive to a folder you control. You'll need Google Chrome on Windows 11 x64; Python is included.
3. If you're comfortable running the historical, unsigned launcher, open **`SyrChessAI.exe`** from the extracted folder. Choose **Разбор** to study a position or **Syr Duel** for a local match.

> [!NOTE]
> This is the original archive, not a repack. It includes the original launcher, dependencies, and two Stockfish builds. The dev source tree matches the [official Stockfish commit](https://github.com/official-stockfish/Stockfish/commit/5d03b6e578a5eedc822e4563bdbb89e762fc2a59), but its EXE could not be independently matched against a downloadable upstream binary. A SHA-256 match proves the package is unchanged, not that its executables are signed or independently verified.

## 🔐 Verify the download

Compare the output of `Get-FileHash -Algorithm SHA256 -LiteralPath '<path to the downloaded ZIP>'` with the `.sha256` file under **Assets**.

## 📦 Source, credits, and fair play

The original ZIP includes application source, build scripts, tests, the two Stockfish source archives, and license notices. See the bundled `NOTICE.md` for upstream authorship. This project is independent and not affiliated with Stockfish or Chess.com. Application license: [GPL-3.0-or-later](LICENSE).

The original also contains a website test mode. This release does not imply permission to use it on Chess.com. Do not use engine assistance in games against other people; follow [Chess.com Fair Play](https://www.chess.com/legal/fair-play) and the [User Agreement](https://www.chess.com/legal/user-agreement).
