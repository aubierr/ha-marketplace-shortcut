<p align="center">
  <img src="logo.svg" alt="Marketplace" width="128" height="128">
</p>

# Marketplace Shortcut for Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · Norsk · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

Legger til en **Marketplace**-oppføring i sidefeltet i Home Assistant. En sti i Home Assistant (f.eks. `/marketplace/browse`) åpner siden direkte i Home Assistant.

## Krav

Home Assistant **2026.11** eller nyere (versjonen som introduserte den innebygde Marketplace).

## Installasjon

### Via Marketplace (anbefalt)

Den innebygde Marketplace erstatter HACS. Integrasjonen legges til som et egendefinert repository, noe som krever at du [kobler GitHub](https://www.home-assistant.io/integrations/marketplace/#connecting-github) til Marketplace.

[![Åpne i Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aubierr&repository=ha-marketplace-shortcut&category=integration)

1. Klikk på knappen over. Eller gå til **Innstillinger → Marketplace → Legg til fra lenke** (*Add from link*), skriv inn `https://github.com/aubierr/ha-marketplace-shortcut` og velg **Legg til** (*Add*).
2. Installer **Marketplace Shortcut**, og start deretter Home Assistant på nytt.
3. Legg til integrasjonen:

   [![Legg til integrasjon](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=marketplace_shortcut)

### Manuelt

1. Kopier `custom_components/marketplace_shortcut` til mappen `config/custom_components/`.
2. Start Home Assistant på nytt.
3. **Innstillinger → Enheter og tjenester → Legg til integrasjon → Marketplace Shortcut**.

## Alternativer

- **Tittel** og **ikon** (`mdi:store` som standard) for oppføringen i sidefeltet.
- **URL** til marketplace.
- **Åpningsmodus** (for eksterne URL-er):
  - *iframe*: vises inne i Home Assistant (fungerer bare hvis nettstedet tillater innebygging; et `http://`-nettsted blokkeres når HA kjører over HTTPS).
  - *Ny nettleserfane*: åpner URL-en i en ny nettleserfane (bruk den hvis nettstedet avviser iframes).
- **Kun administratorer**.

Alt kan endres senere med integrasjonens **Konfigurer**-knapp. Brukere kan også skjule oppføringen i sidefeltet i profilen sin.

## Lisens

MIT, se [LICENSE](LICENSE).

## Oversettelser

Konfigurasjonsskjermene er oversatt til 31 språk: engelsk, fransk, tysk, spansk, italiensk, portugisisk (PT/BR), nederlandsk, polsk, russisk, ukrainsk, svensk, norsk, dansk, finsk, tsjekkisk, slovakisk, ungarsk, rumensk, bulgarsk, gresk, tyrkisk, hebraisk, arabisk, kinesisk (forenklet/tradisjonell), japansk, koreansk, indonesisk, vietnamesisk og katalansk. Mangler en oversettelse, eller er den feil? PR-er er velkomne (`custom_components/marketplace_shortcut/translations/`).
