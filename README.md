# VODKA 中文版

VODKA（GTA6 的 PC 端启动器 / 性能层）**非官方简体中文版**。基于上游 v0.5.5 制作，启动器前端已内嵌中文，**下载解压、双击就是中文界面**，不需要选语言，也没有额外的翻译加载过程。

## 下载

到 [Releases](../../releases/latest) 下载 `VODKA-zh-v0.5.5-cn.zip`（133.5 MB，解压后约 294 MB），解压到任意目录，双击 `启动 VODKA.cmd` 或 `vodka-launcher.exe`。

- 直链：[Releases → v0.5.5-cn → VODKA-zh-v0.5.5-cn.zip](../../releases/download/v0.5.5-cn/VODKA-zh-v0.5.5-cn.zip)
- 国内加速（第三方镜像，非本项目运营）：`https://ghfast.top/https://github.com/` + 上面直链的地址
- 校验：SHA-256 `4C3C123FE75241CD15516D22013584B0D95C8046F34E36B789DC8C1A034158E2`

首次打开后在「开始游戏 → 游戏与路径」里把游戏目录指向你自己的 GTA6 目录即可。

包内已附带 DLSS、DLSS-D、FSR、帧生成（MFG）、Streamline、D3D12 运行库；Intel XeSS 与 DLSS INT8 可在「运行库」页一键安装。

## 汉化是怎么做的

不是外挂翻译器，是直接改启动器本体：

1. **走官方语言机制**。v0.5.5 上游自带 12 种启动器语言（含简体中文），配置项 `language`，前端由 `$a()` / `m()` 这套 i18n 函数消费。中文化首先是把 `language` 设为 `zh-CN`，界面由官方词条渲染，所以排版、断行、控件宽度和原生一致。
2. **默认语言锁定**。上游 Rust 端在配置文件缺少 `language` 时按 `en` 兜底，新用户首次运行会看到英文。这里在 app.js 的 bootstrap 处打了一个首启动补丁（写入 `localStorage.zhCNInit` 标记，只在第一次强制 `zh-CN`），此后尊重用户在设置里的选择。
3. **补译官方漏项**。官方 zh-CN 词表未覆盖的部分（按键绑定长描述、部分提示语、新增设置项说明）由 `patch/zh_dict*.js` 补齐，运行时引擎 `patch/zh_runtime.js` 负责文本节点、title / placeholder / aria-label 属性与整段长句的替换，带 `zh-CN` 语言守卫：切到其他语言时自动停用。
4. **中文字形与排版**。内嵌的 Archivo 只有 230 个拉丁字形，中文会掉成方框，因此 app.css 的字体栈补了 `Microsoft YaHei UI`；官方中文在「配色主题」一行会把说明挤成竖排，这里用 `html[lang="zh-CN"]` 作用域下的三条 CSS 修正。
5. **打包**。改好的 `app.js` / `app.css` 用 brotli 重新压缩，写回 exe 里追加的 PE 段 `.zhr`，并改写 5 组资源（font1 / app.js / font2 / app.css / index.html）的指针。成品就是一个普通的 `vodka-launcher.exe`，没有外部资源目录、没有首次解包过程。

`patch/` 下是完整的构建脚本：`ext055.js` 导出官方资源 → `build055.js` 注入词典与默认语言 → `repack055.js` 重打包回 exe。

## 已知限制

- **不要点启动器里的「检查更新 / 更新并重启」**。官方更新会用原版 exe 覆盖，汉化就没了。需要跟进新版本时，等本仓库更新同样的补丁。
- 只汉化了启动器界面与提示文案，游戏内文本由游戏本体与官方本地化决定。
- 仅支持 Windows 10/11 x64，与上游一致。

## 许可与声明

- 上游项目：[skuza-oss/vodka](https://github.com/skuza-oss/vodka)，GPL-3.0。本仓库的汉化补丁与注入脚本同样以 GPL-3.0 发布，见 `LICENSE`。
- 本仓库为社区非官方中文化，**与上游作者无关，未获其背书**。二进制分发包仅作本地化封装，源码以上游仓库为准。
- 不含任何游戏文件；运行需要你自备合法的 GTA6 PC 版。
- 运行库（DLSS / FSR / XeSS / Streamline）版权归 NVIDIA、AMD、Intel 各自所有，随包附带其原始许可文件。