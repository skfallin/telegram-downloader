<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![Contributori][contributors-shield]][contributors-url]
[![Fork][forks-shield]][forks-url]
[![Stelle][stars-shield]][stars-url]
[![Issue][issues-shield]][issues-url]
[![Licenza MIT][license-shield]][license-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/skfallin/telegram-downloader">
    <img src="assets/logo.png" alt="Logo di Telegram Downloader" width="80" height="80">
  </a>

  <h3 align="center">Telegram Downloader</h3>

  <p align="center">
    Scarica tutti i file di un gruppo o canale Telegram di cui fai parte, usando il tuo account.
    <br />
    <a href="https://github.com/skfallin/telegram-downloader/releases/latest"><strong>Scarica l'ultima versione »</strong></a>
    <br />
    <br />
    <a href="https://github.com/skfallin/telegram-downloader/issues/new?labels=bug">Segnala un bug</a>
    &middot;
    <a href="https://github.com/skfallin/telegram-downloader/issues/new?labels=enhancement">Richiedi una funzione</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Indice</summary>
  <ol>
    <li>
      <a href="#il-progetto">Il progetto</a>
      <ul>
        <li><a href="#tecnologie-usate">Tecnologie usate</a></li>
      </ul>
    </li>
    <li>
      <a href="#per-iniziare">Per iniziare</a>
      <ul>
        <li><a href="#prerequisiti">Prerequisiti</a></li>
        <li><a href="#installazione">Installazione</a></li>
      </ul>
    </li>
    <li><a href="#utilizzo">Utilizzo</a></li>
    <li><a href="#tabella-di-marcia">Tabella di marcia</a></li>
    <li><a href="#come-contribuire">Come contribuire</a></li>
    <li><a href="#licenza">Licenza</a></li>
    <li><a href="#contatti">Contatti</a></li>
    <li><a href="#ringraziamenti">Ringraziamenti</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## Il progetto

[![Scelta dei file di un gruppo][product-screenshot]](https://github.com/skfallin/telegram-downloader)

Telegram Downloader permette di salvare in locale tutti gli allegati di un gruppo o di un canale Telegram a cui hai accesso. La repository include due strumenti che condividono lo stesso obiettivo: un'applicazione desktop scritta in Rust (`gui/`), distribuita come eseguibile pronto all'uso per Windows, macOS e Linux, e uno script Python da riga di comando (`download.py`) per chi preferisce lavorare dal terminale.

L'app desktop non richiede Python né comandi da shell. L'accesso avviene con QR code oppure con numero di telefono e codice di conferma, inclusa la verifica in due passaggi; credenziali e sessione rimangono sempre sul tuo computer. Una volta scelto un gruppo, puoi filtrare i file per categoria (foto, video, audio, documenti) o per nome, selezionare ciò che ti serve e avviare lo scaricamento. I file già salvati sul disco vengono saltati automaticamente, mentre le pause imposte da Telegram (`FLOOD_WAIT`) vengono gestite in autonomia fino alla ripresa.

<p align="right">(<a href="#readme-top">torna su</a>)</p>

### Tecnologie usate

* [![Rust][Rust-badge]][Rust-url]
* [![Rune][Rune-badge]][Rune-url]
* [![grammers][grammers-badge]][grammers-url]
* [![Tokio][Tokio-badge]][Tokio-url]
* [![Python][Python-badge]][Python-url]
* [![Telethon][Telethon-badge]][Telethon-url]

<p align="right">(<a href="#readme-top">torna su</a>)</p>

<!-- GETTING STARTED -->
## Per iniziare

Puoi usare i pacchetti precompilati dell'app desktop, compilare l'applicazione dai sorgenti oppure eseguire lo script Python da terminale.

### Prerequisiti

In tutti i casi servono le credenziali API del tuo account Telegram (`api_id` e `api_hash`), che puoi generare dalla pagina [my.telegram.org/apps](https://my.telegram.org/apps) sotto «API development tools».

Se scarichi l'eseguibile precompilato dell'app desktop non serve installare altro. Se invece vuoi compilare l'app dai sorgenti o usare lo script da terminale, verifica di avere:

* [Rust](https://rustup.rs) (edition 2024) per compilare l'app desktop in `gui/`. Su Linux servono anche le librerie di sviluppo richieste dall'interfaccia grafica:
  ```sh
  sudo apt-get install -y pkg-config libdbus-1-dev libwayland-dev libxkbcommon-dev libgl1-mesa-dev xorg-dev
  ```
* Python 3 con `venv` e `pip` per eseguire `download.py`.

### Installazione

#### App desktop precompilata (Windows, macOS, Linux)

Scarica il file per il tuo sistema dall'ultima versione pubblicata su [Releases](https://github.com/skfallin/telegram-downloader/releases/latest):

| Sistema | File | Come aprirla |
|---|---|---|
| Windows | `telegram-downloader-windows-x64.exe` | Doppio clic. Se compare «Windows ha protetto il PC»: **Ulteriori informazioni → Esegui comunque**. |
| macOS (Apple Silicon e Intel) | `telegram-downloader-macos.zip` | Estrai l'archivio e sposta **Telegram Downloader** in Applicazioni. La prima volta fai tasto destro → **Apri**, perché l'app non è firmata da Apple. |
| Linux | `telegram-downloader-linux-x64.tar.gz` | `tar -xzf telegram-downloader-linux-x64.tar.gz && ./telegram-downloader` |

#### Compilare l'app desktop dai sorgenti

1. Clona la repository:
   ```sh
   git clone https://github.com/skfallin/telegram-downloader.git
   ```
2. Entra nella cartella `gui` e avvia l'app in modalità release:
   ```sh
   cd telegram-downloader/gui
   cargo run --release
   ```
3. Su macOS puoi anche eseguire `./install.sh` dentro `gui/` per compilare l'app e copiarla direttamente in `/Applications` come `Telegram Downloader.app`.

#### Script da terminale (Python)

1. Clona la repository ed entra nella cartella del progetto:
   ```sh
   git clone https://github.com/skfallin/telegram-downloader.git
   cd telegram-downloader
   ```
2. Crea un ambiente virtuale e installa la dipendenza (`telethon`):
   ```sh
   python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
   ```
3. Imposta le credenziali API nelle variabili d'ambiente:
   ```sh
   export TG_API_ID=123456 TG_API_HASH=abcdef...
   ```

<p align="right">(<a href="#readme-top">torna su</a>)</p>

<!-- USAGE EXAMPLES -->
## Utilizzo

| Accesso con QR code | Scaricamento in corso |
|---|---|
| ![Accesso con QR code](assets/screenshot-qr.png) | ![Scaricamento in corso](assets/screenshot-downloading.png) |

### App desktop

1. Inserisci `api_id` e `api_hash`, poi accedi con il QR code (dal telefono: Impostazioni → Dispositivi → Collega dispositivo desktop) oppure con numero di telefono e codice. Se hai attiva la verifica in due passaggi, inserisci la relativa password.
2. Scegli un gruppo o un canale nella colonna di sinistra: l'app legge i messaggi e mostra i file man mano che li trova.
3. Filtra per tipo o per nome, spunta i file che vuoi salvare (oppure usa «Seleziona tutti»), scegli la cartella di destinazione e premi **Scarica**.

I file vengono salvati in `<cartella>/<nome gruppo>/`. Se ripeti l'operazione sullo stesso gruppo, gli elementi già presenti vengono saltati; se Telegram chiede di rallentare (`FLOOD_WAIT`), l'app attende e riprende da sola. Credenziali e sessione sono memorizzate nella cartella `.telegram-downloader` dentro la tua home: per uscire dall'account basta eliminarla. Non condividere questa cartella con nessuno, perché consente l'accesso al tuo account Telegram.

Per generare un'immagine di esempio dell'interfaccia senza aprire la finestra puoi usare il flag `--snap` (l'elenco delle scene è visibile con `--list-scenes`):

```sh
telegram-downloader --snap schermata.png --scene files
```

### Script da terminale (Python)

Elenca i tuoi gruppi e canali con il rispettivo ID numerico:

```sh
python download.py --list
```

Al primo avvio lo script chiede numero di telefono e codice Telegram, poi salva la sessione in `session.session` nella cartella corrente. Non condividere quel file, perché dà accesso al tuo account.

Avvia lo scaricamento indicando l'ID del gruppo (oppure `@username` o un link `t.me/...`) e la cartella di destinazione:

```sh
python download.py -1001234567890 downloads
```

I file vengono salvati in `downloads/` con nome `<id messaggio>_<nome>`. Durante il trasferimento viene usata l'estensione temporanea `.part`, così eventuali interruzioni non lasciano file incompleti; rilanciando lo stesso comando, i file già scaricati vengono saltati.

### Pubblicazione di una release

Per creare una nuova versione dell'app desktop basta pubblicare un tag semantico:

```sh
git tag vX.Y.Z && git push --tags
```

L'automazione in `.github/workflows/release.yml` compila i binari per Windows, macOS (binario universale Apple Silicon + Intel) e Linux e pubblica la release su GitHub.

<p align="right">(<a href="#readme-top">torna su</a>)</p>

<!-- ROADMAP -->
## Tabella di marcia

- [x] App desktop multipiattaforma in Rust (Windows, macOS, Linux)
- [x] Accesso tramite QR code, numero + codice e verifica in due passaggi
- [x] Filtri per tipo di media e nome file, ripresa automatica e gestione `FLOOD_WAIT`
- [x] Script Python da riga di comando (`download.py`)
- [x] Compilazione e rilascio automatico tramite GitHub Actions

Consulta le [issue aperte](https://github.com/skfallin/telegram-downloader/issues) per le funzioni proposte e i problemi noti.

<p align="right">(<a href="#readme-top">torna su</a>)</p>

<!-- CONTRIBUTING -->
## Come contribuire

Segnalazioni di bug, proposte di miglioramenti e pull request sono sempre benvenute. Se hai un'idea, apri una issue con l'etichetta `enhancement` oppure prepara direttamente una modifica seguendo questi passaggi:

1. Fai il fork del progetto
2. Crea un branch per la modifica (`git checkout -b feature/nuova-funzione`)
3. Esegui il commit (`git commit -m 'Aggiungi nuova funzione'`)
4. Carica il branch (`git push origin feature/nuova-funzione`)
5. Apri una pull request

<p align="right">(<a href="#readme-top">torna su</a>)</p>

### Contributori principali

<a href="https://github.com/skfallin/telegram-downloader/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=skfallin/telegram-downloader" alt="Contributori di Telegram Downloader" />
</a>

<!-- LICENSE -->
## Licenza

Distribuito con licenza MIT. Consulta il file [`LICENSE`](LICENSE) per il testo completo.

Questo progetto non è un prodotto ufficiale di Telegram. Scarica solo contenuti che hai il diritto di salvare.

<p align="right">(<a href="#readme-top">torna su</a>)</p>

<!-- CONTACT -->
## Contatti

* GitHub: [skfallin](https://github.com/skfallin)
* Sito personale: [torinz.it](https://torinz.it)
* Link al progetto: [https://github.com/skfallin/telegram-downloader](https://github.com/skfallin/telegram-downloader)

<p align="right">(<a href="#readme-top">torna su</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Ringraziamenti

* [Rune](https://github.com/anomalyco/rune) per l'interfaccia grafica, nello stile «poster» di [Spotseek](https://github.com/lopezlav/spotseek)
* [grammers](https://codeberg.org/Lonami/grammers) per l'implementazione del protocollo Telegram nell'app desktop
* [Telethon](https://github.com/LonamiWebs/Telethon) per il client Telegram usato nello script Python
* Caratteri [Anton](gui/assets/Anton-LICENSE.txt) e [IBM Plex Mono](gui/assets/IBMPlexMono-LICENSE.txt), distribuiti sotto licenza SIL Open Font

<p align="right">(<a href="#readme-top">torna su</a>)</p>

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
