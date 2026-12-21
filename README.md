# 极简日历

一个带独立窄栏窗口和菜单栏入口的原生 macOS 日历：动态日期图标、月历、农历、中国法定节假日/调休、系统日历日程，以及系统提醒事项。界面使用 AppKit 实现，无第三方依赖。

## 界面预览

### 月视图

查看整月日期、农历、节假日与调休，并在下方管理当天的日程和待办。

![极简日历月视图，展示农历、节假日、日程和待办](docs/images/month-view.jpg)

### 周视图

收起月历后聚焦当周，为日程和待办留出更多空间。

![极简日历周视图，展示当周日期和展开的待办列表](docs/images/week-view.jpg)

## 使用方式

窗口会自动跟随 macOS 的亮色/暗色外观，使用实色背景。

在面板上向上滑动可将月视图收起为当周 7 天；周视图中左右箭头按周切换。向下滑动恢复月视图。事项列表较长时，列表区域优先滚动内容，滚到边缘后继续滑动可切换周/月视图。手势按触控板物理方向识别，不受“自然滚动”设置影响。

在日历区域向左滑动可切换到下一周或下一月，向右滑动可切换到上一周或上一月；一次手势只切换一个周期。

周/月视图切换使用选中周作为视觉锚点：月历行收拢或展开，待办区域同步移动；系统开启“减少动态效果”时自动改为短淡化。

## 运行

可从 [GitHub Releases](https://github.com/nicing/mini-calendar/releases) 下载 DMG，将「极简日历.app」拖入「应用程序」。App 需要 macOS 14 或更高版本。

从源码构建需要 Command Line Tools。生成可直接打开的 `.app`：

界面中的数字和英文使用 MiSans Latin。请先从[小米官方页面](https://hyperos.mi.com/font/en/download/)下载字体，将可变字体文件 `MiSansLatinVF.ttf` 放入 `Resources/`。字体文件受[小米 MiSans 字体知识产权许可协议](https://hyperos.mi.com/font-download/MiSans%E5%AD%97%E4%BD%93%E7%9F%A5%E8%AF%86%E4%BA%A7%E6%9D%83%E8%AE%B8%E5%8F%AF%E5%8D%8F%E8%AE%AE.pdf)约束，不包含在本仓库中。

```bash
chmod +x Scripts/build-app.sh
Scripts/build-app.sh
open .build/MiniCalendar.app
```

运行内置的数据与日期回归测试：

```bash
.build/MiniCalendar.app/Contents/MacOS/MiniCalendar --self-test
```

应用使用 `accessory` 激活策略，不显示 Dock 图标。启动后显示独立窄栏窗口，切换到其他应用时收起面板；点击菜单栏中的日期日历图标可显示或收起窗口，右下角菜单可退出。

App 会在启动后和持续运行期间每天检查一次 GitHub 上带 DMG 的正式发布版本。同一版本的自动提示只出现一次，也可以在右下角菜单中选择「检查更新…」。

发现新版本后，点击「下载并安装」可直接下载，显示进度，支持后台下载与取消。下载后会核对 GitHub 发布的 SHA-256、DMG 完整性、应用标识、版本和代码签名，完成后提示「重启并安装」。重启时由独立进程替换 App 并重新打开，保留设置和提醒事项；替换失败时恢复原版本。App 必须位于可写位置，在磁盘映像、应用隔离目录或无写入权限的位置运行时，需要先移至可写的“应用程序”文件夹。

1.2.0 及更早版本仍需手动下载安装一次 1.3.0，之后才支持此更新流程。下载并选择「稍后」后，可在本次运行期间通过「检查更新…」重新打开安装提示。

更新器测试（仅操作临时测试 App，不替换正在运行的 App）：

```bash
.build/MiniCalendar.app/Contents/MacOS/MiniCalendar --self-test-updater
.build/MiniCalendar.app/Contents/MacOS/MiniCalendar --self-test-update-download
```

如果使用 Hidden Bar、Ice 或 Bartender 等菜单栏整理工具，新安装的图标可能会自动进入隐藏区。先展开隐藏区，再按住 `⌘` 将日期日历图标拖到常驻区域即可。

## 系统日历与提醒事项

- 首次启动时，macOS 会分别请求“提醒事项”和“日历”权限。
- App 中新增、完成和删除的待办直接写入系统“提醒事项”，优先使用名为“极简日历”的提醒列表。
- App 会读取所有系统提醒列表；没有日期的未完成提醒显示在“今天”。
- 系统日历中的日程按所选日期只读展示，App 不提供创建、修改或删除日程的功能。
- 系统数据发生变化时，App 会通过 EventKit 变更通知自动刷新。
- 升级前保存在 `UserDefaults` 的本地待办，会在首次获得提醒事项权限后迁移到系统提醒事项并删除本地副本。

## 日期数据

- 农历由 macOS 自带的 `Calendar(identifier: .chinese)` 离线计算。
- 2025 年放假与调休来自[国务院办公厅通知（国办发明电〔2024〕12号）](https://www.gov.cn/zhengce/zhengceku/202411/content_6986383.htm)。
- 2026 年放假与调休来自[国务院办公厅通知（国办发明电〔2025〕7号）](https://www.gov.cn/zhengce/content/202511/content_7047090.htm)。
- 2027 年放假与调休来自[国务院办公厅通知（国办发明电〔2026〕10号）](https://www.gov.cn/zhengce/zhengceku/202611/content_7085102.htm)。
- 每年离线标注元旦、劳动节、国庆，以及按农历计算的除夕、春节、端午、中秋。尚未获得正式安排时，只标注节日当天，不推测连休或补班。
- 清明日期采用[香港天文台对照表](https://www.hko.gov.hk/tc/gts/time/conversion1_text.htm)，内置 2025–2100 年。
- App 每 7 天读取一次 [`jiaqi.json`](https://general.lesignstatic.com/config/jiaqi.json) 检查正式放假安排；下载失败至少间隔一小时再试。接口的 `version` 未变化时保留当前数据，变化后自动刷新界面。
- 接口数据会先转换并校验年份、日期区间、补班日和版本，再保存为内部格式到 `~/Library/Application Support/MiniCalendar/holidays.json`。`plans` 中的拼假建议不会进入日历；离线、响应无效或下载失败时保留上一次有效缓存。
- [`Data/holidays.json`](Data/holidays.json) 继续作为随 App 打包的离线兜底。尚未获得正式安排的年份只使用内置节日当天规则，不推测连休或补班。维护方法见 [`Data/README.md`](Data/README.md)。

跨设备同步由用户已在 macOS 中配置的 iCloud、Google 或 Exchange 等系统账户负责，App 不保存账户凭据。
