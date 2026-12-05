<p align="center">
  <img src="logo.svg" alt="Marketplace" width="128" height="128">
</p>

# Marketplace Shortcut per Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · Italiano · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

Aggiunge una voce **Marketplace** alla barra laterale di Home Assistant. Un percorso interno a Home Assistant (es. `/marketplace/browse`) apre la pagina direttamente in Home Assistant.

## Requisiti

Home Assistant **2026.11** o successivo (la versione che ha introdotto il Marketplace integrato).

## Installazione

### Tramite il Marketplace (consigliato)

Il Marketplace integrato sostituisce HACS. Questa integrazione si aggiunge come repository personalizzato, il che richiede di [collegare GitHub](https://www.home-assistant.io/integrations/marketplace/#connecting-github) al Marketplace.

[![Apri nel Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aubierr&repository=ha-marketplace-shortcut&category=integration)

1. Fai clic sul pulsante qui sopra. Oppure vai in **Impostazioni → Marketplace → Aggiungi da link** (*Add from link*), inserisci `https://github.com/aubierr/ha-marketplace-shortcut` e seleziona **Aggiungi** (*Add*).
2. Installa **Marketplace Shortcut**, poi riavvia Home Assistant.
3. Aggiungi l'integrazione:

   [![Aggiungi integrazione](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=marketplace_shortcut)

### Manualmente

1. Copia `custom_components/marketplace_shortcut` nella cartella `config/custom_components/`.
2. Riavvia Home Assistant.
3. **Impostazioni → Dispositivi e servizi → Aggiungi integrazione → Marketplace Shortcut**.

## Opzioni

- **Titolo** e **icona** (`mdi:store` per impostazione predefinita) della voce nella barra laterale.
- **URL** del marketplace.
- **Modalità di apertura** (per URL esterni):
  - *iframe*: mostrato all'interno di Home Assistant (funziona solo se il sito consente l'incorporamento; un sito `http://` viene bloccato quando HA è in HTTPS).
  - *Nuova scheda del browser*: apre l'URL in una nuova scheda del browser (da usare se il sito rifiuta gli iframe).
- **Solo amministratori**.

Tutto può essere modificato in seguito con il pulsante **Configura** dell'integrazione. Gli utenti possono anche nascondere la voce della barra laterale nel proprio profilo.

## Licenza

MIT, vedi [LICENSE](LICENSE).

## Traduzioni

Le schermate di configurazione sono tradotte in 31 lingue: inglese, francese, tedesco, spagnolo, italiano, portoghese (PT/BR), olandese, polacco, russo, ucraino, svedese, norvegese, danese, finlandese, ceco, slovacco, ungherese, rumeno, bulgaro, greco, turco, ebraico, arabo, cinese (semplificato/tradizionale), giapponese, coreano, indonesiano, vietnamita e catalano. Traduzione mancante o errata? Le PR sono benvenute (`custom_components/marketplace_shortcut/translations/`).
