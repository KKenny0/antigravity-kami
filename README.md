# <img src="assets/logo.svg" width="34" alt="紙"> Kami for Antigravity

受 [Tw93 的 Kami](https://github.com/tw93/Kami) 启发，为 Antigravity 桌面端制作的原生双主题。浅色「紙」保留暖纸底色和墨蓝重点色，深色「墨」使用炭灰底色和暖灰白正文。使用 Codex 的读者可下载 [Codex Kami](https://github.com/KKenny0/codex-kami)。

[下载主题](https://github.com/KKenny0/antigravity-kami/releases/latest/download/kami-theme.zip) · [版本记录](https://github.com/KKenny0/antigravity-kami/releases) · [MIT 协议](LICENSE)

![模拟对话，左右分别展示紙与墨的代码高亮、修改记录及输入区](kami-preview.png)

代码块使用 18 类 Prism 配色。墨蓝标记关键字，青蓝标记函数，橄榄绿标记字符串。开启 Strong 对比度后，侧栏、卡片和边框会使用单独的配色。

![模拟首页，左侧浅色「紙」与右侧深色「墨」均展示双语引文和朱砂印章](kami-home.png)

首页上方同时显示「盈科而后进」和英文意译「Deepen before advancing.」。中文出自《孟子·离娄下》。浅色配「紙」印，深色配「墨」印。原生欢迎语和输入框保留，进入对话后引文、印章和纸纹一同消失。

引文随壁纸尺寸缩小。壁纸宽度不超过 238 像素或高度不超过 310 像素时，仅保留纸纹。两张图均为使用主题文件生成的模拟界面。布局、字体和文件审阅面板的实际效果由客户端决定。

## 安装与升级

适用于 Antigravity App 2.42.0 及以上版本。已在 Windows 版 2.42.0 中检查两种模式的首页和代码预览。

1. 下载并解压 [kami-theme.zip](https://github.com/KKenny0/antigravity-kami/releases/latest/download/kami-theme.zip)，将其中的 `kami-theme` 文件夹放入 `~/.gemini/config/plugins/`。Windows 可在资源管理器中打开 `%USERPROFILE%\.gemini\config\plugins\`。
2. 在 **Plugins → Installed** 中确认 `kami-theme` 已启用。安装后的清单路径应为 `~/.gemini/config/plugins/kami-theme/plugin.json`。
3. 打开 **Settings → Appearance**，选择 **System**，将 **Light Theme** 的预设设为 **Kami · 紙**，将 **Dark Theme** 的预设设为 **Kami · 墨**。只用一种模式时，选择对应的 Light 或 Dark 即可。

从 1.1 升级到 1.2 时，将压缩包内的 `kami-theme` 覆盖到原目录，避免嵌套同名文件夹。两套主题的 ID 和配色保持不变。若仍显示右上角的旧印章，请在外观设置中切换到默认预设，再选回 Kami。

从 1.0 升级时，将新版文件覆盖到原目录，再重新选择一次预设。即使浅色名称未变，客户端也可能沿用旧正文色。新版浅色 Foreground 为 `#252521`。深色预设已更名为「墨」。

恢复默认外观时，在同一页面选择 Default Light 或 Default Dark。

## 来源与许可

感谢 [Tw93](https://x.com/HiTw93) 的 [Kami](https://github.com/tw93/Kami)。本项目沿用暖纸色 `#F5F4ED` 和墨蓝色 `#1B365D`，独立设计了深色配色、语法高亮、纸纹和印章。本项目为社区适配，采用 [MIT 协议](LICENSE)，保留 [Kami 原始版权声明](https://github.com/tw93/Kami/blob/main/LICENSE)。

主题格式参见 [Google Antigravity 自定义主题文档](https://antigravity.google/docs/themes/)。
