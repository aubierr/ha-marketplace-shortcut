<p align="center">
  <img src="logo.svg" alt="Marketplace" width="128" height="128">
</p>

# Marketplace Shortcut для Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · Українська · [简体中文](README.zh-Hans.md)

Додає пункт **Marketplace** до бічної панелі Home Assistant. Шлях усередині Home Assistant (наприклад, `/marketplace/browse`) відкриває цю сторінку безпосередньо в Home Assistant.

## Вимоги

Home Assistant **2026.11** або новіший (версія, у якій з'явився вбудований Marketplace).

## Встановлення

### Через Marketplace (рекомендовано)

Вбудований Marketplace замінює HACS. Ця інтеграція додається як користувацький репозиторій, для чого потрібно [підключити GitHub](https://www.home-assistant.io/integrations/marketplace/#connecting-github) до Marketplace.

[![Відкрити в Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aubierr&repository=ha-marketplace-shortcut&category=integration)

1. Натисніть кнопку вище. Або перейдіть до **Налаштування → Marketplace → Додати за посиланням** (*Add from link*), введіть `https://github.com/aubierr/ha-marketplace-shortcut` і виберіть **Додати** (*Add*).
2. Встановіть **Marketplace Shortcut**, потім перезапустіть Home Assistant.
3. Додайте інтеграцію:

   [![Додати інтеграцію](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=marketplace_shortcut)

### Вручну

1. Скопіюйте `custom_components/marketplace_shortcut` до папки `config/custom_components/`.
2. Перезапустіть Home Assistant.
3. **Налаштування → Пристрої та служби → Додати інтеграцію → Marketplace Shortcut**.

## Параметри

- **Назва** і **значок** (за замовчуванням `mdi:store`) пункту в бічній панелі.
- **URL** маркетплейсу.
- **Спосіб відкриття** (для зовнішніх URL):
  - *iframe*: відображається всередині Home Assistant (працює, лише якщо сайт дозволяє вбудовування; сайт за `http://` блокується, коли HA працює через HTTPS).
  - *Нова вкладка браузера*: відкриває URL у новій вкладці браузера (використовуйте, якщо сайт забороняє iframe).
- **Лише для адміністраторів**.

Усе можна змінити пізніше кнопкою **Налаштувати** інтеграції. Користувачі також можуть приховати пункт бічної панелі у своєму профілі.

## Ліцензія

MIT, див. [LICENSE](LICENSE).

## Переклади

Екрани налаштування перекладено 31 мовою: англійська, французька, німецька, іспанська, італійська, португальська (PT/BR), нідерландська, польська, російська, українська, шведська, норвезька, данська, фінська, чеська, словацька, угорська, румунська, болгарська, грецька, турецька, іврит, арабська, китайська (спрощена/традиційна), японська, корейська, індонезійська, в'єтнамська та каталонська. Переклад відсутній або неправильний? PR вітаються (`custom_components/marketplace_shortcut/translations/`).
