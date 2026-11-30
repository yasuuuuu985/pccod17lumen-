# pccod17lumen-将游戏界面中的繁体中文转换为简体中文，适用于可正常显示繁体中文、并已安装支持加载 Zeus Lua 脚本的 Lumen 客户端。

 安装

1. 完全退出游戏并解压本压缩包。
2. 将解压出的 `Zeus` 文件夹复制到 `BlackOpsColdWar.exe` 所在目录，与现有文件夹合并。
3. 确认脚本位于 `Zeus\Assets\Lua\ui\simplified_chinese_patches.lua`。
4. 游戏文字语言保持为繁体中文，然后正常启动游戏。

主菜单显示“多人游戏”时，表示补丁已生效。

### 卸载

退出游戏后，删除 `Zeus\Assets\Lua\ui\simplified_chinese_patches.lua`，再启动游戏即可恢复原文字显示。

字形转换使用 OpenCC 字典，授权与署名见压缩包内的 `licenses` 文件夹。
