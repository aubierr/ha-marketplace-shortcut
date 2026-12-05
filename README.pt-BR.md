<p align="center">
  <img src="logo.svg" alt="Marketplace" width="128" height="128">
</p>

# Marketplace Shortcut para o Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · Português (Brasil) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

Adiciona uma entrada **Marketplace** à barra lateral do Home Assistant. Um caminho dentro do Home Assistant (ex.: `/marketplace/browse`) abre a página diretamente no Home Assistant.

## Requisitos

Home Assistant **2026.11** ou mais recente (a versão que introduziu o Marketplace integrado).

## Instalação

### Pelo Marketplace (recomendado)

O Marketplace integrado substitui o HACS. Esta integração é adicionada como repositório personalizado, o que exige [conectar o GitHub](https://www.home-assistant.io/integrations/marketplace/#connecting-github) ao Marketplace.

[![Abrir no Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aubierr&repository=ha-marketplace-shortcut&category=integration)

1. Clique no botão acima. Ou vá em **Configurações → Marketplace → Adicionar a partir de link** (*Add from link*), insira `https://github.com/aubierr/ha-marketplace-shortcut` e selecione **Adicionar** (*Add*).
2. Instale o **Marketplace Shortcut** e reinicie o Home Assistant.
3. Adicione a integração:

   [![Adicionar integração](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=marketplace_shortcut)

### Manualmente

1. Copie `custom_components/marketplace_shortcut` para a pasta `config/custom_components/`.
2. Reinicie o Home Assistant.
3. **Configurações → Dispositivos e serviços → Adicionar integração → Marketplace Shortcut**.

## Opções

- **Título** e **ícone** (`mdi:store` por padrão) da entrada na barra lateral.
- **URL** do marketplace.
- **Modo de abertura** (para URLs externas):
  - *iframe*: exibido dentro do Home Assistant (só funciona se o site permitir ser incorporado; um site `http://` é bloqueado quando o HA usa HTTPS).
  - *Nova aba do navegador*: abre a URL em uma nova aba do navegador (use se o site recusar iframes).
- **Somente administradores**.

Tudo pode ser alterado depois pelo botão **Configurar** da integração. Os usuários também podem ocultar a entrada da barra lateral no seu perfil.

## Licença

MIT, veja [LICENSE](LICENSE).

## Traduções

As telas de configuração estão traduzidas para 31 idiomas: inglês, francês, alemão, espanhol, italiano, português (PT/BR), holandês, polonês, russo, ucraniano, sueco, norueguês, dinamarquês, finlandês, tcheco, eslovaco, húngaro, romeno, búlgaro, grego, turco, hebraico, árabe, chinês (simplificado/tradicional), japonês, coreano, indonésio, vietnamita e catalão. Tradução faltando ou errada? PRs são bem-vindos (`custom_components/marketplace_shortcut/translations/`).
