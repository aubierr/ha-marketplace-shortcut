<p align="center">
  <img src="logo.svg" alt="Marketplace" width="128" height="128">
</p>

# Marketplace Shortcut för Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · Svenska · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

Lägger till en **Marketplace**-post i Home Assistants sidofält. En sökväg inom Home Assistant (t.ex. `/marketplace/browse`) öppnar sidan direkt i Home Assistant.

## Krav

Home Assistant **2026.11** eller senare (versionen som introducerade den inbyggda Marketplace).

## Installation

### Via Marketplace (rekommenderas)

Den inbyggda Marketplace ersätter HACS. Integrationen läggs till som ett anpassat repository, vilket kräver att du [ansluter GitHub](https://www.home-assistant.io/integrations/marketplace/#connecting-github) till Marketplace.

[![Öppna i Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aubierr&repository=ha-marketplace-shortcut&category=integration)

1. Klicka på knappen ovan. Eller gå till **Inställningar → Marketplace → Lägg till från länk** (*Add from link*), ange `https://github.com/aubierr/ha-marketplace-shortcut` och välj **Lägg till** (*Add*).
2. Installera **Marketplace Shortcut** och starta sedan om Home Assistant.
3. Lägg till integrationen:

   [![Lägg till integration](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=marketplace_shortcut)

### Manuellt

1. Kopiera `custom_components/marketplace_shortcut` till mappen `config/custom_components/`.
2. Starta om Home Assistant.
3. **Inställningar → Enheter och tjänster → Lägg till integration → Marketplace Shortcut**.

## Alternativ

- **Rubrik** och **ikon** (`mdi:store` som standard) för posten i sidofältet.
- **URL** till marketplace.
- **Öppningsläge** (för externa URL:er):
  - *iframe*: visas inuti Home Assistant (fungerar bara om webbplatsen tillåter inbäddning; en `http://`-webbplats blockeras när HA körs över HTTPS).
  - *Ny webbläsarflik*: öppnar URL:en i en ny webbläsarflik (använd det om webbplatsen nekar iframes).
- **Endast administratörer**.

Allt kan ändras senare med integrationens knapp **Konfigurera**. Användare kan också dölja posten i sidofältet i sin profil.

## Licens

MIT, se [LICENSE](LICENSE).

## Översättningar

Konfigurationsskärmarna är översatta till 31 språk: engelska, franska, tyska, spanska, italienska, portugisiska (PT/BR), nederländska, polska, ryska, ukrainska, svenska, norska, danska, finska, tjeckiska, slovakiska, ungerska, rumänska, bulgariska, grekiska, turkiska, hebreiska, arabiska, kinesiska (förenklad/traditionell), japanska, koreanska, indonesiska, vietnamesiska och katalanska. Saknas en översättning eller är den fel? PR:er är välkomna (`custom_components/marketplace_shortcut/translations/`).
