<p align="center">
  <img src="logo.svg" alt="Marketplace" width="128" height="128">
</p>

# Home Assistant 的 Marketplace Shortcut

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Português (Brasil)](README.pt-BR.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Čeština](README.cs.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · 简体中文

在 Home Assistant 侧边栏中添加 **Marketplace** 条目。Home Assistant 内部路径（例如 `/marketplace/browse`）会直接在 Home Assistant 中打开该页面。

## 要求

Home Assistant **2026.11** 或更高版本（引入内置 Marketplace 的版本）。

## 安装

### 通过 Marketplace（推荐）

内置 Marketplace 取代了 HACS。本集成以自定义存储库的方式添加，需要先[将 GitHub 连接到 Marketplace](https://www.home-assistant.io/integrations/marketplace/#connecting-github)。

[![在 Marketplace 中打开](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aubierr&repository=ha-marketplace-shortcut&category=integration)

1. 点击上方按钮。或前往 **设置 → Marketplace → 通过链接添加**（*Add from link*），输入 `https://github.com/aubierr/ha-marketplace-shortcut` 并选择 **添加**（*Add*）。
2. 安装 **Marketplace Shortcut**，然后重启 Home Assistant。
3. 添加集成：

   [![添加集成](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=marketplace_shortcut)

### 手动安装

1. 将 `custom_components/marketplace_shortcut` 复制到 `config/custom_components/` 文件夹。
2. 重启 Home Assistant。
3. **设置 → 设备与服务 → 添加集成 → Marketplace Shortcut**。

## 选项

- 侧边栏条目的 **标题** 和 **图标**（默认为 `mdi:store`）。
- Marketplace 的 **URL**。
- **打开方式**（用于外部 URL）：
  - *iframe*：在 Home Assistant 内显示（仅当网站允许被嵌入时有效；当 HA 使用 HTTPS 时，`http://` 网站会被阻止）。
  - *新浏览器标签页*：在新的浏览器标签页中打开 URL（如果网站拒绝 iframe，请使用此方式）。
- **仅限管理员**。

之后可通过集成的 **配置** 按钮修改所有设置。用户也可以在个人资料中隐藏该侧边栏条目。

## 许可证

MIT，参见 [LICENSE](LICENSE)。

## 翻译

配置界面已翻译为 31 种语言：英语、法语、德语、西班牙语、意大利语、葡萄牙语（葡萄牙/巴西）、荷兰语、波兰语、俄语、乌克兰语、瑞典语、挪威语、丹麦语、芬兰语、捷克语、斯洛伐克语、匈牙利语、罗马尼亚语、保加利亚语、希腊语、土耳其语、希伯来语、阿拉伯语、中文（简体/繁体）、日语、韩语、印尼语、越南语和加泰罗尼亚语。翻译缺失或有误？欢迎提交 PR（`custom_components/marketplace_shortcut/translations/`）。
