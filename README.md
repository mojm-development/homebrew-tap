# homebrew-tap

Homebrew-Tap von mojm-development.

## Autoreverse Server

Menüleisten-App für den Mac, die den Autoreverse-Medienserver (Hörbücher, Musik, Podcasts) als
Hintergrunddienst betreibt.

```sh
brew install --cask mojm-development/tap/autoreverse-server
```

Voraussetzung: macOS 14 (Sonoma) oder neuer. `ffmpeg` installiert Homebrew mit.

**Nicht notarisiert.** Die App ist mit einer Developer ID signiert, aber nicht von Apple
notarisiert. Der Cask entfernt deshalb nach der Installation selbst die Quarantäne-Markierung:

```sh
xattr -dr com.apple.quarantine "/Applications/Autoreverse Server.app"
```

Wer die ZIP-Datei von Hand aus den Releases lädt, führt diese Zeile einmal selbst aus.

**Deinstallieren.** `brew uninstall --cask autoreverse-server` beendet App und Dienst. Die Daten
in `~/Library/Application Support/Autoreverse` bleiben stehen, auch bei `--zap`; wer sie nicht mehr
braucht, löscht sie von Hand.

Der Quelltext des Servers liegt in einem privaten Repository, die Releases hier sind öffentlich.
