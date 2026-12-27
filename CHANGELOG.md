# Changelog — AgroDeck FS25

Tutte le modifiche rilevanti al progetto sono documentate in questo file.
Il formato è basato su [Keep a Changelog](https://keepachangelog.com/it/1.0.0/) e aderisce a [Semantic Versioning](https://semver.org/lang/it/).

## [Non rilasciato]

### Corretto
- Senza configurazione il programma cercava il gioco nelle cartelle di chi lo ha scritto: ora lo trova sotto Steam e Proton.
- Con Docker la pagina non si apriva: il programma ascoltava solo dentro il contenitore. Ora la porta è aperta soltanto su questo computer.

### Cambiato
- Presentazione, guida per chi contribuisce e pagina sulla sicurezza in inglese, con la schermata vera.

## [1.0.0] - 2026-11-21

### Aggiunto
- **Console Gestione Mod a Due Colonne**: gestione affiancata del set attivo nel gioco e dell'archivio/backup con azioni rapide a 1-click.
- **Hub di Scoperta KingMods (22.645 mod)**: ricerca locale istantanea (1 ms), 6 collezioni tematiche e menu con 102 categorie FS25.
- **Cross-Check Inventario**: etichette di stato in tempo reale (`Nel Gioco`, `In Archivio`, `Nuova`) e pulsante di navigazione diretta `Trova in Archivio 🔍`.
- **Nuovo Drawer Mod Nativo**: dialog HTML5 accessibile (`<dialog id="drawer">`) con gestione del focus e informazioni tecniche dettagliate.
- **Supporto Docker Universale**: `Dockerfile` Alpine e `docker-compose.yml` con comandi dedicati in `Makefile`.
- **Suite di Sicurezza**: 52 test unitari automatizzati contro cancellazioni involontarie o corruzioni di savegame.
- **Brand Identity**: nuovo logo vettoriale SVG, banner ufficiale e nome della piattaforma **AgroDeck FS25**.
