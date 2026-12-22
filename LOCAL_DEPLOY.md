# DJMAX 4K BMS 谱面查看器 · 本地部署教程

这是一套纯前端的谱面查看/游玩工具，内嵌 DJMAX RESPECT 的全部 4K 谱面（1470 张，1–15★），支持看全谱、下落预览、键盘/手柄游玩、自定义按键、导出查谱图，并已适配手机。

在线演示：<https://jiaonojue.github.io/djmax-bms-viewer/>

---

## 一、最快的方式：直接打开（推荐先看这个）

1. 按用途选文件：
   - `offline.html` —— **全谱离线单文件**（1470 张，约 2.7MB）。下载后双击用 **Chrome 或 Edge** 打开即可，**不需要安装任何东西，也不需要联网**（导出查谱图除外）。
   - `viewer-11star.html` —— 11★ 离线单文件（99 张，约 0.3MB），同样双击即用。
   - `index.html` —— **在线版**（轻量：HTML 约 330KB，压缩传输仅约 65KB）。它只内嵌曲目元数据，谱面正文在选中时按需从 `data/charts/` 读取，所以**必须和 `data/` 文件夹放在一起并通过网址访问**（在线地址，或本教程第二节的本地服务器）。直接双击 `index.html` 是打不开谱面的。
2. 只想快速离线看谱：下载 `offline.html` 双击即可。
3. 想在外面或手机上用：直接访问在线地址（默认就是轻量的 `index.html`）。

> 把 HTML 和 `audio/` 文件夹放在同一目录，进入「下落预览」时才会自动加载音频。没有 `audio/` 也能看谱和游玩，只是没声音。

---

## 二、本地起一个服务器（用在线版 / 音频更稳定）

有些浏览器对 `file://` 直接打开有限制（比如自动播放音频需要多点一下、在线版无法读取 `data/`）。用本地服务器体验最完整：

1. 把整个站点目录下载下来（`Code → Download ZIP` 或 `git clone`），保持这个结构：

   ```
   djmax-bms-viewer/
   ├── index.html            # 在线版（轻量，按需读取 data/charts/）
   ├── offline.html          # 全谱离线单文件（双击可用）
   ├── viewer-11star.html    # 11★ 离线单文件（双击可用）
   ├── data/
   │   └── charts/           # 1470 个谱面文本（0000.txt … 1469.txt），index.html 按需读取
   ├── README.md
   └── audio/
       ├── darklightning.ogg
       ├── chrono.ogg
       └── audio_manifest.csv
   ```

2. 在该目录下打开命令行，执行（任选其一）：

   ```bash
   # Python 3
   python -m http.server 8000

   # 或者 Node.js
   npx serve .
   ```

3. 浏览器访问 <http://localhost:8000/>。

4. 停止服务器：在命令行按 `Ctrl + C`。

---

## 三、部署到 GitHub Pages（让别人也能访问）

1. 注册/登录 GitHub，点右上角 **+ → New repository**。
2. 仓库名随意（例如 `my-bms-viewer`），选 **Public**，点 Create repository。
3. 把站点文件传上去（网页上传或 git 均可）。需要上传：`index.html`、`offline.html`、`viewer-11star.html`、`README.md`、整个 `data/` 目录和整个 `audio/` 目录。
   - 小提示：文件很多（500 多个音频 + 1470 个谱面文本），网页上传很慢，推荐用 git 命令行（见下）。
4. 进仓库 **Settings → Pages**，Build and deployment 里 Source 选 **Deploy from a branch**，Branch 选 `main`、目录选 `/ (root)`，保存。
5. 等 1–3 分钟刷新，页面地址形如：`https://<你的用户名>.github.io/<仓库名>/`。

用 git 命令行上传（推荐）：

```bash
cd 你的站点目录
git init -b main
git add -A
git commit -m "deploy bms viewer"
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

**注意**
- GitHub Pages 免费版要求仓库是 Public；单仓库有约 1GB 的软限制，本套音频约 1GB，刚好放得下。
- 不要把音频放进 Git LFS —— Pages 会把 LFS 文件显示成指针文本，音频就放不出来了。
- 如果不想公开自己的邮箱，提交前设置：

  ```bash
  git config user.name "你的GitHub用户名"
  git config user.email "数字ID+用户名@users.noreply.github.com"
  ```

  （数字 ID 可在 GitHub 头像 → Settings 页面URL里看到；也可直接用 `用户名@users.noreply.github.com`）

---

## 四、从零生成这套谱面（进阶，需要游戏本体）

如果只是想用现成谱面，跳过这节。要重新从游戏里提取谱面，需要：

- 游戏：DJMAX RESPECT（CUSA08621）的解密文件
- Python 3
- 生成脚本：`djmax_chart.py`、`djmax_to_bms.py`、`build_all_4k.py`、`build_bms_viewer.py`、`viewer_build.py`、`extract_fullmix_audio.py`
- 音频提取还需临时安装 `pyvgmstream`、`soundfile`

步骤：

```bash
# 1. 读谱面：把脚本里的游戏目录改成你自己的实际路径
py -3 djmax_chart.py scan                       # 扫描全部谱面包，验证解析

# 2. 全部 4K 谱面 → BMS + 汇总表
py -3 -u -X utf8 build_all_4k.py bms

# 3. 提取音频（_m 完整混音优先，_s 伴奏兜底）
py -3 -u -X utf8 build_all_4k.py audio

# 4. 生成查看器（离线单文件 + 在线部署版）
py -3 -u -X utf8 build_all_4k.py viewer
py -3 -u -X utf8 build_bms_viewer.py             # 11★ 版
```

产物在 `4K_全谱_BMS/`（`bms_viewer.html` 为离线单文件）。如果存在 `_deploy_tmp/` 目录，`viewer` 步骤还会同时写出在线版 `index.html` + `data/charts/` 和离线单文件 `offline.html`。详细的谱面二进制格式、字段表和踩坑记录见 `DJMAX谱面读取方法.md` 与 `工作流总结.md`。

---

## 五、功能速查

| 功能 | 用法 |
|---|---|
| 看全谱 | 默认「全谱总览」；拖「缩放」放大（上限 300 px/小节）；右侧缩略图可点/拖跳转 |
| 两种阅读方向 | 点顶部「方向」按钮，在 ↓ 从上往下 / ↑ 从下往上 切换；也可加 `?dir=up` 直接反向打开 |
| 看音符信息 | 鼠标悬停音符，底部状态栏显示小节、拍、轨道、长短、时间 |
| 下落预览 | 切「下落预览」，自动演示，可调速度/进度/音量 |
| 自己打 | 切「手动游玩」，键盘或手柄按键，带 PERFECT/GREAT/GOOD/MISS 判定、连击、分数 |
| 自定义按键 | 点「手柄绑定」，4 条轨道 + 5 个快捷键（暂停/重播/上下首/模式）都能按一下绑定；保存在浏览器本地 |
| 手柄 | 先按一下手柄任意键激活，再去绑定；默认 A/×、B/○、X/□、Y/△ |
| 导出查谱图 | 点「导出查谱图 PNG」，生成黑底蓝音符的长条谱图（**需联网**，走第三方接口） |
| 打开别人的谱 | 把 `.bms` 文件拖进窗口即可 |
| 手机使用 | 窄屏自动适配：左上角 ☰ 打开谱面列表；手动游玩时底部出现 4 个触摸按键，用手指直接打；缩略图和谱面均可触摸 |

### 流畅度说明（为什么现在不卡了）

- **在线版首次加载只有约 330KB HTML（压缩后约 65KB）+ 当前谱面约 5KB**：不再把 1470 张谱面全塞进首屏；选中哪首才去 `data/charts/` 取哪首，取过就缓存在内存里。
- **离线单文件用 gzip 压缩内嵌谱面**：`offline.html` / `bms_viewer.html` 从 10.7MB 降到约 2.7MB，选中某首时才解压解析（约 2–5KB 的压缩块），启动只解析元数据。
- **列表分帧渲染**：1470 条曲目不再一次性塞进 DOM，先渲染首屏几十条、其余按帧追加；手机端侧栏收起时暂停渲染，点开 ☰ 再继续。
- **切歌不再重建列表**：只更新选中高亮，切歌耗时从约 1 秒降到几毫秒。
- **悬停高亮用独立小叠加层**：只重画悬停音符那一小块，不重画整张几万像素高的谱面。
- **缩略图底图缓存**：滚动时只重画视口框。
- **缩放拖动**：拖动时先用半分辨率快速预览，停手后自动补全清晰度。
- **下落预览**：音符起止时间预先算好，每帧只遍历屏幕附近可见的音符。

---

## 六、常见问题

- **在线版打开提示「谱面数据加载失败」？** 确认 `data/charts/` 文件夹和 `index.html` 一起上传/存在；直接双击 `index.html`（`file://`）读不到 `data/`，离线请用 `offline.html`。
- **没声音？** 确认 HTML 与 `audio/` 在同一目录，且里面有对应的 `<曲名>.ogg`。也可以点「加载音频」手动选，或把 ogg 拖进窗口。浏览器自动播放策略要求先点一下页面。
- **手柄没反应？** 先按一下手柄任意键（浏览器要求一次按键才会暴露手柄），再点「手柄绑定」→「重设」→ 按你想用的键。
- **导出查谱图失败？** 该功能需要联网调用第三方接口；离线时会自动退回本地简易绘制版本。
- **谱面放大后卡？** 超长谱面会按浏览器画布高度上限自动收窄缩放上限，属正常保护；拖动缩放条时半分辨率预览，停手后自动变清晰。
- **按键绑定丢了？** 绑定保存在浏览器 localStorage，换浏览器/无痕模式会重置，点「恢复默认」也可重置。
