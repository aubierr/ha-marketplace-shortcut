<p align="center">
  <img src="logo.svg" alt="Marketplace" width="128" height="128">
</p>

# Marketplace Shortcut para Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · Español · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

Añade una entrada **Marketplace** a la barra lateral de Home Assistant. Una ruta dentro de Home Assistant (p. ej. `/marketplace/browse`) abre esa página directamente en Home Assistant.

## Requisitos

Home Assistant **2026.11** o posterior (la versión que introdujo el Marketplace integrado).

## Instalación

### Con el Marketplace (recomendado)

El Marketplace integrado sustituye a HACS. Esta integración se añade como repositorio personalizado, lo que requiere [conectar GitHub](https://www.home-assistant.io/integrations/marketplace/#connecting-github) al Marketplace.

[![Abrir en el Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aubierr&repository=ha-marketplace-shortcut&category=integration)

1. Haz clic en el botón de arriba. O ve a **Ajustes → Marketplace → Añadir desde enlace** (*Add from link*), introduce `https://github.com/aubierr/ha-marketplace-shortcut` y selecciona **Añadir** (*Add*).
2. Instala **Marketplace Shortcut** y reinicia Home Assistant.
3. Añade la integración:

   [![Añadir integración](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=marketplace_shortcut)

### Manualmente

1. Copia `custom_components/marketplace_shortcut` en la carpeta `config/custom_components/`.
2. Reinicia Home Assistant.
3. **Ajustes → Dispositivos y servicios → Añadir integración → Marketplace Shortcut**.

## Opciones

- **Título** e **icono** (`mdi:store` por defecto) de la entrada de la barra lateral.
- **URL** del marketplace.
- **Modo de apertura** (para URL externas):
  - *iframe*: se muestra dentro de Home Assistant (solo funciona si el sitio permite ser incrustado; un sitio `http://` se bloquea cuando HA usa HTTPS).
  - *Nueva pestaña del navegador*: abre la URL en una nueva pestaña del navegador (úsalo si el sitio rechaza los iframes).
- **Solo administradores**.

Todo se puede cambiar más tarde con el botón **Configurar** de la integración. Los usuarios también pueden ocultar la entrada de la barra lateral en su perfil.

## Licencia

MIT, consulta [LICENSE](LICENSE).

## Traducciones

Las pantallas de configuración están traducidas a 31 idiomas: inglés, francés, alemán, español, italiano, portugués (PT/BR), neerlandés, polaco, ruso, ucraniano, sueco, noruego, danés, finés, checo, eslovaco, húngaro, rumano, búlgaro, griego, turco, hebreo, árabe, chino (simplificado/tradicional), japonés, coreano, indonesio, vietnamita y catalán. ¿Falta una traducción o es incorrecta? Las PR son bienvenidas (`custom_components/marketplace_shortcut/translations/`).
