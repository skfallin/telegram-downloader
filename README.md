<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/skfallin/telegram-downloader">
    <img src="assets/logo.png" alt="Telegram Downloader Logo" width="80" height="80">
  </a>

  <h3 align="center">Telegram Downloader</h3>

  <p align="center">
    Download all files from a Telegram group or channel you belong to, using your own account.
    <br />
    <a href="https://github.com/skfallin/telegram-downloader/releases/latest"><strong>Download the latest release »</strong></a>
    <br />
    <br />
    <a href="https://github.com/skfallin/telegram-downloader/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/skfallin/telegram-downloader/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

[![Selecting files from a group][product-screenshot]](https://github.com/skfallin/telegram-downloader)

Telegram Downloader lets you save locally all attachments from a Telegram group or channel you have access to. The repository includes two tools that share the same goal: a desktop application written in Rust (`gui/`), distributed as a ready-to-use executable for Windows, macOS, and Linux, and a Python command-line script (`download.py`) for those who prefer working from the terminal.

The desktop app does not require Python or shell commands. You can sign in with a QR code or with a phone number and confirmation code, including two-step verification; credentials and session data always stay on your computer. Once you choose a group, you can filter files by category (photos, videos, audio, documents) or by name, select what you need, and start downloading. Files already saved on disk are skipped automatically, while pauses enforced by Telegram (`FLOOD_WAIT`) are handled automatically until resuming.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

* [![Rust][Rust-badge]][Rust-url]
* [![Rune][Rune-badge]][Rune-url]
* [![grammers][grammers-badge]][grammers-url]
* [![Tokio][Tokio-badge]][Tokio-url]
* [![Python][Python-badge]][Python-url]
* [![Telethon][Telethon-badge]][Telethon-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

You can use the prebuilt desktop app packages, build the application from source, or run the Python script from the terminal.

### Prerequisites

In all cases you need your Telegram account API credentials (`api_id` and `api_hash`), which you can generate from [my.telegram.org/apps](https://my.telegram.org/apps) under "API development tools".

If you download the prebuilt desktop executable, nothing else needs to be installed. If instead you want to build the app from source or use the terminal script, make sure you have:

* [Rust](https://rustup.rs) (edition 2024) to build the desktop app in `gui/`. On Linux you also need the development libraries required by the GUI:
  ```sh
  sudo apt-get install -y pkg-config libdbus-1-dev libwayland-dev libxkbcommon-dev libgl1-mesa-dev xorg-dev
  ```
* Python 3 with `venv` and `pip` to run `download.py`.

### Installation

#### Prebuilt Desktop App (Windows, macOS, Linux)

Download the file for your operating system from the latest release on [Releases](https://github.com/skfallin/telegram-downloader/releases/latest):

| System | File | How to open |
|---|---|---|
| Windows | `telegram-downloader-windows-x64.exe` | Double-click. If "Windows protected your PC" appears: **More info → Run anyway**. |
| macOS (Apple Silicon and Intel) | `telegram-downloader-macos.zip` | Extract the archive and move **Telegram Downloader** into Applications. On first launch, right-click → **Open**, because the app is not signed by Apple. |
| Linux | `telegram-downloader-linux-x64.tar.gz` | `tar -xzf telegram-downloader-linux-x64.tar.gz && ./telegram-downloader` |

#### Building the Desktop App from Source

1. Clone the repository:
   ```sh
   git clone https://github.com/skfallin/telegram-downloader.git
   ```
2. Enter the `gui` folder and run the app in release mode:
   ```sh
   cd telegram-downloader/gui
   cargo run --release
   ```
3. On macOS you can also run `./install.sh` inside `gui/` to build the app and copy it directly into `/Applications` as `Telegram Downloader.app`.

#### Terminal Script (Python)

1. Clone the repository and enter the project folder:
   ```sh
   git clone https://github.com/skfallin/telegram-downloader.git
   cd telegram-downloader
   ```
2. Create a virtual environment and install the dependency (`telethon`):
   ```sh
   python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
   ```
3. Set your API credentials in environment variables:
   ```sh
   export TG_API_ID=123456 TG_API_HASH=abcdef...
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE EXAMPLES -->
## Usage

| QR code sign-in | Download in progress |
|---|---|
| ![QR code sign-in](assets/screenshot-qr.png) | ![Download in progress](assets/screenshot-downloading.png) |

### Desktop App

1. Enter `api_id` and `api_hash`, then sign in with the QR code (on your phone: Settings → Devices → Link Desktop Device) or with your phone number and code. If you have two-step verification enabled, enter your password.
2. Choose a group or channel in the left column: the app reads the messages and lists files as it finds them.
3. Filter by type or name, check the files you want to save (or use "Seleziona tutti" / Select all), pick the destination folder, and click **"Scarica"** (Download).

Files are saved under `<folder>/<group name>/`. If you repeat the operation on the same group, items already present are skipped; if Telegram asks to slow down (`FLOOD_WAIT`), the app waits and resumes automatically. Credentials and session data are stored in the `.telegram-downloader` folder inside your home directory: to sign out, simply delete it. Do not share this folder with anyone, as it grants access to your Telegram account.

To generate a sample screenshot of the interface without opening the window, you can use the `--snap` flag (the list of scenes is available with `--list-scenes`):

```sh
telegram-downloader --snap screenshot.png --scene files
```

### Terminal Script (Python)

List your groups and channels along with their numeric IDs:

```sh
python download.py --list
```

On the first run, the script asks for your phone number and Telegram code, then saves the session to `session.session` in the current directory. Do not share that file, as it grants access to your account.

Start the download by specifying the group ID (or `@username` or a `t.me/...` link) and the destination folder:

```sh
python download.py -1001234567890 downloads
```

Files are saved in `downloads/` as `<message id>_<name>`. During transfer, a temporary `.part` extension is used so interruptions do not leave incomplete files behind; rerunning the same command skips files that have already been downloaded.

### Publishing a Release

To create a new release of the desktop app, push a semantic version tag:

```sh
git tag vX.Y.Z && git push --tags
```

The workflow in `.github/workflows/release.yml` builds binaries for Windows, macOS (universal Apple Silicon + Intel binary), and Linux, and publishes the release on GitHub.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [x] Cross-platform desktop app in Rust (Windows, macOS, Linux)
- [x] Sign-in via QR code, phone number + code, and two-step verification
- [x] Filters by media type and file name, automatic resume, and `FLOOD_WAIT` handling
- [x] Python command-line script (`download.py`)
- [x] Automated builds and releases via GitHub Actions

See the [open issues](https://github.com/skfallin/telegram-downloader/issues) for proposed features and known issues.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

Bug reports, improvement proposals, and pull requests are always welcome. If you have an idea, open an issue with the `enhancement` label or prepare a change directly by following these steps:

1. Fork the project
2. Create a branch for your change (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -m 'Add new feature'`)
4. Push the branch (`git push origin feature/new-feature`)
5. Open a pull request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Top contributors

<a href="https://github.com/skfallin/telegram-downloader/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=skfallin/telegram-downloader" alt="Telegram Downloader Contributors" />
</a>

<!-- LICENSE -->
## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for the full text.

This project is not an official Telegram product. Only download content that you have the right to save.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

* GitHub: [skfallin](https://github.com/skfallin)
* Personal website: [torinz.it](https://torinz.it)
* Project link: [https://github.com/skfallin/telegram-downloader](https://github.com/skfallin/telegram-downloader)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [Rune](https://github.com/anomalyco/rune) for the GUI, in the "poster" style of [Spotseek](https://github.com/lopezlav/spotseek)
* [grammers](https://codeberg.org/Lonami/grammers) for the Telegram protocol implementation in the desktop app
* [Telethon](https://github.com/LonamiWebs/Telethon) for the Telegram client used in the Python script
* [Anton](gui/assets/Anton-LICENSE.txt) and [IBM Plex Mono](gui/assets/IBMPlexMono-LICENSE.txt) fonts, distributed under the SIL Open Font License

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/skfallin/telegram-downloader.svg?style=for-the-badge
[contributors-url]: https://github.com/skfallin/telegram-downloader/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/skfallin/telegram-downloader.svg?style=for-the-badge
[forks-url]: https://github.com/skfallin/telegram-downloader/network/members
[stars-shield]: https://img.shields.io/github/stars/skfallin/telegram-downloader.svg?style=for-the-badge
[stars-url]: https://github.com/skfallin/telegram-downloader/stargazers
[issues-shield]: https://img.shields.io/github/issues/skfallin/telegram-downloader.svg?style=for-the-badge
[issues-url]: https://github.com/skfallin/telegram-downloader/issues
[license-shield]: https://img.shields.io/github/license/skfallin/telegram-downloader.svg?style=for-the-badge
[license-url]: https://github.com/skfallin/telegram-downloader/blob/main/LICENSE
[product-screenshot]: assets/screenshot-files.png
[Rust-badge]: https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white
[Rust-url]: https://www.rust-lang.org/
[Rune-badge]: https://img.shields.io/badge/Rune-1E1E2E?style=for-the-badge&logo=rust&logoColor=white
[Rune-url]: https://github.com/anomalyco/rune
[grammers-badge]: https://img.shields.io/badge/grammers-26A5E4?style=for-the-badge&logo=telegram&logoColor=white
[grammers-url]: https://codeberg.org/Lonami/grammers
[Tokio-badge]: https://img.shields.io/badge/Tokio-000000?style=for-the-badge&logo=rust&logoColor=white
[Tokio-url]: https://tokio.rs/
[Python-badge]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/
[Telethon-badge]: https://img.shields.io/badge/Telethon-26A5E4?style=for-the-badge&logo=telegram&logoColor=white
[Telethon-url]: https://github.com/LonamiWebs/Telethon
