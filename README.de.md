<p align="center">
  <img src="logo.svg" alt="Marketplace" width="128" height="128">
</p>

# Marketplace Shortcut für Home Assistant

[English](README.md) · [Français](README.fr.md) · Deutsch · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

Fügt der Seitenleiste von Home Assistant einen **Marketplace**-Eintrag hinzu. Ein Pfad innerhalb von Home Assistant (z. B. `/marketplace/browse`) öffnet die Seite direkt in Home Assistant.

## Voraussetzungen

Home Assistant **2026.11** oder neuer (die Version, mit der der integrierte Marketplace eingeführt wurde).

## Installation

### Über den Marketplace (empfohlen)

Der integrierte Marketplace ersetzt HACS. Diese Integration wird als benutzerdefiniertes Repository hinzugefügt; dafür muss [GitHub mit dem Marketplace verbunden](https://www.home-assistant.io/integrations/marketplace/#connecting-github) sein.

[![Im Marketplace öffnen](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aubierr&repository=ha-marketplace-shortcut&category=integration)

1. Auf die Schaltfläche oben klicken. Oder **Einstellungen → Marketplace → Über Link hinzufügen** (*Add from link*) öffnen, `https://github.com/aubierr/ha-marketplace-shortcut` eingeben und mit **Hinzufügen** (*Add*) bestätigen.
2. **Marketplace Shortcut** installieren und Home Assistant neu starten.
3. Die Integration hinzufügen:

   [![Integration hinzufügen](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=marketplace_shortcut)

### Manuell

1. `custom_components/marketplace_shortcut` in den Ordner `config/custom_components/` kopieren.
2. Home Assistant neu starten.
3. **Einstellungen → Geräte & Dienste → Integration hinzufügen → Marketplace Shortcut**.

## Optionen

- **Titel** und **Symbol** (standardmäßig `mdi:store`) des Eintrags in der Seitenleiste.
- **URL** des Marketplace.
- **Öffnungsmodus** (für externe URLs):
  - *iframe*: Anzeige innerhalb von Home Assistant (funktioniert nur, wenn die Website das Einbetten erlaubt; eine `http://`-Website wird blockiert, wenn HA über HTTPS läuft).
  - *Neuer Browser-Tab*: öffnet die URL in einem neuen Browser-Tab (verwenden, wenn die Website iframes ablehnt).
- **Nur für Administratoren**.

Alles lässt sich später über die Schaltfläche **Konfigurieren** der Integration ändern. Benutzer können den Eintrag in der Seitenleiste außerdem in ihrem Profil ausblenden.

## Lizenz

MIT, siehe [LICENSE](LICENSE).

## Übersetzungen

Die Konfigurationsdialoge sind in 31 Sprachen übersetzt: Englisch, Französisch, Deutsch, Spanisch, Italienisch, Portugiesisch (PT/BR), Niederländisch, Polnisch, Russisch, Ukrainisch, Schwedisch, Norwegisch, Dänisch, Finnisch, Tschechisch, Slowakisch, Ungarisch, Rumänisch, Bulgarisch, Griechisch, Türkisch, Hebräisch, Arabisch, Chinesisch (vereinfacht/traditionell), Japanisch, Koreanisch, Indonesisch, Vietnamesisch und Katalanisch. Fehlende oder falsche Übersetzung? PRs sind willkommen (`custom_components/marketplace_shortcut/translations/`).
