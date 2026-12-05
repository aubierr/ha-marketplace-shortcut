<p align="center">
  <img src="logo.svg" alt="Marketplace" width="128" height="128">
</p>

# Marketplace Shortcut voor Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · Nederlands · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

Voegt een **Marketplace**-item toe aan de zijbalk van Home Assistant. Een pad binnen Home Assistant (bijv. `/marketplace/browse`) opent die pagina direct in Home Assistant.

## Vereisten

Home Assistant **2026.11** of nieuwer (de versie waarin de ingebouwde Marketplace is geïntroduceerd).

## Installatie

### Via de Marketplace (aanbevolen)

De ingebouwde Marketplace vervangt HACS. Deze integratie wordt toegevoegd als aangepaste repository; daarvoor moet je [GitHub koppelen](https://www.home-assistant.io/integrations/marketplace/#connecting-github) aan de Marketplace.

[![Openen in de Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aubierr&repository=ha-marketplace-shortcut&category=integration)

1. Klik op de knop hierboven. Of ga naar **Instellingen → Marketplace → Toevoegen via link** (*Add from link*), voer `https://github.com/aubierr/ha-marketplace-shortcut` in en kies **Toevoegen** (*Add*).
2. Installeer **Marketplace Shortcut** en herstart Home Assistant.
3. Voeg de integratie toe:

   [![Integratie toevoegen](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=marketplace_shortcut)

### Handmatig

1. Kopieer `custom_components/marketplace_shortcut` naar de map `config/custom_components/`.
2. Herstart Home Assistant.
3. **Instellingen → Apparaten & diensten → Integratie toevoegen → Marketplace Shortcut**.

## Opties

- **Titel** en **pictogram** (standaard `mdi:store`) van het item in de zijbalk.
- **URL** van de marketplace.
- **Openingsmodus** (voor externe URL's):
  - *iframe*: weergegeven binnen Home Assistant (werkt alleen als de site insluiten toestaat; een `http://`-site wordt geblokkeerd wanneer HA via HTTPS draait).
  - *Nieuw browsertabblad*: opent de URL in een nieuw browsertabblad (gebruik dit als de site iframes weigert).
- **Alleen beheerders**.

Alles kan later worden gewijzigd via de knop **Configureren** van de integratie. Gebruikers kunnen het item in de zijbalk ook verbergen in hun profiel.

## Licentie

MIT, zie [LICENSE](LICENSE).

## Vertalingen

De configuratieschermen zijn vertaald in 31 talen: Engels, Frans, Duits, Spaans, Italiaans, Portugees (PT/BR), Nederlands, Pools, Russisch, Oekraïens, Zweeds, Noors, Deens, Fins, Tsjechisch, Slowaaks, Hongaars, Roemeens, Bulgaars, Grieks, Turks, Hebreeuws, Arabisch, Chinees (vereenvoudigd/traditioneel), Japans, Koreaans, Indonesisch, Vietnamees en Catalaans. Ontbrekende of foute vertaling? PR's zijn welkom (`custom_components/marketplace_shortcut/translations/`).
