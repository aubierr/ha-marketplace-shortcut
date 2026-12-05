<p align="center">
  <img src="logo.svg" alt="Marketplace" width="128" height="128">
</p>

# Marketplace Shortcut til Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · Dansk · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

Tilføjer et **Marketplace**-punkt i Home Assistants sidepanel. En sti i Home Assistant (f.eks. `/marketplace/browse`) åbner siden direkte i Home Assistant.

## Krav

Home Assistant **2026.11** eller nyere (den version, der introducerede den indbyggede Marketplace).

## Installation

### Via Marketplace (anbefalet)

Den indbyggede Marketplace erstatter HACS. Integrationen tilføjes som et brugerdefineret repository, hvilket kræver, at du [forbinder GitHub](https://www.home-assistant.io/integrations/marketplace/#connecting-github) med Marketplace.

[![Åbn i Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aubierr&repository=ha-marketplace-shortcut&category=integration)

1. Klik på knappen ovenfor. Eller gå til **Indstillinger → Marketplace → Tilføj fra link** (*Add from link*), indtast `https://github.com/aubierr/ha-marketplace-shortcut` og vælg **Tilføj** (*Add*).
2. Installer **Marketplace Shortcut**, og genstart derefter Home Assistant.
3. Tilføj integrationen:

   [![Tilføj integration](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=marketplace_shortcut)

### Manuelt

1. Kopiér `custom_components/marketplace_shortcut` til mappen `config/custom_components/`.
2. Genstart Home Assistant.
3. **Indstillinger → Enheder og tjenester → Tilføj integration → Marketplace Shortcut**.

## Indstillinger

- **Titel** og **ikon** (`mdi:store` som standard) for punktet i sidepanelet.
- **URL** til marketplace.
- **Åbningstilstand** (for eksterne URL'er):
  - *iframe*: vises inde i Home Assistant (virker kun, hvis webstedet tillader indlejring; et `http://`-websted blokeres, når HA kører over HTTPS).
  - *Ny browserfane*: åbner URL'en i en ny browserfane (brug den, hvis webstedet afviser iframes).
- **Kun administratorer**.

Alt kan ændres senere med integrationens knap **Konfigurer**. Brugere kan også skjule punktet i sidepanelet i deres profil.

## Licens

MIT, se [LICENSE](LICENSE).

## Oversættelser

Konfigurationsskærmene er oversat til 31 sprog: engelsk, fransk, tysk, spansk, italiensk, portugisisk (PT/BR), nederlandsk, polsk, russisk, ukrainsk, svensk, norsk, dansk, finsk, tjekkisk, slovakisk, ungarsk, rumænsk, bulgarsk, græsk, tyrkisk, hebraisk, arabisk, kinesisk (forenklet/traditionelt), japansk, koreansk, indonesisk, vietnamesisk og catalansk. Mangler en oversættelse, eller er den forkert? PR'er er velkomne (`custom_components/marketplace_shortcut/translations/`).
