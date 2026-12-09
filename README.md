# CronosMC X AnimalMC

Plugin Paper 1.21.11 — Java 21 — Maven.

## Funzioni
- Oggetto spada: se resta nella mano principale per 5 secondi, assegna l'armatura completa in ferro.
- Lana speciale: piazzabile solo nelle regioni WorldGuard elencate in `pvp-regions`.
- Polvere di Blaze: apre il menu colori.
- Colorante: nasconde/mostra gli altri giocatori con tasto destro.
- Messaggio di benvenuto e oggetti Hub al login.
- Nomi SMALL CAPS e gradienti arancione/verde.

## WorldGuard e messaggi
Il plugin non disattiva WorldGuard globalmente e non mostra messaggi propri quando la lana viene usata fuori dalle regioni PvP autorizzate: l'azione viene semplicemente annullata. Dentro le regioni autorizzate, il plugin verifica anche i flag BUILD e BLOCK_PLACE di WorldGuard. Se negati, annulla il piazzamento senza mostrare il messaggio standard di region. Per consentire il piazzamento, configura i flag della regione PvP in WorldGuard (ad esempio `block-place allow` se appropriato).

## Installazione
1. Installa Paper 1.21.11 e Java 21.
2. Installa WorldGuard se vuoi il controllo delle regioni.
3. Compila con `mvn clean package`.
4. Copia `target/cronosmc-x-animalmc-1.0.0.jar` nella cartella `plugins`.
5. Avvia il server e modifica `plugins/CronosMCXAnimalMC/config.yml`.
6. Riavvia il server.

Non ci sono comandi aggiunti dal plugin.
