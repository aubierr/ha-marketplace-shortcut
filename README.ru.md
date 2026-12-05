<p align="center">
  <img src="logo.svg" alt="Marketplace" width="128" height="128">
</p>

# Marketplace Shortcut для Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · Русский · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

Добавляет пункт **Marketplace** в боковую панель Home Assistant. Путь внутри Home Assistant (например, `/marketplace/browse`) открывает эту страницу прямо в Home Assistant.

## Требования

Home Assistant **2026.11** или новее (версия, в которой появился встроенный Marketplace).

## Установка

### Через Marketplace (рекомендуется)

Встроенный Marketplace заменяет HACS. Эта интеграция добавляется как пользовательский репозиторий, для чего нужно [подключить GitHub](https://www.home-assistant.io/integrations/marketplace/#connecting-github) к Marketplace.

[![Открыть в Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aubierr&repository=ha-marketplace-shortcut&category=integration)

1. Нажмите кнопку выше. Или перейдите в **Настройки → Marketplace → Добавить по ссылке** (*Add from link*), введите `https://github.com/aubierr/ha-marketplace-shortcut` и выберите **Добавить** (*Add*).
2. Установите **Marketplace Shortcut**, затем перезапустите Home Assistant.
3. Добавьте интеграцию:

   [![Добавить интеграцию](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=marketplace_shortcut)

### Вручную

1. Скопируйте `custom_components/marketplace_shortcut` в папку `config/custom_components/`.
2. Перезапустите Home Assistant.
3. **Настройки → Устройства и службы → Добавить интеграцию → Marketplace Shortcut**.

## Параметры

- **Название** и **значок** (по умолчанию `mdi:store`) пункта в боковой панели.
- **URL** маркетплейса.
- **Способ открытия** (для внешних URL):
  - *iframe*: отображается внутри Home Assistant (работает, только если сайт разрешает встраивание; сайт по `http://` блокируется, когда HA работает по HTTPS).
  - *Новая вкладка браузера*: открывает URL в новой вкладке браузера (используйте, если сайт запрещает iframe).
- **Только для администраторов**.

Всё можно изменить позже кнопкой **Настроить** интеграции. Пользователи также могут скрыть пункт боковой панели в своём профиле.

## Лицензия

MIT, см. [LICENSE](LICENSE).

## Переводы

Экраны настройки переведены на 31 язык: английский, французский, немецкий, испанский, итальянский, португальский (PT/BR), нидерландский, польский, русский, украинский, шведский, норвежский, датский, финский, чешский, словацкий, венгерский, румынский, болгарский, греческий, турецкий, иврит, арабский, китайский (упрощённый/традиционный), японский, корейский, индонезийский, вьетнамский и каталанский. Перевода нет или он неверен? PR приветствуются (`custom_components/marketplace_shortcut/translations/`).
