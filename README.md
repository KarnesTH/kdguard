<p align="center">
  <img src="./assets/kdguard-logo.svg" width="360" alt="kdguard" />
</p>

# kdguard

[![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Version](https://img.shields.io/badge/Version-0.7.0-28a745?style=for-the-badge&logo=github&logoColor=white)](https://github.com/KarnesTH/kdguard/releases/latest)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey?style=for-the-badge)](https://github.com/KarnesTH/kdguard/releases)

Generate and check secure passwords in the terminal. Run `kdg` and it asks for everything it needs.

## Features

- Random passwords, passphrases and passwords from your own pattern
- The same password again from a master seed, without storing it
- Password check with rating and suggestions
- Works offline, in German and English

## Installation

Linux and macOS:

```bash
curl -LsSf https://raw.githubusercontent.com/KarnesTH/kdguard/main/install.sh | sh
```

Windows (PowerShell):

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://raw.githubusercontent.com/KarnesTH/kdguard/main/install.ps1 | iex"
```

## Usage

```bash
kdg                # asks for everything
kdg -l 24 -c 3     # 3 passwords with 24 characters
kdg -w 6           # passphrase with 6 words
kdg check          # check a password
```

## Documentation

All commands, options and the security
details: [docs.karnes-development.de](https://docs.karnes-development.de/en/kdguard)

## License

[MIT](LICENSE)