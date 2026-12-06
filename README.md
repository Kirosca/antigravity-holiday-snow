# Antigravity Holiday Snow & Frost

完整提取自 Google Antigravity `v2.38.0` 的节日限定视觉特效（`Seasonal Touches`）原始备份与**通用版油猴脚本（UserScript）**。

官方原始代码硬编码了 `2026-12-01` 至 `2027-01-01` 的过期限制；本仓库完整备份了原始实现，并将其封装为零依赖、无日期限制、支持任意网页与主流 AI 对话站点的通用油猴脚本。

## 一键安装油猴脚本

已安装 Tampermonkey（篡改猴）或 Violentmonkey（暴力猴）后，点击下方链接即可直接安装：

- [点击安装 antigravity-holiday-snow.user.js](https://raw.githubusercontent.com/Kirosca/antigravity-holiday-snow/main/antigravity-holiday-snow.user.js)

## 效果特性

1. **顶部飘雪 + 动态积雪 + 扬雪粒子**
   - 34 片正弦摆动雪花从输入框上方柔和飘落。
   - 雪花落到输入框顶边时，使用高斯核算法真实累加积雪高度（最高 `5.5px`），两侧贴合卡片圆角自然下弯收口。
   - **打字互动**：持续输入时轻震积雪并扬起 5 颗雪粉粒子；发送消息清空输入框时，整条积雪化为 22 颗抛物线雪粉飞散，随后新雪重新堆积。
2. **卡片边缘分形冰霜 + 打字融霜**
   - 在输入框卡片右上角与左下角用 Canvas 2D 程序化绘制冷雾径向渐变、1300 颗冰晶微粒、递归分形霜花与圆角高光冰边。
   - 随输入字数平滑融化退去，清空输入框后缓慢重新结晶。
3. **通用适配与灵活控制**
   - 移除官方日期限制与 `Hide snow` 遮挡按钮。
   - 内置 ChatGPT、Claude、Gemini、DeepSeek、Kimi、通义千问、豆包、Perplexity、Grok、Poe、Antigravity Web 规则，其他网页自动识别主输入框卡片。
   - 自动检测宿主深/浅色主题切换官方双配色；宿主存在 `overflow: hidden` 时自动切换 `fixed` 追踪层防止裁切。
   - 通过油猴扩展菜单可随时按站点开关、独立开关飘雪/冰霜、切换配色，或**手动点选页面任意卡片挂载**。

## 仓库目录结构

- `antigravity-holiday-snow.user.js`：通用版油猴脚本（支持自动更新）。
- `backup/antigravity-v2.38.0-holiday-raw.js`：从 Antigravity `v2.38.0` `main.js` 完整截取的原始代码（13,953 字节）。
- `backup/antigravity-v2.38.0-holiday-readable.js`：原始代码换行格式化后的可读版本。
