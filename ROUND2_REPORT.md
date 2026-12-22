# Qwen Studio 第二轮 GUI 整改与深色主题验收

日期：2026-12-22  
代码基线：`C:\Data\SD`，分支 `master`，HEAD `2bab602`（本轮修复提交：`47ab44b`、`68cc2ab`、`2bab602`）。  
环境：与第一轮一致的隔离实例，Studio `127.0.0.1:8011`，FastSD review backend `127.0.0.1:8098`，临时工作区 / 临时 results。生产 FastSD 仍监听 `0.0.0.0:8008`，未修改监听配置、端口或防火墙。

## 1. 结论

第一轮 3 个 P1 已全部修复并实测通过；影响日常操作的 P2 与 P3 已按优先级处理。深色主题完成 16 页主截图 + 8 张响应式截图验收，未发现遮挡、裁切、对比度不足或横向溢出；浅色与深色均无 JS 页面错误。

## 2. 修复清单

| 编号 | 问题 | 处理 | 第二轮证据 |
|---|---|---|---|
| P1-1 | Studio `/search` 代理 404 | `work/qwen_studio.py` GET 代理白名单加入 `/search`；补 `test_get_proxy_forwards_search` | `round2/light/screenshots/16_command_palette_search.png`、`round2/dark/screenshots/16_command_palette_search.png` |
| P1-2 | Dashboard 最近作品与最近项目卡片重叠 | `responsive.css` 重排 `.dash-visual` grid areas（作品独占一行，下排企划/项目/角色）；补包围盒不重叠断言 | `round2/light/screenshots/01_dashboard.png`、`round2/dark/screenshots/01_dashboard.png` |
| P1-3 | Dashboard 摄影企划卡恒为空 | `mcp_server.py` `_dashboard_sync` 改读 `photoshoots.get("photoshoots", [])`；补单测断言 | 同上（两张 Dashboard 均显示 2 个企划） |
| P2-1 | 跨工作区“成品”结果残留 | 记录结果来源工作区；切到不匹配工作区时隐藏结果并显示“当前工作区暂无结果”提示、返回来源工作区 / 清除结果按钮；旧结果标题同步隐藏 | `round2/light/screenshots/09_characters_list.png`、`round2/dark/screenshots/09_characters_list.png` |
| P2-2 | 1440 五列并排参数栏过窄 | 1320px 以下默认折叠创作上下文，1321px 以上可手动开关；`#tgctx` 顶栏按钮切换；上下文折叠后参数栏加宽 | `round2/light/screenshots/02_generator_default.png`、`03_generator_result.png`、`04_qwen_edit.png` 及对应 dark 版本 |
| P2-3 | 作品库筛选区过密 | 主行保留上下文/预设/清除/排序/模型/收藏/高级筛选；角色/项目/企划/任务/尺寸/收藏夹/日期/宽高/2× 收进 `#libadv`；按钮显示已启用高级条件数 | `round2/light/screenshots/05_gallery_grid.png`、`06_gallery_filters.png` 及对应 dark 版本 |
| P2-4 | 辅助文字字号偏小 | 全局辅助/元数据字号下限提升至 12px，仅极少数角标保留 11px；窄栏长标签不拆行 | 全量 round2 截图 |
| P2-5 | 1040 生成器裁切 | 1040 隐藏上下文与 Inspector，参数/成品两列；面板标题与徽标不裁切；1040 下正文与提示词可见 | `round2/*/responsive/generator_1040x700.png` |
| P2-6 | 双图对比元数据被裁切 | `.lb-compare-meta` 提高到 `max-height:42vh`、12px 字号；对比模式隐藏缩放条；实测 7 行元数据全部可见 | `round2/light/screenshots/08_gallery_compare.png`、`round2/dark/screenshots/08_gallery_compare.png` |
| P3-1 | 侧栏/设置硬编码 8008 | 侧栏底部改为动态 `FastSD API · <端口>`，设置页说明改为中性“FastSD 服务”；未改 FastSD 监听配置 | `round2/*/screenshots/15_settings.png` 及全页左下角 |
| P3-2 | Dashboard 最近活动展示原始 JSON | 常见事件生成人类可读摘要，原始 JSON 保留在 `title` | `round2/*/screenshots/01_dashboard.png` |
| P3-3 | 同宽度上下文栏显隐不一致 | 布局默认值与断点统一（`ctxOff: null` 时按 `innerWidth <= 1500` 计算），并持久化用户显式选择 | `round2/*/responsive/generator_1440x920.png` 与 `02_generator_default.png` |
| P3-4 | 窄栏文本断行 | `.lb-sect` 不换行、路径字段 `overflow-wrap:anywhere` | `round2/*/screenshots/07_gallery_lightbox.png`、`15_settings.png` |
| 追加 | 命令面板搜索结果行被 36px 按钮高度压扁 | `.cmd-item` 设为 `height:auto`，`.cmd-results>*{flex:none}` | `round2/*/screenshots/16_command_palette_search.png` |

## 3. 自动化测试

- 全量 pytest：`411 passed, 2 warnings in 147.34s`（在 `47ab44b` 上执行；后续 `68cc2ab`、`2bab602` 仅 CSS 调整，不改业务逻辑）
- 新增/更新测试：
  - `tests/test_qwen_studio.py`：`test_get_proxy_forwards_search`
  - `tests/test_dashboard.py`：`active_photoshoots` 断言
  - `tests/test_studio_e2e.py`：Dashboard 卡片不重叠断言；`test_round2_context_toggle_result_isolation_and_advanced_filters` 覆盖上下文折叠开关、跨工作区结果隔离与返回、Gallery 高级筛选计数与清除
- 契约快照 `api-1.46.json` 保持一致。

## 4. 第二轮截图

### 浅色主题（16 页 + 8 响应式）

目录：`round2/light/screenshots/`、`round2/light/responsive/`

| 文件 | 说明 |
|---|---|
| `01_dashboard.png` | 最近作品独占一行；下排摄影企划/最近项目/最近角色三卡无重叠；摄影企划显示“咖啡馆短篇”“春日街头人像”；最近活动为可读摘要 |
| `02_generator_default.png` | 1440 默认折叠上下文；参数栏完整显示模型与提示词区 |
| `03_generator_result.png` | 真实 Qwen 文生图结果；结果操作与 Inspector 正常 |
| `04_qwen_edit.png` | 真实 Qwen 编辑结果；参数栏与提示词完整 |
| `05_gallery_grid.png` | 主筛选行单行显示，标签行与网格正常 |
| `06_gallery_filters.png` | 按模型筛选后出现当前条件 chip |
| `07_gallery_lightbox.png` | 灯箱与 Inspector；版本树标题不拆行 |
| `08_gallery_compare.png` | 双图对比；底部元数据 7 行完整可见，无缩放条残留 |
| `09_characters_list.png` | 角色页显示跨工作区隔离提示与返回/清除按钮 |
| `10_characters_detail.png` | 载入历史套图批次；左侧角色头部可见，右侧显示历史联系表与操作 |
| `11_photoshoots.png` | 摄影企划结果总览、联系表与镜头 |
| `12_region_edit_mask.png` | 局部编辑矩形选区与指令 |
| `13_image_analysis.png` | 人脸框与图片元数据 |
| `14_tasks.png` | 任务历史列表 |
| `15_settings.png` | 动态 API 标签与中性说明文案 |
| `16_command_palette_search.png` | Ctrl+K 搜索“林夏”命中角色与摄影企划；结果行完整显示 |

响应式：`generator_1440x920.png`、`gallery_1440x920.png`、`characters_1440x920.png`、`generator_1280x800.png`、`gallery_1280x800.png`、`generator_1040x700.png`、`gallery_1040x700.png`、`characters_1040x700.png`。

### 深色主题（16 页 + 8 响应式）

目录：`round2/dark/screenshots/`、`round2/dark/responsive/`。与浅色同流程真实操作（文生图 seed `20261231`、编辑 seed `20261233`），页面 `errors=[]`。

深色主题检查结果：

- **色彩与对比度**：面板、输入框、按钮、标签、Inspector 文本与背景层级清晰；辅助文字可读，无发灰或对比不足。
- **Dashboard**：三列下排卡片与最近作品无重叠，活动摘要可读。
- **Generator**：1440 下参数栏宽度正常，模型/提示词/输出区无裁切；1280 保留 Inspector，1040 折叠为两列。
- **Gallery / Lightbox / Compare**：网格比例正确；灯箱 Inspector 层级清楚；对比模式底部 7 行元数据完整可见，缩放条不遮挡。
- **Characters / Photoshoots / Region Edit / Image Analysis / Tasks / Settings**：深色下卡片、表单、状态徽标、日志区与诊断信息均正常，无白底残留或不可读文字。
- **Command palette**：深色遮罩与结果行正常，搜索命中结果完整显示。

## 5. 安全与隔离复检

- 生产 FastSD 未改动：仍监听 `0.0.0.0:8008`，局域网 `http://192.168.31.141:8008/health` 返回正常。
- 未修改端口、监听地址、防火墙或代理网络绑定。
- Studio 静态资源服务仅用于本地 GUI 资源加载，与 FastSD 后端监听配置无关。
- 发布材料不含 Civitai API token、模型权重或生产 results。

## 6. 剩余观察（非阻塞）

- 角色页在 1040×700 下参考脸图库与镜头区仍需滚动访问，属于窄屏信息密度取舍。
- 摄影企划页 1440 下结果图纵向占比较高，镜头列表需滚动；不影响当前验收。
- 深色主题仍建议作为后续迭代的持续回归对象，尤其新增组件时同步检查两套 token。
