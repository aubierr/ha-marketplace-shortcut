<p align="center">
  <img src="logo.svg" alt="Marketplace" width="128" height="128">
</p>

# Marketplace Shortcut para o Home Assistant

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · Português · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [简体中文](README.zh-Hans.md)

Adiciona uma entrada **Marketplace** à barra lateral do Home Assistant. Um caminho dentro do Home Assistant (p. ex. `/marketplace/browse`) abre essa página diretamente no Home Assistant.

## Requisitos

Home Assistant **2026.11** ou mais recente (a versão que introduziu o Marketplace integrado).

## Instalação

### Através do Marketplace (recomendado)

O Marketplace integrado substitui o HACS. Esta integração é adicionada como repositório personalizado, o que exige [ligar o GitHub](https://www.home-assistant.io/integrations/marketplace/#connecting-github) ao Marketplace.

[![Abrir no Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aubierr&repository=ha-marketplace-shortcut&category=integration)

1. Clique no botão acima. Ou aceda a **Definições → Marketplace → Adicionar a partir de ligação** (*Add from link*), introduza `https://github.com/aubierr/ha-marketplace-shortcut` e selecione **Adicionar** (*Add*).
2. Instale o **Marketplace Shortcut** e reinicie o Home Assistant.
3. Adicione a integração:

   [![Adicionar integração](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=marketplace_shortcut)

### Manualmente

1. Copie `custom_components/marketplace_shortcut` para a pasta `config/custom_components/`.
2. Reinicie o Home Assistant.
3. **Definições → Dispositivos e serviços → Adicionar integração → Marketplace Shortcut**.

## Opções

- **Título** e **ícone** (`mdi:store` por predefinição) da entrada na barra lateral.
- **URL** do marketplace.
- **Modo de abertura** (para URLs externos):
  - *iframe*: apresentado dentro do Home Assistant (só funciona se o site permitir ser incorporado; um site `http://` é bloqueado quando o HA usa HTTPS).
  - *Novo separador do navegador*: abre o URL num novo separador do navegador (use-o se o site recusar iframes).
- **Apenas administradores**.

Tudo pode ser alterado mais tarde através do botão **Configurar** da integração. Os utilizadores também podem ocultar a entrada da barra lateral no respetivo perfil.

## Licença

MIT, consulte [LICENSE](LICENSE).

## Traduções

Os ecrãs de configuração estão traduzidos em 31 idiomas: inglês, francês, alemão, espanhol, italiano, português (PT/BR), neerlandês, polaco, russo, ucraniano, sueco, norueguês, dinamarquês, finlandês, checo, eslovaco, húngaro, romeno, búlgaro, grego, turco, hebraico, árabe, chinês (simplificado/tradicional), japonês, coreano, indonésio, vietnamita e catalão. Falta uma tradução ou está errada? Os PRs são bem-vindos (`custom_components/marketplace_shortcut/translations/`).
