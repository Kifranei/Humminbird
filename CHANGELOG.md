# Changelog

## 未发布 / Unreleased

- 同步 Halcyon 至 `9fdfda17`（#845、#863 及后续修复）。统一歌词读取、编辑和显示，支持 MP4/M4A 内嵌 STPP 歌词，保留多声部、注音、音译和翻译信息。
- 歌词滚动和逐字扫光使用同一播放时钟，修复快速跳转回跳、迷你条滚动渐变消失和重叠伴唱选错行。带时间的注音与音译支持扫光，时计和电影感海报支持 Ruby 排版。
- 同步 Halcyon #849、#851、#852、#853、#861：搜索艺术家图片时不再自动弹出键盘，修复修改时间对话框重叠和多选新建歌单输入焦点。桌面歌词支持自定义描边颜色、实时预览与黑白自动对比，交叉淡入淡出新增「保留尾奏」选项。
- Synced with Halcyon `9fdfda17` (#845, #863 and follow-up fixes). Unified lyric loading, editing and display, added support for embedded STPP lyrics in MP4/M4A, and preserved vocal parts, ruby, transliterations and translations.
- Synced Halcyon #849, #851, #852, #853 and #861: Fixed keyboard focus for artist image searches and playlist creation, and overlapping file date controls. Added custom desktop lyric outline colors with live preview and automatic contrast, and a Keep the outro option for crossfade.
- Scrolling and highlighting now share the playback clock. Fixed jumps after rapid seeks, disappearing mini-player gradients and overlapping backing vocal selection. Timed readings now highlight during playback, and Clock and cinematic posters display ruby.

## 1.0.3-beta1

- 媒体通知：可分别设置左右按钮，选择重复功能时自动交换。新增「关闭应用」，停止播放并退出界面。
- Media notifications: Configure the left and right buttons independently. Selecting the other button's action swaps them. The new Close app action stops playback and dismisses the app.
- 性能：艺术家与专辑详情页共用后台曲库索引。打开群星专辑时先加载曲目，页尾进入加载范围后再统计参与人员、年份和流派，避免按每位参与者反复扫描整个曲库。
- Performance: Artist and album details share a background library index. Compilation albums load tracks first and defer credits, year and genre statistics until the footer is needed, avoiding repeated full-library scans per contributor.

## 1.0.2

### 中文

全量同步 Halcyon `8aaca37f`（dev: 1.3.1，此前为 `e8347ab6`），版本号 / versionCode 对齐 `1.0.2` / `3`。精简范围不变：四种界面语言、`arm64-v8a` + `armeabi-v7a` 两个 ABI、独立包名与更新渠道，图标仍是「原版 / 传统」。

同步要点（详见 Halcyon 1.3.1 更新日志）：
- 同步 Halcyon 清理重构：删除死函数/死字符串/死图标（含 AI 歌单残件）；多选操作栏抽取共享组件 `SelectionActionButtons`（下载→批量编辑→下一首播放→加入歌单→删除），14 个页面统一；`Toast.makeText` 收敛为 `context.toast()`；歌单详情多选栏新增下载按钮（网易云/插件源走下载链路，本地流兜底缓存）；巨型文件加 `//region` 导航标记。
- 同步 Halcyon #837：歌单页 sheet/对话框内的玻璃下拉和设置卡片修复——弹层宿主移到 overlay 内、弹窗采 sheet 内容层配 puredThinGlass 材质、overlay 卡片统一 `GlassCard` 半透明色；诊断搜索胶囊与视频工具页改不透明。
- 首次启动直接以设置向导为起始页，不再先闪首页再跳转；向导返回/完成在栈底时回主界面。
- 首次启动不再先弹权限申请框：向导未完成时不再自动请求存储、通知和本地网络权限；设置向导第 1/3 步新增「授权」卡片——「音乐和音频」「通知」两行各带右侧勾选框，点开对应系统授权弹窗，已授予时再点可跳到应用详情页管理；向导完成后恢复原有请求语义。
- 设置向导首页改为品牌页：流光极光底 + 居中白色应用名大字（无步数计数），后续三个设置页改计第 1/3、2/3、3/3 步，末页「欢迎使用 / 立即进入」不变。
- Miuix 对齐 Halcyon 升至 0.9.5-rc04：图标迁到 symbol 可变图标并接入 `EllaIcons` 兼容层；`EllaMiuixBottomSheet`/`EllaMiuixDialog` 自带弹窗宿主（sheet 内玻璃下拉真正修复）、overlay 卡片走 miuix `GlassCardDefaults.color()` 半透明填充；`EllaTopAppBar`/`EllaLayerBackdrop`/`EllaGlassListPopup` 与 Halcyon 同版。
- 本次新增：Miuix 升 0.9.5-beta04；顶栏渐进模糊强制开启并修复状态栏割裂；音乐库/歌单摘要行会滚进顶栏一起采样；设置和音乐库搜索悬浮固定，改用 OS4 玻璃 X 取消；听歌热力图换成 GitHub 式近 90 天方块；音乐回忆年份用 OS4 下拉；横屏设置二三级页保留侧边导航；Spotify Canvas 先验宽高再全屏，比例不对的视频不再挡住歌词；适配 Android 17 本地网络权限；新增 Salt Audio Analyzer 频谱入口。
- HyperOS 4 悬浮胶囊底栏（默认）与顶栏液态玻璃渐进模糊；下拉/筛选菜单换 OS4 玻璃弹层，恢复预测性返回。
- 音源插件：导入 .js 脚本接入第三方平台（登录/收藏/歌单/搜索/播放/歌词/评论/MV），脚本与主程序分离；支持 zip 批量导入，附酷我/酷狗/QQ音乐/咪咕/汽水五个参考插件。
- Miuix 同步至 ac0af467：新增 GlassNavigationRail 等液态组件，顶栏液态按钮按 demo 重做；悬浮底栏滑页时气泡即时跟随，不再等停稳才跳。
- 音乐回忆扩展（#698）：排行卡片独立成页、卡片范围数量可配、长期偏好可点、海报墙剧场模式入口。
- 桌面歌词重做（#727）：行距/原文位/滚动/光晕/透明度可调；开头空白歌词逐字渐亮，拖动进度条只预览、松手才跳。
- 页内搜索独立滚动（#777）、全局搜索状态语义（#778）、输入框延迟弹键盘（#776）。
- 修复顶栏动作按钮不显示、底层面板恢复不透明（去边缘泛光）、Subsonic TTML 歌词优先级、逐字歌词回退、单曲循环被交叉淡出截尾。
- 介绍页 3D 专辑盒、批量改标签重做（#725）、艺术家图片搜索、制作人分类（#728）、分类合集（#744）、专辑合并策略（#752/#749）。
- MusicFree JS 适配层重写（#732）、MCP 服务、本地视频工具、OriginOS 媒体岛。
- 追加同步 Halcyon `7fc77ffd` 后的保留功能（#821–#827、#828/#829/#796）：取消置顶/重排后保持浏览位置；定位当前歌曲避让顶栏；ALBUM 分类可按专辑艺术家排序并启用字母索引；卡片标题加置顶标记最多三行；文件夹歌单多选不再退成单选；无发音行时同时间戳两行歌词按输入顺序判原文/翻译；DATE/YEAR 分类读实际标签；网易云评论面板移到不透明根内容之后；外部音频工具换成可排序多选面板，支持三种任务栈跳转。
- 新增 Apple Music 艺术家艺术字缓存：封面设置里有独立三态开关（默认仅 Wi-Fi），后台匿名查询并把透明字标存进应用私有目录；优先级为自定义目录 → AM 缓存 → 文字名，兼容 AM++ 的 `艺术家-artist-wordmark-编号.png` 命名。
- 修复设置、排序、来源、评分等 OS4 玻璃下拉不在点击位置弹出：弹层窗口固定到应用窗口原点，按锚点落位。
- 修复玻璃下拉点击后直接闪现、收缩不收回按钮：弹层首次打开后常驻（空闲不渲染不拦截输入），展开/收缩动画每次打开都真跑，面板从按钮位置展开、收回按钮位置。
- 艺术家图片搜索页改用统一的 OS4 玻璃搜索胶囊，不再是裸输入框加独立按钮。
- 艺术家详情页顶栏改成 Apple Music 式联动：静止时透明盖在艺人头图上，头图上滑到顶栏区域时渐进模糊按比例淡入；扁平模式同一曲线。
- 同步 Halcyon 设置向导重做：整页对齐 MIUI 开机向导——标题、内容、底栏随 875ms 弹簧一起滑；流光只留欢迎页和完成页（深色底配白字），内页锁浅色白画布扁平卡片；返回/下一步是悬浮玻璃圆钮，欢迎页下一步居中、带 1340ms 延迟进场；完成页去顶栏，标题「欢迎使用」+ 偏上品牌字 + 整宽深色边框「立即进入」按钮；扩散光环只播一次，圆钮采全分辨率录制不再有锯齿，向导页不显示侧边导航胶囊。
- 「USB DAC 独占模式」从「音频」挪到「实验性功能」（含设备状态摘要），搜索索引同步改了目标页。
- `gradle.properties` 加 `org.gradle.workers.max=4` 和 `org.gradle.priority=low`，打包不再吃满 CPU。

### English

- Synced Halcyon's cleanup refactor: dead functions/strings/drawables removed (incl. the AI-playlist leftovers); the selection action row extracted into a shared `SelectionActionButtons` (download → batch edit → play next → add to playlist → delete) now used by 14 screens; `Toast.makeText` collapsed into a `context.toast()` extension; the playlist-detail selection bar gained a download button (Netease/plugin sources enqueue real downloads, local streams fall back to caching); `//region` markers added to the giant files.
- Synced Halcyon #837: glass dropdowns and settings cards inside sheets/dialogs fixed — popup host moved inside the overlay, popups sample the sheet's own recorded layer with the puredThinGlass material, overlay cards unified to the translucent `GlassCard` color; diagnostics search capsule and the video tools page made opaque.
- First launch now starts directly on the setup wizard instead of flashing home first; the wizard's back/finish falls back to the main pages when the back stack is empty.
- Fixed OS4 glass dropdowns flashing open without an enter animation and collapsing without shrinking back to the trigger: the popup window now stays composed once opened (idle state renders nothing and eats no input), so the morph really runs on every open, growing out of the button and shrinking back into it.
- The artist image search page uses the shared OS4 glass search capsule instead of a bare TextField plus a separate button.
- The artist detail top bar is now scroll-linked Apple-Music-style: transparent over the artist art at rest, with the blur band fading in as the header scrolls under it; flat mode follows the same curve.


Full sync with Halcyon `8aaca37f` (dev: 1.3.1, previously `e8347ab6`); version aligned to `1.3.1` / `versionCode` `41`. Trimmed scope unchanged: four UI languages, `arm64-v8a` + `armeabi-v7a` only, own package name and update channel; anime/loli icons stay retired, leaving "Default / Traditional" icons.

Highlights (see Halcyon's 1.3.1 changelog for the full list):
- New in this sync: Miuix 0.9.5-beta04; mandatory progressive-blur top bars with the status-bar seam fixed; library/playlist summary rows scroll into the top-bar sampling area; settings and library search stay pinned with an OS4 glass X cancel; the listening heatmap becomes a GitHub-style 90-day square wall; Music Memories year uses the OS4 dropdown; landscape settings keeps the rail on second/third-level pages; Spotify Canvas checks real dimensions before going fullscreen so bad clips no longer cover lyrics; Android 17 local-network permission; Salt Audio Analyzer spectrum entry.
- HyperOS 4 floating capsule dock (default) and liquid-glass top bar; all dropdown/filter menus moved to OS4 glass popups with predictive back.
- Source plugins: import .js scripts for third-party platforms (login/favorites/playlists/search/playback/lyrics/comments/MV), scripts kept separate from the app; zip bulk import, with five reference plugins (Kuwo/Kugou/QQ Music/Migu/Soda).
- Miuix synced to ac0af467: new glass components, demo-spec top-bar glass buttons, and the dock bubble now tracks swipes live instead of jumping after settle.
- Music Memories expansion (#698): standalone ranking pages, per-card range/count config, clickable long-term favorites, poster-wall theater entry.
- Desktop lyrics rework (#727): line metrics, ordering, scrolling, glow and opacity settings; opening-gap lyrics fade in word-by-word and drags preview a seek until released.
- Per-page search gets an isolated scroll container (#777), global search state semantics (#778), deferred keyboard pop-up in dialogs (#776).
- Fixes: missing top-bar action buttons, opaque action sheets again (no edge bloom), Subsonic TTML lyric priority, karaoke line regression, repeat-one cut short by crossfade.
- 3D album case, batch tag editor rework (#725), artist image search, Producer category (#728), category collections (#744), album merge rules (#752/#749).
- MusicFree JS adapter rewrite (#732), MCP server, local video tools, OriginOS media island.
- Follow-up sync of Halcyon retained features after `7fc77ffd` (#821–#827, #828/#829/#796): keep the viewport across unpin/reorders; clear the top bar when jumping to the current song; ALBUM categories sort by album artist with letter indexes; card title plus pinned badge caps at three lines; folder-playlist multi-select no longer falls back to single-select; same-timestamp lyric rows without a pronunciation line count as original/translation in input order; DATE/YEAR categories read exact tag keys; NetEase comment sheets compose above the opaque root; external audio tools use a reorderable multi-select sheet with three task launch modes.
- Apple Music artist-wordmark caching: a three-state switch in cover settings (Wi-Fi only by default) anonymously fetches transparent AM wordmarks in the background into app-private storage; artist pages resolve custom folder -> AM cache -> plain text, and AM++ `Artist-artist-wordmark-id.png` names work.
- Fixed OS4 glass dropdowns for settings/sort/source/rating menus opening away from the tapped row: the popup window stays at the app window origin so the panel lands on the right anchor.
- Synced Halcyon's OOBE-style setup wizard rework: the whole page (skip actionbar, centered title, content, button bar) slides as one unit on an 875ms spring; the Provision-ported aurora only appears on the welcome and done pages (dark scene, white text), inner pages stay on a locked light canvas with flat cards; floating glass back/next circle buttons hover over the scrolling content, the welcome page centers its next button with the 1340ms delayed entry, and the done page mirrors the OOBE congratulation page — no top bar, "Welcome" title, above-center wordmark, full-width dark-stroked "Enter now" button; the reveal ring plays once, circle buttons sample a full-resolution glow recording to kill aliasing, and the nav capsule no longer covers the wizard.
- "USB DAC exclusive mode" moved from Audio to Experimental settings (with its device-status summary); both search-index entries were retargeted.
- `gradle.properties` gains `org.gradle.workers.max=4` and `org.gradle.priority=low` so builds no longer saturate the machine.

## 1.0.1

### 中文

- 立体歌词与边缘虚化改用单图层原生滤镜，不再多层递归录制歌词，修掉 RenderThread 栈溢出风险。
- 多选列表支持长按后连续拖选（歌曲、专辑、艺术家、分类、歌单、文件夹歌单、搜索、最近播放），边缘自动滚动、回拉收缩范围都保留。
- 多选、歌词分享、备份类型、模块排序等选择面板加了反选，只反转当前可选范围。
- 绘光主歌词唱完恢复正常排版，装饰词片沿光场漂移并在限定时间内淡出，不再堆在一侧。
- #716：底栏恢复原交互，滑页完成即时同步气泡位置，不再误触按压放大；拖动仍在松手后切页。
- 平板首页默认 8 个快捷按钮，功能块排除已有项，可手动改；海报卡片修正标题分隔符，切歌复用已加载封面。
- 艺术家传记新增名称匹配替换规则，可单独开关、指定数据源，按别名、原名、繁转简依次匹配，支持备份恢复。
- 液态底栏改用 Miuix 0.9.4 的 Apache-2.0 示例重新适配，替换旧 GPL 动画与手势文件；外观设置与电视交互保留。

- 海报墙点封面只展开卡片，暂停时滑动切歌不会变播放；隐藏底部迷你播放条。堆叠布局缓存几何数据，减少重复排版。
- 凝彩、绘光、回环、商籁补齐逐字羽化扫光；凝彩黑白字按背景反转，回环保留英文词间空格，商籁保持正常阅读角度，时计相邻歌词可换行。
- 自定义分类条目改用卡片，删除按钮与箭头垂直对齐。
- SMB、WebDAV、FTP/FTPS、SFTP 曲库扫描只建目录索引，元数据按需读；SMB/FTP/SFTP 播放流加 256 KiB 有界缓冲，WebDAV 移除目录预取并清掉旧的大量元数据缓存。

- 歌词页补回立体歌词开关，与播放页歌词菜单共用实时设置；AM 普通、沉浸、横屏、独立歌词页的立体效果补齐；顶部信息与底部控制区的边缘虚化固定在视口。

- 首页可按任意歌曲标签自定义分类（如编曲家 / ARRANGER），支持排序和 JSON/ZIP 备份恢复；流派、年份、自定义分类可批量写入，分隔符设置统一成底部面板。

- 统一底栏返回规则：子页面逐级返回，标签主页回首页，首页直接退出；搜索先收输入法，底栏搜索回到进入前的标签。仅当前 Pager 页接收返回，防止相邻页面拦截。

由 Halcyon 同步保留功能的更新。版本号 `1.0.1`，`versionCode` 为 `2`。

- 新增 SMB 2/3、FTP/FTPS、SFTP 音乐库，和 WebDAV 一样在音乐库设置里配置、扫描、刷新，支持递归子目录、搜索、分类、连播。
- 曲库缓存按共享地址和账号分开，离线也能读已同步的曲库和缓存歌曲；WebDAV 目录页点歌用同目录队列。
- SFTP 首次连接先确认服务器密钥指纹，密钥变了就断开；FTP 走被动模式，FTPS 用显式 TLS。
- 修复随机模式自动切歌多跳一首、迷你播放条封面慢一首。
- 修复 Release 混淆把 SMB 连接和艺术家繁转简组件初始化弄挂；艺术家传记保留原名匹配与繁转简重试。
- 全局搜索和底栏加文件夹歌单入口，「所有」页默认开启，兼容旧设置和备份。
- 同步主页左右切换与状态保存、海报墙堆叠和遥控器焦点。封面错落留隙；下层封面长按松手置顶，可组内插层、跨组拖动，每组最多 10 张；播放弹窗保留完整版、后方叠相邻弹窗、左右滑切歌，去掉上/下一曲按钮。
- 音乐来源设置只显示当前来源的配置入口；频谱查看加「每次询问」面板。
- 对照 Folia 重做凝彩、绘光、回环，新增商籁歌词舞台；全局字体和独立配色保留。
- 全局搜索记住进入前的底栏页面；远程曲库搜索、音质、红心筛选的后台元数据更新做合并，进度不再反复重置。
- 艺术家简介支持系统文字选择；标签选择器显示分类封面和标题；歌曲输出面板和设置页对齐。
- 更新封面、本地 MV 导出目录及相关设置的备份恢复。

保留四种界面语言、原包名、系统字体回落与现有精简范围。

### English

Sync retained-feature updates from Halcyon. Version `1.0.1`, `versionCode` `2`.

- Add SMB 2/3, FTP / explicit FTPS and SFTP music libraries. Manage, scan and refresh these protocols and WebDAV from library settings, with recursive folders, search, categories and continuous playback.
- Cache library snapshots separately by address and account; reuse synchronized libraries and downloaded songs offline. WebDAV folder playback uses the whole folder queue.
- Confirm SFTP server-key fingerprints before connecting and stop when a key changes. FTP uses passive mode and supports explicit TLS.
- Fix double automatic advancement in shuffle mode and delayed mini-player artwork.
- Preserve the reflective constructors used by SMB and artist-name script conversion in Release. Keep original-name matching and Traditional-to-Simplified retries for artist biographies.
- Add folder playlists to global search and bottom navigation. Enable their results by default in All search, including upgrades and older backups.
- Update main-page swiping, state restoration and remote-control focus. Poster covers overlap in staggered groups; long-press a lower cover to bring it forward, drag to insert or move across groups, up to 10 per group. The playback popup keeps its full form with adjacent popups behind it; swipe to change songs, no prev/next buttons.
- Show only the selected music library’s configuration. Add an Ask every time bottom sheet for spectrum viewers.
- Rebuild Tempera, Lumiere and Claddagh compositions using the Folia reference and add Sonnet; retain global fonts and independent colors.
- Return global search to its opening tab. Conflate remote metadata updates during search, audio-quality and favorite filtering, preserving completed results without repeatedly resetting progress.
- Support native text selection for artist biographies; show category artwork and titles in tag pickers; align the audio-output panel with settings.
- Update cover and local-MV export folders and related preference backup/restoration.

Keep the four languages, package ID, system-font fallback and reduced feature scope.

## 1.0.0

### 中文

Humminbird 的第一个版本，由 Halcyon 1.3.0 精简而来。版本号 `1.0.0`，`versionCode` 为 `1`。

保留本地曲库、标签、歌单、歌词、Lyrico 歌词插件、均衡器、播放器可视化频谱、桌面歌词、状态栏歌词和本地 MV。WebDAV、Navidrome、Emby、Last.fm 和局域网网页播放器仍在。悬浮导航保留高斯模糊，卡片保留流光透过的磨砂效果。界面提供简体中文、繁体中文、英文和日文。安装包只包含 `arm64-v8a` 和 `armeabi-v7a`。

去掉了在线源和评论查看，以及 AI 功能、液态玻璃、USB 独占、MCP 服务、M3U8 下载器、内置 MiSans/Inter 字体、OriginOS 原子随身听白名单、内置频谱查看、格式转换、多音频流导出、CUE 分轨和 FFmpegKit。本地播放仍用单独的 FFmpeg 解码库；不选字体时用系统字体；看频谱可以交给外部应用。

### English

First Humminbird release, trimmed from Halcyon 1.3.0. Version `1.0.0`, `versionCode` `1`.

Local library, tags, playlists, lyrics, Lyrico lyric plugins, the equalizer, the in-player visualizer, desktop lyrics, status-bar lyrics, and local music videos stay. WebDAV, Navidrome, Emby, Last.fm, and the LAN web player stay. The floating navigation keeps Gaussian blur, and cards keep the frosted flowing-light background. The app ships Simplified Chinese, Traditional Chinese, English, and Japanese. Packages include only `arm64-v8a` and `armeabi-v7a`.

Removed: online sources, and comment viewing. Also removed: AI features, liquid glass, USB exclusive mode, the MCP server, the M3U8 downloader, the bundled MiSans and Inter fonts, the OriginOS Atom Walkman allowlist, the built-in spectrum viewer, format conversion, multi-stream export, CUE splitting, and FFmpegKit. Local playback still uses a separate FFmpeg decoder. An empty font choice falls back to the system font. Spectrum viewing can still be handed to an external app.
