<p align="center">
  <img src="logo.svg" alt="Marketplace" width="128" height="128">
</p>

# Marketplace Shortcut dla Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · Polski · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

Dodaje pozycję **Marketplace** do paska bocznego Home Assistant. Ścieżka wewnątrz Home Assistant (np. `/marketplace/browse`) otwiera tę stronę bezpośrednio w Home Assistant.

## Wymagania

Home Assistant **2026.11** lub nowszy (wersja, w której wprowadzono wbudowany Marketplace).

## Instalacja

### Przez Marketplace (zalecane)

Wbudowany Marketplace zastępuje HACS. Ta integracja jest dodawana jako niestandardowe repozytorium, co wymaga [połączenia GitHuba](https://www.home-assistant.io/integrations/marketplace/#connecting-github) z Marketplace.

[![Otwórz w Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aubierr&repository=ha-marketplace-shortcut&category=integration)

1. Kliknij przycisk powyżej. Albo przejdź do **Ustawienia → Marketplace → Dodaj z linku** (*Add from link*), wpisz `https://github.com/aubierr/ha-marketplace-shortcut` i wybierz **Dodaj** (*Add*).
2. Zainstaluj **Marketplace Shortcut**, a następnie uruchom ponownie Home Assistant.
3. Dodaj integrację:

   [![Dodaj integrację](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=marketplace_shortcut)

### Ręcznie

1. Skopiuj `custom_components/marketplace_shortcut` do folderu `config/custom_components/`.
2. Uruchom ponownie Home Assistant.
3. **Ustawienia → Urządzenia oraz usługi → Dodaj integrację → Marketplace Shortcut**.

## Opcje

- **Tytuł** i **ikona** (domyślnie `mdi:store`) pozycji na pasku bocznym.
- **URL** marketplace.
- **Tryb otwierania** (dla zewnętrznych adresów URL):
  - *iframe*: wyświetlanie wewnątrz Home Assistant (działa tylko, jeśli strona pozwala na osadzanie; strona `http://` jest blokowana, gdy HA działa przez HTTPS).
  - *Nowa karta przeglądarki*: otwiera adres URL w nowej karcie przeglądarki (użyj, jeśli strona nie pozwala na iframe).
- **Tylko dla administratorów**.

Wszystko można później zmienić przyciskiem **Konfiguruj** integracji. Użytkownicy mogą też ukryć pozycję na pasku bocznym w swoim profilu.

## Licencja

MIT, zobacz [LICENSE](LICENSE).

## Tłumaczenia

Ekrany konfiguracji są przetłumaczone na 31 języków: angielski, francuski, niemiecki, hiszpański, włoski, portugalski (PT/BR), niderlandzki, polski, rosyjski, ukraiński, szwedzki, norweski, duński, fiński, czeski, słowacki, węgierski, rumuński, bułgarski, grecki, turecki, hebrajski, arabski, chiński (uproszczony/tradycyjny), japoński, koreański, indonezyjski, wietnamski i kataloński. Brakuje tłumaczenia lub jest błędne? PR-y są mile widziane (`custom_components/marketplace_shortcut/translations/`).
