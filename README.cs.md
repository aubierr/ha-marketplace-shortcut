<p align="center">
  <img src="logo.svg" alt="Marketplace" width="128" height="128">
</p>

# Marketplace Shortcut pro Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · Čeština · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

Přidá položku **Marketplace** do postranního panelu Home Assistant. Cesta uvnitř Home Assistant (např. `/marketplace/browse`) otevře danou stránku přímo v Home Assistant.

## Požadavky

Home Assistant **2026.11** nebo novější (verze, která přinesla vestavěný Marketplace).

## Instalace

### Přes Marketplace (doporučeno)

Vestavěný Marketplace nahrazuje HACS. Tato integrace se přidává jako vlastní repozitář, což vyžaduje [propojit GitHub](https://www.home-assistant.io/integrations/marketplace/#connecting-github) s Marketplace.

[![Otevřít v Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aubierr&repository=ha-marketplace-shortcut&category=integration)

1. Klikněte na tlačítko výše. Nebo přejděte do **Nastavení → Marketplace → Přidat z odkazu** (*Add from link*), zadejte `https://github.com/aubierr/ha-marketplace-shortcut` a zvolte **Přidat** (*Add*).
2. Nainstalujte **Marketplace Shortcut** a restartujte Home Assistant.
3. Přidejte integraci:

   [![Přidat integraci](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=marketplace_shortcut)

### Ručně

1. Zkopírujte `custom_components/marketplace_shortcut` do složky `config/custom_components/`.
2. Restartujte Home Assistant.
3. **Nastavení → Zařízení a služby → Přidat integraci → Marketplace Shortcut**.

## Možnosti

- **Název** a **ikona** (výchozí `mdi:store`) položky v postranním panelu.
- **URL** marketplace.
- **Režim otevření** (pro externí URL):
  - *iframe*: zobrazení uvnitř Home Assistant (funguje jen tehdy, když web povoluje vložení; web na `http://` je zablokován, pokud HA běží přes HTTPS).
  - *Nová karta prohlížeče*: otevře URL v nové kartě prohlížeče (použijte, pokud web odmítá iframe).
- **Pouze pro správce**.

Vše lze později změnit tlačítkem **Konfigurovat** u integrace. Uživatelé si také mohou položku postranního panelu skrýt ve svém profilu.

## Licence

MIT, viz [LICENSE](LICENSE).

## Překlady

Konfigurační obrazovky jsou přeloženy do 31 jazyků: angličtina, francouzština, němčina, španělština, italština, portugalština (PT/BR), nizozemština, polština, ruština, ukrajinština, švédština, norština, dánština, finština, čeština, slovenština, maďarština, rumunština, bulharština, řečtina, turečtina, hebrejština, arabština, čínština (zjednodušená/tradiční), japonština, korejština, indonéština, vietnamština a katalánština. Chybí překlad nebo je chybný? PR jsou vítány (`custom_components/marketplace_shortcut/translations/`).
